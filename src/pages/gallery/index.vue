<script setup lang="ts">
import { formatBytes } from '@/bytes';
import Icon from '@/components/Icon.vue';
import { confirmDialog } from '@/components/confirm';
import { imageDownloadFileName } from '@/floor/download';
import { openLightbox } from '@/floor/lightbox';
import { markImagesMissing, normalizeImagePath } from '@/floor/missingImages';
import { deleteImageFileOnly, readStore, sidecarPathFor, type BbiImageSidecar } from '@/floor/storage';
import { formatGenerationMeta, type GenerationMeta } from '@/generationMeta';
import { mapLimit } from '@/pool';
import { getContext } from '@/st/context';
import { formatPromptText, parseImageTagContent } from '@/st/imageTagRegex';
import { ARTIST_PREVIEW_FOLDER, listUserImageFolders, listUserImages, probeUserImage } from '@/st/images';
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import { canExportGalleryToDirectory, exportGalleryImages, pickGalleryExportDirectory } from './export';
import PromptGalleryPanel from './PromptGalleryPanel.vue';
import { assignImagesToGalleryAlbum, createGalleryAlbum, deleteGalleryAlbum, loadGalleryAlbums, removeImagesFromGalleryAlbum, removeGalleryImageFromAllAlbums, renameGalleryAlbum, saveGalleryAlbums, setGalleryAlbumCover, type GalleryAlbum } from './albums';

/**
 * 图库页 —— 按角色名分组浏览已生成的图片（GALLERY-STORAGE-DESIGN.md）。
 *
 * 分组键取**目录名**而非文件名:落盘文件名里的角色名是哈希
 * (floor/storage.ts imageFileName,防中文名被清洗成连续下划线),可读名只能从
 * `user/images/柏宝绘_<角色名>/` 的目录名还原。
 *
 * 【删除】支持多选删除,但**只删文件、不碰聊天记录**:图片路径同时被
 * message.extra.bbiImage 引用,而图库按目录列图、指针散在各个聊天里,两者之间没有反向
 * 索引(扫全库反查不可行,见 floor/storage.ts 顶部)。破指针由楼层卡片侧运行时降级兜底:
 * 卡片的 <img> @error 会确认 404 后把这张图记进 floor/missingImages.ts,翻页器与张数
 * 随即按存活口径重算,全删光则退回「生成图片」态。删完本页也会就地标记,免得用户
 * 切回聊天才发现。
 *
 * 提示词从两处取(见 promptFor):当前聊天的 extra 直接读,其余靠存图时写下的侧写 json。
 */

const FOLDER_PREFIX = '柏宝绘_';
/** 展开后先渲染一批,每次再追加一批,不一次铺开整个目录。 */
const PREVIEW_COUNT = 24;
/** 侧写请求超时:点图后要等它才开灯箱,不能让服务端卡住把点击拖成「点了没反应」。 */
const SIDECAR_TIMEOUT_MS = 4000;
/**
 * 批量请求(探体积、删图)的并发上限。
 * 不开大:ST 是单进程,几十个请求一起压过去会把用户自己的聊天卡住;
 * 公网连接下更明显。6 路够快又不至于霸占连接池。
 */
const REQUEST_CONCURRENCY = 6;
/** 体积攒够这么多张再推一次响应式更新(理由见 measureSizes)。 */
const SIZE_PUBLISH_BATCH = 12;

interface GalleryImage {
  /** 目录内的文件名(组内唯一,作 key) */
  file: string;
  /** 归一化的完整路径,提示词缓存的键(跨目录唯一) */
  key: string;
  /** <img src>,已按段编码 */
  src: string;
  /** 另存文件名 */
  download: string;
}

interface GalleryGroup {
  /** 完整目录名(含前缀) */
  folder: string;
  /** 展示用角色名(去前缀) */
  name: string;
  images: GalleryImage[];
}

const groups = ref<GalleryGroup[]>([]);
const loading = ref(false);
const error = ref('');
/** 部分目录读取失败的条数:整页不失败,但要如实说明少了几组。 */
const partialFailed = ref(0);
const query = ref('');
const galleryAlbums = ref(loadGalleryAlbums());
const albumShelfPage = ref(0);
const albumShelfPageSize = 9;
const albumShelfPageCount = computed(() => Math.max(1, Math.ceil(galleryAlbums.value.albums.length / albumShelfPageSize)));
const safeAlbumShelfPage = computed(() => Math.max(0, Math.min(albumShelfPageCount.value - 1, albumShelfPage.value)));
const visibleShelfAlbums = computed(() => galleryAlbums.value.albums.slice(safeAlbumShelfPage.value * albumShelfPageSize, (safeAlbumShelfPage.value + 1) * albumShelfPageSize));
function changeAlbumShelfPage(delta: number): void { albumShelfPage.value = Math.max(0, Math.min(albumShelfPageCount.value - 1, safeAlbumShelfPage.value + delta)); }
const activeAlbumId = ref('');
const albumLayout = ref<'grid' | 'spread' | 'flip'>('grid');
const albumPage = ref(0);
const albumPageSize = computed(() => albumLayout.value === 'flip' ? 1 : albumLayout.value === 'spread' ? 6 : 24);
const albumPageCount = computed(() => Math.max(1, Math.ceil(albumImages.value.length / albumPageSize.value)));
const albumVisibleImages = computed(() => albumImages.value.slice(albumPage.value * albumPageSize.value, (albumPage.value + 1) * albumPageSize.value));
function changeAlbumPage(delta: number): void { albumPage.value = Math.max(0, Math.min(albumPageCount.value - 1, albumPage.value + delta)); }
function setAlbumLayout(layout: 'grid' | 'spread' | 'flip'): void { albumLayout.value = layout; albumPage.value = 0; }
const albumImages = computed(() => {
  const album = galleryAlbums.value.albums.find(item => item.id === activeAlbumId.value);
  if (!album) return [];
  const byKey = new Map(groups.value.flatMap(group => group.images.map(image => [image.key, image] as const)));
  return album.imageKeys.map(key => byKey.get(key)).filter((image): image is GalleryImage => Boolean(image));
});
function albumCoverSrc(album: GalleryAlbum): string {
  if (album.coverData) return album.coverData;
  const all = groups.value.flatMap(group => group.images);
  const cover = album.coverKey ? all.find(image => image.key === album.coverKey) : undefined;
  return cover?.src || album.imageKeys.map(key => all.find(image => image.key === key)?.src).find((src): src is string => Boolean(src)) || '';
}
function persistAlbums(next: ReturnType<typeof loadGalleryAlbums>): void {
  galleryAlbums.value = next;
  if (!saveGalleryAlbums(next)) toastr.warning('相册组织数据未能保存到本地存储。', '柏宝绘');
}

const albumCoverTargetId = ref('');
const cropOpen = ref(false);
const cropSource = ref('');
const cropImage = ref<HTMLImageElement | null>(null);
const cropViewport = ref<HTMLDivElement | null>(null);
const cropZoom = ref(1);
const cropX = ref(50);
const cropY = ref(50);
const cropNatural = ref({ width: 0, height: 0 });
const cropDragging = ref<{ x: number; y: number; left: number; top: number } | null>(null);
function cropMetrics() {
  const viewport = cropViewport.value, image = cropImage.value;
  if (!viewport || !image || !cropNatural.value.width) return null;
  const scale = Math.max(viewport.clientWidth / cropNatural.value.width, viewport.clientHeight / cropNatural.value.height) * cropZoom.value;
  const width = cropNatural.value.width * scale, height = cropNatural.value.height * scale;
  const maxX = Math.max(0, width - viewport.clientWidth), maxY = Math.max(0, height - viewport.clientHeight);
  return { width, height, maxX, maxY };
}
function updateCropPosition() {
  const image = cropImage.value, metrics = cropMetrics();
  if (!image || !metrics) return;
  image.style.width = metrics.width + 'px'; image.style.height = metrics.height + 'px';
  image.style.left = (-metrics.maxX * cropX.value / 100) + 'px';
  image.style.top = (-metrics.maxY * cropY.value / 100) + 'px';
}
function openCrop(album: GalleryAlbum) {
  albumCoverTargetId.value = album.id;
  const source = album.coverData || (album.coverKey ? groups.value.flatMap(g => g.images).find(i => i.key === album.coverKey)?.src : '') || albumCoverSrc(album);
  if (!source) { toastr.info('请先上传封面或选择相册图片。', '柏宝绘'); triggerAlbumCoverUpload(album.id); return; }
  cropSource.value = source; cropZoom.value = 1; cropX.value = 50; cropY.value = 50;
  const img = new Image();
  img.onload = () => { cropNatural.value = { width: img.naturalWidth, height: img.naturalHeight }; cropOpen.value = true; requestAnimationFrame(updateCropPosition); };
  img.onerror = () => toastr.error('封面图片读取失败。', '柏宝绘');
  img.src = source;
}
function closeCrop() { cropOpen.value = false; cropSource.value = ''; cropDragging.value = null; }
function cropPointerDown(event: PointerEvent) {
  const image = cropImage.value, viewport = cropViewport.value;
  if (!image || !viewport) return;
  cropDragging.value = { x: event.clientX, y: event.clientY, left: parseFloat(image.style.left) || 0, top: parseFloat(image.style.top) || 0 };
  viewport.setPointerCapture?.(event.pointerId);
}
function cropPointerMove(event: PointerEvent) {
  const drag = cropDragging.value, image = cropImage.value, viewport = cropViewport.value, metrics = cropMetrics();
  if (!drag || !image || !viewport || !metrics) return;
  const left = Math.max(-metrics.maxX, Math.min(0, drag.left + event.clientX - drag.x));
  const top = Math.max(-metrics.maxY, Math.min(0, drag.top + event.clientY - drag.y));
  image.style.left = left + 'px'; image.style.top = top + 'px';
  cropX.value = metrics.maxX ? Math.round(-left / metrics.maxX * 100) : 50;
  cropY.value = metrics.maxY ? Math.round(-top / metrics.maxY * 100) : 50;
}
function cropPointerEnd() { cropDragging.value = null; }
function saveCrop() {
  const source = cropSource.value, albumId = albumCoverTargetId.value;
  if (!source || !albumId) return;
  const width = 512, height = 512, scale = Math.max(width / cropNatural.value.width, height / cropNatural.value.height) * cropZoom.value;
  const sw = width / scale, sh = height / scale, maxSX = Math.max(0, cropNatural.value.width - sw), maxSY = Math.max(0, cropNatural.value.height - sh);
  const sx = maxSX * cropX.value / 100, sy = maxSY * cropY.value / 100, canvas = document.createElement('canvas');
  canvas.width = width; canvas.height = height;
  const ctx = canvas.getContext('2d');
  if (!ctx || !cropImage.value) { toastr.error('无法处理封面图片。', '柏宝绘'); return; }
  ctx.drawImage(cropImage.value, sx, sy, sw, sh, 0, 0, width, height);
  persistAlbums(setGalleryAlbumCover(galleryAlbums.value, albumId, undefined, canvas.toDataURL('image/jpeg', .88)));
  closeCrop(); toastr.success('封面裁剪已保存。', '柏宝绘');
}

const albumCoverInput = ref<HTMLInputElement | null>(null);
function triggerAlbumCoverUpload(albumId: string): void {
  albumCoverTargetId.value = albumId;
  albumCoverInput.value?.click();
}
async function uploadAlbumCover(event: Event): Promise<void> {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  input.value = '';
  const album = galleryAlbums.value.albums.find(item => item.id === albumCoverTargetId.value);
  if (!file || !album || !file.type.startsWith('image/')) return;
  if (file.size > 12 * 1024 * 1024) { toastr.warning('封面图片不能超过 12 MB。', '柏宝绘'); return; }
  try {
    const data = await new Promise<string>((resolve, reject) => {
      const reader = new FileReader();
      reader.onerror = () => reject(new Error('读取封面失败'));
      reader.onload = () => resolve(String(reader.result || ''));
      reader.readAsDataURL(file);
    });
    const resized = await new Promise<string>((resolve, reject) => {
      const image = new Image();
      image.onerror = () => reject(new Error('无法解析封面图片'));
      image.onload = () => {
        const side = 512, scale = Math.max(side / image.naturalWidth, side / image.naturalHeight);
        const width = image.naturalWidth * scale, height = image.naturalHeight * scale;
        const canvas = document.createElement('canvas'); canvas.width = side; canvas.height = side;
        const context = canvas.getContext('2d');
        if (!context) { reject(new Error('无法创建封面画布')); return; }
        context.drawImage(image, (side - width) / 2, (side - height) / 2, width, height);
        resolve(canvas.toDataURL('image/jpeg', 0.86));
      };
      image.src = data;
    });
    persistAlbums(setGalleryAlbumCover(galleryAlbums.value, album.id, undefined, resized));
    toastr.success('封面已上传并裁成方形。', '柏宝绘');
  } catch (error) {
    toastr.error(error instanceof Error ? error.message : String(error), '柏宝绘');
  }
}
function createAlbum(): void {
  const name = window.prompt('新建相册名称')?.trim();
  if (!name) return;
  const next = createGalleryAlbum(galleryAlbums.value, name);
  if (next === galleryAlbums.value) { toastr.info('相册名称为空或已存在。', '柏宝绘'); return; }
  persistAlbums(next);
}
function renameAlbum(album: GalleryAlbum): void {
  const name = window.prompt('修改相册名称', album.name)?.trim();
  if (!name || name === album.name) return;
  const next = renameGalleryAlbum(galleryAlbums.value, album.id, name);
  if (next === galleryAlbums.value) { toastr.info('相册名称为空或已存在。', '柏宝绘'); return; }
  persistAlbums(next);
}
async function removeAlbum(album: GalleryAlbum): Promise<void> {
  const ok = await confirmDialog({ title: '删除相册', text: '删除「' + album.name + '」相册？图片文件不会删除，只会解除相册归属。', confirmText: '删除', tone: 'danger' });
  if (!ok) return;
  persistAlbums(deleteGalleryAlbum(galleryAlbums.value, album.id));
  if (activeAlbumId.value === album.id) activeAlbumId.value = '';
}
function moveSelectedToAlbum(albumId: string): void {
  const keys = [...selected.value];
  if (!keys.length || !albumId) return;
  let next = galleryAlbums.value;
  for (const album of next.albums) next = removeImagesFromGalleryAlbum(next, album.id, keys);
  next = assignImagesToGalleryAlbum(next, albumId, keys);
  persistAlbums(next);
  selected.value = new Set();
  selecting.value = false;
  toastr.success('已移动 ' + keys.length + ' 张图片到相册。', '柏宝绘');
}
function removeSelectedFromAlbum(): void {
  if (!activeAlbumId.value || !selected.value.size) return;
  persistAlbums(removeImagesFromGalleryAlbum(galleryAlbums.value, activeAlbumId.value, [...selected.value]));
  selected.value = new Set();
  selecting.value = false;
}
function setSelectedAsAlbumCover(album: GalleryAlbum): void {
  const key = [...selected.value][0];
  if (!key) return;
  persistAlbums(setGalleryAlbumCover(galleryAlbums.value, album.id, key));
  selected.value = new Set();
  selecting.value = false;
  toastr.success('相册封面已设置。', '柏宝绘');
}


/**
 * 静态路由 /user/images/* 服务端做 decodeURIComponent(users.js createRouteHandler),
 * 故逐段编码:中文名浏览器本会自动编码,但角色名里的 # ? 不编码会被当成 URL 片段/查询。
 */
function imageSrc(folder: string, file: string): string {
  return `/user/images/${encodeURIComponent(folder)}/${encodeURIComponent(file)}`;
}

/** 从 bbi_<nameHash>_<swipe>_<promptHash>-<genId>.<ext> 里取 genId,取不到则回退原文件名。 */
function downloadName(characterName: string, file: string): string {
  const genId = file.match(/-([^-.]+)\.[a-z0-9]+$/i)?.[1];
  return genId ? imageDownloadFileName(file, characterName, genId) : file;
}

/* —— 提示词:当前聊天直接读 extra,其余走侧写 —— */

/**
 * 归一化路径 → 提示词全文。两个来源合用一张表:
 * - load() 时从**当前聊天**的 extra 预填(零网络开销,让本聊天的存量老图也有提示词);
 * - 点图未命中时取侧写 json 回填。
 * 取不到的记 null 并留在表里,免得反复点同一张图反复打 404。
 */
const promptCache = ref(new Map<string, string | null>());

/** 侧写/extra 里存的都是 tag 原文,统一在这里解析成人读的全文(与卡片同一口径)。
 *  meta(画师串/vibe/采样参数)是只读溯源信息,追加在后面;它不在可编辑的 tag 文本里。 */
function renderPrompt(rawTag: string, seed: number | null, meta?: GenerationMeta): string {
  const text = formatPromptText(parseImageTagContent(rawTag));
  if (!text) return '';
  const lines = [text];
  if (seed !== null) lines.push(`Seed: ${seed}`);
  if (meta) lines.push(formatGenerationMeta(meta));
  return lines.filter(Boolean).join('\n\n');
}

/**
 * 扫当前聊天的 extra,把 path → 提示词全部收进缓存。
 *
 * 只扫当前这一个聊天:跨全库反查提示词曾评估过,单个角色的 chats 目录就能到 GB 级、
 * 且 /api/chats/get 整文件返回无分页,扫下去必然卡死。本聊天已在内存里,白拿。
 */
function seedPromptsFromChat(): void {
  const chat = getContext()?.chat;
  if (!Array.isArray(chat)) return;
  const next = new Map(promptCache.value);
  for (const message of chat) {
    const store = readStore(message);
    if (!store) continue;
    for (const bucket of Object.values(store)) {
      for (const list of Object.values(bucket)) {
        for (const entry of list) {
          if (!entry?.path || !entry.prompt) continue;
          next.set(normalizeImagePath(entry.path), renderPrompt(entry.prompt, entry.seed ?? null, entry.meta));
        }
      }
    }
  }
  promptCache.value = next;
}

/**
 * 取侧写 json。走裸 fetch 不带 headers——静态路由不需要鉴权头
 * (与 backends/vibeStore.ts loadVibeData 同款)。
 * 任何失败(404 / 超时 / 不是 JSON)都返回 null 静默降级:老图本来就没有侧写,
 * 那是预期内的常态,不该报错也不该拦住灯箱。
 */
async function fetchSidecarPrompt(imagePath: string): Promise<string | null> {
  const sidecar = sidecarPathFor(imagePath);
  if (!sidecar) return null;
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), SIDECAR_TIMEOUT_MS);
  try {
    const response = await fetch(sidecar, { signal: controller.signal });
    if (!response.ok) return null;
    const data = (await response.json()) as Partial<BbiImageSidecar>;
    if (!data || typeof data.prompt !== 'string' || !data.prompt) return null;
    return renderPrompt(data.prompt, typeof data.seed === 'number' ? data.seed : null, data.meta);
  } catch {
    return null;
  } finally {
    clearTimeout(timer);
  }
}

async function load(): Promise<void> {
  loading.value = true;
  error.value = '';
  partialFailed.value = 0;
  // 刷新时重扫当前聊天:期间可能又生成了几张图,也可能切了聊天
  seedPromptsFromChat();
  try {
    // 只列 /folders 报上来的目录:/api/images/list 对不存在的目录会 mkdir,
    // 凭空猜名字会在 user/images 下攒出空文件夹。
    const folders = (await listUserImageFolders()).filter(
      folder => folder.startsWith(FOLDER_PREFIX) && folder !== ARTIST_PREVIEW_FOLDER,
    );
    const settled = await Promise.allSettled(
      folders.map(async folder => ({ folder, files: await listUserImages(folder) })),
    );

    const next: GalleryGroup[] = [];
    settled.forEach((result, i) => {
      if (result.status !== 'fulfilled') {
        partialFailed.value++;
        console.warn('[柏宝绘] 读取图库目录失败', folders[i], result.reason);
        return;
      }
      const { folder, files } = result.value;
      if (!files.length) return; // 删空后的残留目录不占位
      const name = folder.slice(FOLDER_PREFIX.length) || '未命名角色';
      next.push({
        folder,
        name,
        images: files.map(file => ({
          file,
          key: `user/images/${folder}/${file}`,
          src: imageSrc(folder, file),
          download: downloadName(name, file),
        })),
      });
    });

    // 当前聊天角色排最前,其余按名字排序——刚生成的图不用翻着找。
    const current = getContext()?.name2?.trim() ?? '';
    const collator = new Intl.Collator('zh-Hans-CN');
    next.sort((a, b) => {
      const rank = Number(b.name === current) - Number(a.name === current);
      return rank || collator.compare(a.name, b.name);
    });
    groups.value = next;
    // ⚠ 暂时禁用分组体积统计:作者不满意当前方案——逐张 HEAD 读 Content-Length,
    // 请求数随图库规模线性增长,进一次图库就是几百上千个后台请求。
    // 体积相关的计算、模板、CSS 与测试全部原样保留,恢复时解注下面这一行即可。
    // void measureSizes(next);
  } catch (e) {
    error.value = e instanceof Error ? e.message : String(e);
  } finally {
    loading.value = false;
  }
}

onMounted(() => {
  void load();
  window.addEventListener('bbi:gallery-exit-selection', exitSelecting);
});

/* —— 体积统计(⚠ 暂时禁用:load() 里的 measureSizes 调用已注释,理由见该处) —— */

/**
 * 归一化路径 → 字节数。**逐张 HEAD 量出来的**。
 *
 * 为什么只能这样:`/api/images/list` 只返回文件名,既无 size 也无 mtime
 * (服务端 util.js getImages 只 map 出 dirent.name),没有任何现成接口报体积。
 * HEAD 走静态路由 res.sendFile,实测 1~2ms 且无 body——比缩略图本身(图库直接加载原图,
 * 一个组就是十几 MB)便宜得多。
 *
 * 不进 localStorage 缓存:文件可能被外部改动,缓存过期没法感知,而重量一遍也就几十个
 * HEAD。页面活着期间按路径缓存即可,刷新按钮会重量。
 */
const sizes = ref(new Map<string, number>());
/** 还在量体积的分组数:>0 时总计后面显示「计算中」,免得把半截数字当成最终值。 */
const measuring = ref(0);

/**
 * 后台量体积:限并发逐张 HEAD。**不 await、不阻塞首屏**——图已经能看了,
 * 体积是附加信息,慢慢填上来即可。
 *
 * 已量过的路径跳过(刷新时大部分图没变,只有新增的那几张要量)。
 *
 * 攒批发布而非逐张写回:groupSize 要遍历组内全部图才能算出合计,每量到一张就发布一次
 * 等于让每个分组把自己重算 n 遍——几千张图时是平方级空转。攒够一批再推一次,
 * 「慢慢填上来」的观感不变。
 */
async function measureSizes(list: GalleryGroup[]): Promise<void> {
  const pending = list.flatMap(group => group.images).filter(image => !sizes.value.has(image.key));
  if (!pending.length) return;
  measuring.value++;
  // 未发布的增量。发布时**合并进当前值**而非整份替换:连点两次刷新会有两轮
  // measureSizes 并行,各自持有快照替换会把对方量到的数抹掉。
  const buffered = new Map<string, number>();
  const publish = (): void => {
    if (!buffered.size) return;
    const next = new Map(sizes.value);
    for (const [key, size] of buffered) next.set(key, size);
    buffered.clear();
    sizes.value = next;
  };
  try {
    await mapLimit(pending, REQUEST_CONCURRENCY, async image => {
      const probe = await probeUserImage(image.src);
      // 只记确定的数:探不到(网络错误)就留空,由 groupSize 按「还没量全」处理
      if (probe?.exists && probe.size !== null) {
        buffered.set(image.key, probe.size);
        if (buffered.size >= SIZE_PUBLISH_BATCH) publish();
      }
    });
  } finally {
    publish();
    measuring.value--;
  }
}

/** 一组的体积合计与完整度。量全了才是准数,否则文案要带「≥」。 */
function groupSize(group: GalleryGroup): { bytes: number; complete: boolean } {
  let bytes = 0;
  let known = 0;
  for (const image of group.images) {
    const size = sizes.value.get(image.key);
    if (size === undefined) continue;
    bytes += size;
    known++;
  }
  return { bytes, complete: known === group.images.length };
}

/** 分组角标上的体积文案;一张都没量出来时返回空串(不显示,而非显示 0 B)。 */
function groupSizeText(group: GalleryGroup): string {
  const { bytes, complete } = groupSize(group);
  if (!bytes) return '';
  const text = formatBytes(bytes);
  return complete ? text : `≥ ${text}`;
}

const totalSizeText = computed(() => {
  let bytes = 0;
  for (const size of sizes.value.values()) bytes += size;
  return bytes ? formatBytes(bytes) : '';
});

const filtered = computed(() => {
  const q = query.value.trim().toLowerCase();
  if (!q) return groups.value;
  return groups.value.filter(group => group.name.toLowerCase().includes(q));
});

const totalImages = computed(() => groups.value.reduce((n, g) => n + g.images.length, 0));
const promptGalleryImages = computed(() => groups.value.flatMap(group => group.images));

/* 默认折叠,仅记录手动展开的分组。旧 collapsed 列表不能反推哪些组是手动展开的。 */
const EXPANDED_KEY = 'bbi.ui.galleryExpanded.v1';

function loadExpanded(): Set<string> {
  try {
    const raw = JSON.parse(localStorage.getItem(EXPANDED_KEY) ?? '[]') as unknown;
    return new Set(Array.isArray(raw) ? raw.filter((v): v is string => typeof v === 'string') : []);
  } catch {
    return new Set();
  }
}

const expanded = ref<Set<string>>(loadExpanded());

/**
 * 已挂载过内容的分组。**只进不出**——收起不卸载,再展开时图还在,零请求。
 *
 * 折叠容器改为常驻后,若内容也无条件渲染,一进页就要挂满所有角色的图(默认全折叠),
 * 比卸载更糟;故用它兜底:没手动展开过的分组一张图都不渲染,展开后永久留在 DOM 里。
 */
const mounted = ref<Set<string>>(new Set(expanded.value));

function persistExpanded(next: Set<string>): void {
  try {
    localStorage.setItem(EXPANDED_KEY, JSON.stringify([...next]));
  } catch {
    /* localStorage 不可用时仅本次会话生效 */
  }
}

function toggleFold(folder: string): void {
  const open = !expanded.value.has(folder);
  // 首次展开时才挂内容;之后收起不再卸载。
  // 不必分两帧「先挂内容、下一帧再展开」——.gal-fold-wrap 自页面加载起就常驻且停在 0fr,
  // 过渡的起点值早已落定,同帧插入内容不影响它从 0fr 过渡到 1fr。
  if (open) mounted.value = new Set(mounted.value).add(folder);

  const next = new Set(expanded.value);
  if (open) next.add(folder);
  else next.delete(folder);
  expanded.value = next;
  persistExpanded(next);
}

/* 已显示数量仅在本次页面内保留,收起后再展开无需从第一批重来。 */
const visibleCounts = ref(new Map<string, number>());

function visibleImages(group: GalleryGroup): GalleryImage[] {
  return group.images.slice(0, visibleCounts.value.get(group.folder) ?? PREVIEW_COUNT);
}

function showMore(group: GalleryGroup): void {
  const count = visibleCounts.value.get(group.folder) ?? PREVIEW_COUNT;
  visibleCounts.value.set(group.folder, Math.min(count + PREVIEW_COUNT, group.images.length));
}

/* —— 多选操作 —— */

/** 长按缩略图进入多选；长按的那张会立即加入选择。 */
const selecting = ref(false);
const LONG_PRESS_MS = 430;
const LONG_PRESS_MOVE_LIMIT = 10;
let longPressTimer: ReturnType<typeof setTimeout> | undefined;
let longPressOrigin: { x: number; y: number; image: GalleryImage } | undefined;
let suppressNextThumbClick = false;

function clearLongPress(): void {
  if (longPressTimer) clearTimeout(longPressTimer);
  longPressTimer = undefined;
  longPressOrigin = undefined;
}

function onThumbPointerDown(image: GalleryImage, event: PointerEvent): void {
  if (selecting.value || exporting.value || event.button !== 0) return;
  clearLongPress();
  longPressOrigin = { x: event.clientX, y: event.clientY, image };
  longPressTimer = setTimeout(() => {
    const target = longPressOrigin?.image;
    if (!target || exporting.value) return;
    selecting.value = true;
    selected.value = new Set([target.key]);
    exportStatus.value = '';
    suppressNextThumbClick = true;
    clearLongPress();
  }, LONG_PRESS_MS);
}

function onThumbPointerMove(event: PointerEvent): void {
  if (!longPressOrigin) return;
  if (Math.abs(event.clientX - longPressOrigin.x) + Math.abs(event.clientY - longPressOrigin.y) > LONG_PRESS_MOVE_LIMIT) clearLongPress();
}

function onThumbPointerEnd(): void {
  clearLongPress();
}
/** 已勾选的图(归一化路径 key,跨分组唯一)。 */
const selected = ref(new Set<string>());
const deleting = ref(false);
const directoryExportAvailable = canExportGalleryToDirectory();
const exportPhase = ref<'picking' | 'writing' | ''>('');
const exportStatus = ref('');
let exportController: AbortController | undefined;
const exporting = computed(() => Boolean(exportPhase.value));
onBeforeUnmount(() => {
  exportController?.abort();
  window.removeEventListener('bbi:gallery-exit-selection', exitSelecting);
});

const selectedCount = computed(() => selected.value.size);

function selectedImages(): GalleryImage[] {
  return groups.value.flatMap(group => group.images).filter(image => selected.value.has(image.key));
}

function exitSelecting(): void {
  if (exporting.value) return;
  selecting.value = false;
  selected.value = new Set();
  exportStatus.value = '';
}

function toggleSelected(image: GalleryImage): void {
  if (exporting.value) return;
  const next = new Set(selected.value);
  if (next.has(image.key)) next.delete(image.key);
  else next.add(image.key);
  selected.value = next;
}

/** 本组是否整组选中(空组不算)。 */
function groupAllSelected(group: GalleryGroup): boolean {
  return group.images.length > 0 && group.images.every(image => selected.value.has(image.key));
}

function someSelected(group: GalleryGroup): boolean {
  return !groupAllSelected(group) && group.images.some(image => selected.value.has(image.key));
}

/**
 * 整组全选/取消。**作用于整组而非当前可见的那批**——懒加载只是渲染策略,
 * 用户说「全选这个角色」指的是这个角色的全部图片,不该因为没往下翻而少选。
 */
function toggleGroup(group: GalleryGroup): void {
  if (exporting.value) return;
  const next = new Set(selected.value);
  if (groupAllSelected(group)) group.images.forEach(image => next.delete(image.key));
  else group.images.forEach(image => next.add(image.key));
  selected.value = next;
}

/** 点图:选择态勾选,否则放大。 */
function onThumbClick(image: GalleryImage): void {
  if (suppressNextThumbClick) {
    suppressNextThumbClick = false;
    return;
  }
  if (selecting.value) toggleSelected(image);
  else void open(image);
}

async function exportSelected(): Promise<void> {
  if (!directoryExportAvailable || loading.value || deleting.value || exporting.value) return;
  const targets = selectedImages();
  if (!targets.length) return;

  const controller = new AbortController();
  exportController = controller;
  exportPhase.value = 'picking';
  exportStatus.value = '等待系统打开目录选择窗口。如果没有弹出，可点「结束等待」。';
  try {
    // The directory picker must open in the button's click handler, before any other await.
    const directory = await pickGalleryExportDirectory();
    if (controller.signal.aborted) return;
    exportPhase.value = 'writing';
    exportStatus.value = `正在导出 0/${targets.length} 张`;
    const { written, failed } = await exportGalleryImages(directory, targets, controller.signal, progress => {
      if (!controller.signal.aborted) {
        exportStatus.value = `正在导出 ${progress.written + progress.failed}/${targets.length} 张`;
      }
    });
    const remaining = targets.length - written - failed;
    exportStatus.value = [
      controller.signal.aborted && '已停止导出',
      `已导出 ${written} 张到「${directory.name}」`,
      failed > 0 && `${failed} 张失败`,
      remaining > 0 && `${remaining} 张未完成`,
    ].filter(Boolean).join('，');
  } catch (error) {
    if (controller.signal.aborted) return;
    if (error instanceof DOMException && error.name === 'AbortError') {
      // AbortError can also mean the host declined to open the picker.
      exportStatus.value = '没有选到导出目录。如果手机 TT 没有弹出窗口，可在大图中单张保存。';
      return;
    }
    console.warn('[柏宝绘] 无法打开图库导出目录', error);
    exportStatus.value = '当前客户端未能打开目录选择窗口，可在大图中单张保存。';
  } finally {
    if (exportController === controller) {
      exportController = undefined;
      exportPhase.value = '';
    }
  }
}

function stopExport(): void {
  exportController?.abort();
  if (exportPhase.value === 'picking') {
    exportController = undefined;
    exportPhase.value = '';
    exportStatus.value = '已结束等待。如果手机 TT 没有弹出窗口，可在大图中单张保存。';
  }
}

/**
 * 删除选中的图。**只删文件,不碰聊天记录**(理由见文件顶部注释)。
 *
 * 删完做三件事:标记缺失(让本会话里已打开的楼层卡片立刻降级,不必等它自己 404)、
 * 就地从列表摘掉(不重新 load,免得把用户的展开态和已加载批次全重置)、清理体积缓存。
 */
async function deleteSelected(): Promise<void> {
  if (!selectedCount.value || deleting.value || exporting.value) return;
  const targets = selectedImages();
  if (!targets.length) return;

  const ok = await confirmDialog({
    title: `删除 ${targets.length} 张图片`,
    text:
      `将从磁盘删除这 ${targets.length} 张图片及其提示词侧写文件，无法恢复。\n\n` +
      '聊天记录不会被改动：楼层卡片会显示「图片文件已删除」并退回可重新生成的状态。',
    confirmText: '删除',
    tone: 'danger',
  });
  if (!ok || deleting.value || exporting.value) return;

  deleting.value = true;
  try {
    // 逐张容错:一张失败不该中断其余的(mapLimit 会 reject 整体,故在回调里自己接住)
    const results = await mapLimit(targets, REQUEST_CONCURRENCY, async image => {
      try {
        // 传 key 而非 src:src 是给 <img> 用的逐段编码路径,而删除接口要的是解码后的
        // 磁盘路径(ST /api/images/delete 直接 path.join,不做 decodeURIComponent)。
        // key 与 markImagesMissing / sizes 同一口径,中文目录名不会打偏到 404。
        await deleteImageFileOnly(image.key);
        return { key: image.key, ok: true };
      } catch (e) {
        console.warn('[柏宝绘] 删除图片失败', image.key, e);
        return { key: image.key, ok: false };
      }
    });

    const done = new Set(results.filter(r => r.ok).map(r => r.key));
    const failed = results.length - done.size;

    if (done.size) {
      // 已打开的楼层卡片据此立刻降级(key 本就是归一化路径,与 missingImages 同口径)
      markImagesMissing(done);
      // 就地摘除:不 load(),否则用户的展开态与已加载批次全被重置
      groups.value = groups.value
        .map(group => ({ ...group, images: group.images.filter(image => !done.has(image.key)) }))
        .filter(group => group.images.length > 0);
      const nextSizes = new Map(sizes.value);
      done.forEach(key => nextSizes.delete(key));
      sizes.value = nextSizes;
    }

    if (done.size) { let nextAlbums = galleryAlbums.value; for (const key of done) nextAlbums = removeGalleryImageFromAllAlbums(nextAlbums, key); persistAlbums(nextAlbums); }
    // 删除操作结束后清空已选数量；失败的图片仍留在图库中，可重新长按选择。
    selected.value = new Set();
    selecting.value = false;

    if (failed) toastr.error(`${failed} 张删除失败，详情见控制台`, '柏宝绘');
    else toastr.success(`已删除 ${done.size} 张图片`, '柏宝绘');
  } finally {
    deleting.value = false;
  }
}

/** 正在取侧写的那张图(点击后到灯箱打开之间,给个转圈别让人以为没点上)。 */
const pending = ref('');

/**
 * 点图:先备好提示词再开灯箱。
 *
 * 必须**先 await 再 openLightbox**:灯箱是命令式 h() 渲染的一次性组件,
 * props 不是响应式的,晚到的提示词补不进去。
 */
async function open(image: GalleryImage): Promise<void> {
  let prompt = promptCache.value.get(image.key);
  if (prompt === undefined) {
    pending.value = image.key;
    try {
      prompt = await fetchSidecarPrompt(image.key);
      // null 也要落缓存:记住「这张确实没有」,免得每次点都再打一轮 404
      promptCache.value = new Map(promptCache.value).set(image.key, prompt);
    } finally {
      pending.value = '';
    }
  }
  openLightbox({ src: image.src, filename: image.download, prompt: prompt ?? '' });
}
</script>

<template>
  <section class="bbi-page">
    <div class="bbi-page-head">
      <h2 class="bbi-title bbi-title-sub">图库</h2>
      <button class="gal-icon-btn" type="button" title="重新读取" :disabled="loading || exporting" @click="load">
        <Icon name="refresh" />
      </button>
    </div>
    <hr class="bbi-rule" />

    <!-- 工具条:只搜角色名(文件名是哈希,搜了没意义) -->
    <div class="gal-toolbar">
      <input v-model="query" class="bbi-input gal-search" placeholder="搜索角色名" />
      <span class="gal-count">
        {{ groups.length }} 位角色 · {{ totalImages }} 张<template v-if="totalSizeText">
          · {{ totalSizeText }}<span v-if="measuring" class="gal-measuring">+</span>
        </template>
      </span>
    </div>

    <PromptGalleryPanel :images="promptGalleryImages" />

    <section class="gal-album-manager" aria-label="自定义相册管理">
      <div class="gal-album-heading"><strong>自定义相册</strong><span>{{ galleryAlbums.albums.length }} 个</span><button class="bbi-btn bbi-btn-sm" type="button" @click="createAlbum">＋ 新建</button></div>
      <div v-if="activeAlbumId" class="gal-album-openbar">
        <button class="bbi-btn bbi-btn-sm" type="button" @click="activeAlbumId = ''; selected = new Set(); selecting = false">← 返回相册列表</button>
        <strong>{{ galleryAlbums.albums.find(item => item.id === activeAlbumId)?.name }}</strong><span>{{ albumImages.length }} 张</span>
      </div>
      <div v-if="activeAlbumId" class="gal-album-layout-controls">
        <button class="bbi-btn bbi-btn-sm" :class="{ 'is-active': albumLayout === 'grid' }" type="button" @click="setAlbumLayout('grid')">网格</button>
        <button class="bbi-btn bbi-btn-sm" :class="{ 'is-active': albumLayout === 'spread' }" type="button" @click="setAlbumLayout('spread')">铺开（6张）</button>
        <button class="bbi-btn bbi-btn-sm" :class="{ 'is-active': albumLayout === 'flip' }" type="button" @click="setAlbumLayout('flip')">翻页（单张）</button>
        <span class="gal-album-page-label">{{ albumPage + 1 }} / {{ albumPageCount }}</span>
        <button class="bbi-btn bbi-btn-sm" type="button" :disabled="albumPage <= 0" @click="changeAlbumPage(-1)">上一页</button>
        <button class="bbi-btn bbi-btn-sm" type="button" :disabled="albumPage >= albumPageCount - 1" @click="changeAlbumPage(1)">下一页</button>
      </div>
      <div v-else-if="galleryAlbums.albums.length" class="gal-album-shelf-wrap"><div class="gal-album-shelf-pager" v-if="albumShelfPageCount > 1"><button class="bbi-btn bbi-btn-sm" type="button" :disabled="safeAlbumShelfPage <= 0" @click="changeAlbumShelfPage(-1)">上一页</button><span class="gal-album-page-label">{{ safeAlbumShelfPage + 1 }} / {{ albumShelfPageCount }}</span><button class="bbi-btn bbi-btn-sm" type="button" :disabled="safeAlbumShelfPage >= albumShelfPageCount - 1" @click="changeAlbumShelfPage(1)">下一页</button></div><div class="gal-album-shelf">
        <article v-for="album in visibleShelfAlbums" :key="album.id" class="gal-album-card">
          <button class="gal-album-cover" type="button" @click="activeAlbumId = album.id; albumPage = 0; query = '';" :title="'打开' + album.name">
            <img v-if="albumCoverSrc(album)" :src="albumCoverSrc(album)" alt="">
            <span v-else class="gal-album-cover-empty">ALBUM</span>
          </button>
          <strong>{{ album.name }}</strong><small>{{ album.imageKeys.length }} 张</small>
          <div class="gal-album-actions"><button class="bbi-btn bbi-btn-sm" type="button" @click="renameAlbum(album)">改名</button><button class="bbi-btn bbi-btn-sm" type="button" @click="triggerAlbumCoverUpload(album.id)">封面上传</button><button class="bbi-btn bbi-btn-sm" type="button" @click="openCrop(album)">裁剪封面</button><button class="bbi-btn bbi-btn-sm bbi-btn-danger" type="button" @click="removeAlbum(album)">删除</button></div>
        </article>
      </div></div>
      <p v-else class="gal-state-inline">自定义相册可独立整理图片，不影响角色目录或原图文件。</p>
      <input ref="albumCoverInput" class="gal-cover-file" type="file" accept="image/*" hidden @change="uploadAlbumCover" />
      <div v-if="cropOpen" class="gal-crop-overlay" role="dialog" aria-modal="true" aria-label="调整相册封面" @click.self="closeCrop">
        <div class="gal-crop-dialog">
          <h3>调整封面取景</h3>
          <div ref="cropViewport" class="gal-crop-viewport" @pointerdown="cropPointerDown" @pointermove="cropPointerMove" @pointerup="cropPointerEnd" @pointercancel="cropPointerEnd" @lostpointercapture="cropPointerEnd">
            <img ref="cropImage" :src="cropSource" alt="封面裁剪预览" draggable="false">
            <div class="gal-crop-frame"></div>
          </div>
          <label class="gal-crop-control">缩放 <input v-model.number="cropZoom" type="range" min="1" max="3" step="0.05" @input="updateCropPosition"><span>{{ cropZoom.toFixed(2) }}×</span></label>
          <label class="gal-crop-control">水平位置 <input v-model.number="cropX" type="range" min="0" max="100" step="1" @input="updateCropPosition"><span>{{ cropX }}%</span></label>
          <label class="gal-crop-control">垂直位置 <input v-model.number="cropY" type="range" min="0" max="100" step="1" @input="updateCropPosition"><span>{{ cropY }}%</span></label>
          <div class="gal-crop-actions"><button class="bbi-btn bbi-btn-sm" type="button" @click="closeCrop">取消</button><button class="bbi-btn bbi-btn-sm" type="button" @click="cropZoom = 1; cropX = 50; cropY = 50; updateCropPosition()">重置</button><button class="bbi-btn bbi-btn-sm" type="button" @click="saveCrop">保存封面</button></div>
        </div>
      </div>
      <div v-if="activeAlbumId" class="gal-album-images">
        <p v-if="!albumImages.length" class="gal-state-inline">此相册为空，或图片文件已不存在。</p>
        <ul v-else class="gal-grid" :class="{ 'gal-album-spread-grid': albumLayout === 'spread', 'gal-album-flip-grid': albumLayout === 'flip' }">
          <li v-for="image in albumVisibleImages" :key="image.key" class="gal-cell">
            <button class="gal-thumb" :class="{ 'is-selectable': selecting, 'is-selected': selecting && selected.has(image.key) }" type="button" :disabled="exporting" @pointerdown="onThumbPointerDown(image, $event)" @pointermove="onThumbPointerMove" @pointerup="onThumbPointerEnd" @pointercancel="onThumbPointerEnd" @click="onThumbClick(image)">
              <img class="gal-img" :src="image.src" :alt="image.file" loading="lazy"><span v-if="selecting" class="gal-check"><Icon v-if="selected.has(image.key)" name="check" :size="13" /></span>
            </button>
          </li>
        </ul>
        <button v-if="albumImages.length > albumVisibleImages.length" class="bbi-btn bbi-btn-sm gal-more" type="button" @click="showMoreAlbumImages">再显示 {{ Math.min(24, albumImages.length - albumVisibleImages.length) }} 张</button>
      </div>
    </section>

    <!-- 选择态操作条:紧跟工具条、sticky 吸顶。
         放这里而非列表末尾:呼出它的「选择」钮就在上一行,一按就看见(摆到底部的话,
         角色多时按下去屏幕上什么都不动,像没生效);吸顶又保证往下翻多久都还在。 -->
    <div v-if="selecting" class="gal-actionbar">
      <span class="gal-actionbar-count">已选 {{ selectedCount }} 张</span>
      <button
        class="bbi-btn bbi-btn-sm"
        type="button"
        :disabled="!selectedCount || deleting || exporting"
        @click="selected = new Set()"
      >
        清空
      </button>
      <button
        class="bbi-btn bbi-btn-sm gal-export"
        type="button"
        :disabled="!selectedCount || loading || deleting || exporting || !directoryExportAvailable"
        @click="exportSelected"
      >
        <Icon name="download" />
        导出到目录
      </button>
      <button v-if="exporting" class="bbi-btn bbi-btn-sm gal-stop-export" type="button" @click="stopExport">
        {{ exportPhase === 'picking' ? '结束等待' : '停止导出' }}
      </button>
      <button
        class="bbi-btn bbi-btn-sm bbi-btn-danger"
        type="button"
        :disabled="!selectedCount || deleting || exporting"
        @click="deleteSelected"
      >
        <Icon name="trash" />
        {{ deleting ? '删除中…' : '删除' }}
      </button>
      <label class="gal-album-move">移动至相册
        <select class="bbi-input" :value="''" @change="moveSelectedToAlbum(($event.target as HTMLSelectElement).value); ($event.target as HTMLSelectElement).value = ''" :disabled="!selectedCount || exporting">
          <option value="">选择目标…</option><option v-for="album in galleryAlbums.albums" :key="album.id" :value="album.id">{{ album.name }}</option>
        </select>
      </label>
      <button v-if="activeAlbumId" class="bbi-btn bbi-btn-sm" type="button" :disabled="!selectedCount || exporting" @click="removeSelectedFromAlbum">从本相册移除</button>
      <button v-if="activeAlbumId && selectedCount === 1" class="bbi-btn bbi-btn-sm" type="button" :disabled="exporting" @click="setSelectedAsAlbumCover(galleryAlbums.albums.find(item => item.id === activeAlbumId)!)">设为封面</button>
      <p v-if="exportStatus || !directoryExportAvailable" class="gal-export-status" role="status">
        {{ exportStatus || '当前客户端无法选择导出目录，可在大图中单张保存。' }}
      </p>
    </div>

    <p v-if="partialFailed" class="gal-warn">
      有 {{ partialFailed }} 个角色目录读取失败，未在下方列出（详情见控制台）。
    </p>

    <!-- 读取中 / 出错 / 空 / 列表 -->
    <div v-if="loading && !groups.length" class="gal-state">
      <Icon name="refresh" :size="26" class="gal-spin" />
      <p class="gal-state-title">正在读取图库…</p>
    </div>

    <div v-else-if="error" class="gal-state">
      <Icon name="gallery" :size="34" />
      <p class="gal-state-title">读取失败</p>
      <p class="gal-state-hint">{{ error }}</p>
      <button class="bbi-btn bbi-btn-sm" type="button" @click="load"><Icon name="refresh" /> 重试</button>
    </div>

    <div v-else-if="!groups.length" class="gal-state">
      <Icon name="gallery" :size="34" />
      <p class="gal-state-title">还没有图片</p>
      <p class="gal-state-hint">在聊天里生成图片后，会按角色自动归类到这里。</p>
    </div>

    <p v-else-if="!filtered.length" class="gal-state-inline">没有匹配「{{ query }}」的角色。</p>

    <div v-else class="gal-groups">
      <section
        v-for="group in filtered"
        :key="group.folder"
        class="gal-group"
        :class="{ 'is-collapsed': !expanded.has(group.folder) }"
      >
        <!-- 标题行是「一个容器 + 内部若干独立控件」而非单个大按钮:选择态要在这一行里
             放整组全选的复选框,而 <button> 里不能嵌 <button>/<input>(HTML 非法且
             点击会双触发)。故折叠触发器单独是一颗按钮,复选框与它并排。 -->
        <div class="gal-fold-head">
          <label v-if="selecting" class="gal-group-check" :title="`全选${group.name}`">
            <input
              type="checkbox"
              class="bbi-checkbox"
              :checked="groupAllSelected(group)"
              :indeterminate="someSelected(group)"
              :aria-label="`全选${group.name}`"
              :disabled="exporting"
              @change="toggleGroup(group)"
            />
          </label>
          <button
            class="gal-fold-trigger"
            type="button"
            :aria-expanded="expanded.has(group.folder)"
            :title="expanded.has(group.folder) ? `收起${group.name}` : `展开${group.name}`"
            @click="toggleFold(group.folder)"
          >
            <Icon name="chevron" class="gal-caret" :class="{ 'is-collapsed': !expanded.has(group.folder) }" />
            <span class="gal-name">{{ group.name }}</span>
            <span class="gal-badge">{{ group.images.length }}</span>
            <span v-if="groupSizeText(group)" class="gal-size">{{ groupSizeText(group) }}</span>
          </button>
        </div>

        <!-- 折叠容器常驻 DOM(grid 1fr→0fr 只把高度归零),<img> 不卸载:
             /user/images 静态路由 sendFile 不带 maxAge,默认 Cache-Control: max-age=0,
             重挂一次就是一张图一个条件请求(Firefox 更是 no-store,整份重下)。
             公网连 ST 时这些往返全压在延迟上,收起再展开会白屏一拍。同 floor/card.css。 -->
        <div class="gal-fold-wrap" :class="{ 'is-collapsed': !expanded.has(group.folder) }">
          <div class="gal-fold-inner">
            <div v-if="mounted.has(group.folder)" class="gal-fold-body">
              <ul class="gal-grid">
                <li v-for="image in visibleImages(group)" :key="image.file" class="gal-cell">
                  <button
                    class="gal-thumb"
                    :class="{
                      'is-busy': pending === image.key,
                      'is-selectable': selecting,
                      'is-selected': selecting && selected.has(image.key),
                    }"
                    type="button"
                    :title="selecting ? image.file : `放大 ${image.file}`"
                    :aria-pressed="selecting ? selected.has(image.key) : undefined"
                    :disabled="exporting"
                    @pointerdown="onThumbPointerDown(image, $event)"
                    @pointermove="onThumbPointerMove"
                    @pointerup="onThumbPointerEnd"
                    @pointercancel="onThumbPointerEnd"
                    @click="onThumbClick(image)"
                  >
                    <img class="gal-img" :src="image.src" :alt="`${group.name} 的生成图`" loading="lazy" />
                    <!-- 勾选角标:只在选择态出现,选中时填充主色 -->
                    <span v-if="selecting" class="gal-check" aria-hidden="true">
                      <Icon v-if="selected.has(image.key)" name="check" :size="13" />
                    </span>
                  </button>
                </li>
              </ul>
              <button
                v-if="group.images.length > visibleImages(group).length"
                class="bbi-btn bbi-btn-sm gal-more"
                type="button"
                @click="showMore(group)"
              >
                <Icon name="plus" />
                再显示 {{ Math.min(PREVIEW_COUNT, group.images.length - visibleImages(group).length) }} 张
              </button>
            </div>
          </div>
        </div>
      </section>
    </div>

  </section>
</template>

<style scoped>
.gal-album-manager{margin:12px 0 16px;padding:12px;border:1px solid var(--bbi-border);border-radius:var(--bbi-radius-md);background:var(--bbi-surface)}
.gal-album-heading,.gal-album-openbar{display:flex;align-items:center;gap:8px;margin-bottom:10px}
.gal-album-heading span,.gal-album-openbar span{font-size:12px;color:var(--bbi-ink-muted)}
.gal-album-heading button{margin-left:auto}
.gal-album-shelf{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:10px}
.gal-album-card{display:flex;min-width:0;flex-direction:column;align-items:center;gap:5px;padding:8px;border:1px solid var(--bbi-border);border-radius:10px;background:var(--bbi-surface-2)}
.gal-album-card strong{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:12px}
.gal-album-card small{color:var(--bbi-ink-muted);font-size:11px}
.gal-album-cover{width:100%;aspect-ratio:1;border:0;border-radius:7px;overflow:hidden;padding:0;background:var(--bbi-surface);cursor:pointer}
.gal-album-cover img{width:100%;height:100%;object-fit:cover}
.gal-album-cover-empty{display:grid;width:100%;height:100%;place-items:center;color:var(--bbi-ink-muted);font-size:12px}
.gal-album-actions{display:flex;gap:5px;flex-wrap:wrap;justify-content:center}
.gal-album-shelf-pager{display:flex;align-items:center;justify-content:center;gap:8px;margin:8px 0}.gal-album-images{margin-top:10px}.gal-album-layout-controls{display:flex;align-items:center;gap:6px;flex-wrap:wrap;margin:8px 0}.gal-album-layout-controls .is-active{border-color:var(--bbi-primary);background:var(--bbi-surface-2)}.gal-album-page-label{font-size:12px;color:var(--bbi-ink-muted)}.gal-album-spread-grid{grid-template-columns:repeat(3,minmax(0,1fr))}.gal-album-flip-grid{grid-template-columns:minmax(0,1fr);max-width:min(540px,100%);margin-inline:auto}.gal-album-flip-grid .gal-img{max-height:70vh;object-fit:contain}.gal-cover-file{display:none}
.gal-crop-overlay{position:fixed;inset:0;z-index:1200;display:grid;place-items:center;padding:14px;background:rgba(0,0,0,.62)}
.gal-crop-dialog{width:min(520px,100%);max-height:90vh;overflow:auto;padding:14px;border:1px solid var(--bbi-border);border-radius:14px;background:var(--bbi-surface);box-shadow:0 12px 40px rgba(0,0,0,.3)}
.gal-crop-dialog h3{margin:0 0 12px;font-size:16px}
.gal-crop-viewport{position:relative;width:min(100%,420px);aspect-ratio:1;margin:0 auto 14px;overflow:hidden;background:#111;touch-action:none;cursor:grab}
.gal-crop-viewport:active{cursor:grabbing}.gal-crop-viewport img{position:absolute;left:0;top:0;max-width:none;max-height:none;user-select:none;pointer-events:none}
.gal-crop-frame{position:absolute;inset:0;border:1px solid rgba(255,255,255,.9);box-shadow:0 0 0 999px rgba(0,0,0,.22);pointer-events:none}
.gal-crop-control{display:grid;grid-template-columns:70px 1fr 52px;gap:8px;align-items:center;margin:10px 0;font-size:12px}.gal-crop-control input{width:100%}.gal-crop-control span{text-align:right;color:var(--bbi-ink-muted)}
.gal-crop-actions{display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap;margin-top:12px}
.gal-album-move{display:flex;align-items:center;gap:6px;font-size:12px}
.gal-album-move select{max-width:170px}
@media(max-width:480px){.gal-album-shelf{grid-template-columns:repeat(2,minmax(0,1fr))}.gal-album-move{width:100%}}

/* —— 题首右侧刷新 —— */
.gal-icon-btn {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  padding: 0;
  border: 0;
  border-radius: var(--bbi-radius-sm);
  background: transparent;
  color: var(--bbi-ink-muted);
  cursor: pointer;
  transition:
    color 0.15s,
    background 0.15s;
}
.gal-icon-btn:hover:not(:disabled) {
  color: var(--bbi-accent);
  background: var(--bbi-surface-2);
}
.gal-icon-btn:disabled {
  cursor: default;
  opacity: 0.5;
}

/* —— 工具条 —— */
.gal-toolbar {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}
.gal-search {
  flex: 1 1 auto;
  min-width: 0;
  padding: 6px 10px;
}
.gal-count {
  flex: 0 0 auto;
  font-size: 12px;
  color: var(--bbi-ink-muted);
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}
/* 体积还在量:总计后跟一个「+」示意「至少这么多,还在加」。
   不用转圈——工具条里多一个动效太吵,而这个加号静态也读得懂。 */
.gal-measuring {
  margin-left: 1px;
  opacity: 0.6;
}

.gal-warn {
  margin: 0 0 12px;
  padding: 8px 12px;
  border-radius: var(--bbi-radius-sm);
  background: var(--bbi-warning-soft);
  color: var(--bbi-warning);
  font-size: 12px;
}

/* —— 空/错/载入态 —— */
.gal-state {
  display: grid;
  place-items: center;
  gap: 10px;
  padding: 80px 20px;
  color: var(--bbi-ink-soft);
  text-align: center;
}
.gal-state-title {
  margin: 0;
  font-size: 15px;
  color: var(--bbi-ink);
}
.gal-state-hint {
  margin: 0;
  max-width: 34em;
  font-size: 12.5px;
  word-break: break-word;
}
.gal-state-inline {
  margin: 0;
  padding: 40px 16px;
  text-align: center;
  font-size: 13px;
  color: var(--bbi-ink-muted);
}
.gal-spin {
  animation: gal-rotate 0.9s linear infinite;
  color: var(--bbi-accent);
}
@keyframes gal-rotate {
  to {
    transform: rotate(360deg);
  }
}
@media (prefers-reduced-motion: reduce) {
  .gal-spin {
    animation: none;
  }
}

/* —— 分组 —— */
/* —— 分组卡片 ——
   与设置页 .bbi-sections 同款节奏(gap 12px):每组一张有边框的卡,
   收起时仍是一条实体标题栏,不会塌成一行浮字。
   与角色页共用「无框折叠头」语汇的差别在于:那边组内是灰白表单,
   这边是彩色缩略图,不给围合就镇不住。 */
.gal-groups {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.gal-group {
  border: 1px solid var(--bbi-line);
  border-radius: var(--bbi-radius);
  background: var(--bbi-surface);
  /* 刻意不写 gap:.gal-fold-wrap 收成 0fr 后 gap 仍然占位,
     加了边框就会在卡片底部露出一条死白。间距一律由各自的 padding 给。 */
}

/* 标题行整体可点:左箭头 + 角色名 + 张数(与角色管理页同款折叠语汇)。
   卡片化之后头部自带 padding 并撑满圆角,hover 有底色反馈。
   选择态下这一行还要放整组全选的复选框,故外层是普通 div、折叠触发器是内部那颗按钮
   (<button> 里嵌 <input type=checkbox> 是非法嵌套,点击会双触发)。 */
.gal-fold-head {
  display: flex;
  align-items: center;
  /* 圆角与 hover 底色仍由本层给:它才是撑满卡片宽度的那一层 */
  border-radius: var(--bbi-radius) var(--bbi-radius) 0 0;
  transition: background var(--bbi-dur) var(--bbi-ease);
}
.gal-fold-head:hover {
  background: var(--bbi-surface-2);
}
/* 折叠触发器:占满标题行剩余宽度,自己不画背景(底色在父层,连复选框一起变) */
.gal-fold-trigger {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1 1 auto;
  min-width: 0;
  padding: 11px 14px;
  border: 0;
  border-radius: inherit;
  background: transparent;
  color: inherit;
  font-family: var(--bbi-font-sans);
  text-align: left;
  cursor: pointer;
}
.gal-fold-trigger:focus-visible {
  outline: 2px solid var(--bbi-accent);
  outline-offset: -2px;
}
/* 复选框在最左侧,与触发器共享这一行的 hover 底色;
   padding 只给左右,高度靠标题行自身撑开,免得比触发器矮一截。
   尺寸/配色一律由全局 .bbi-checkbox 给,这里只清 margin——
   粉彩主题把 .bbi-checkbox 改成了自绘(背景勾 14px 居中),自己再改小会把勾挤到边上。 */
.gal-group-check {
  display: inline-flex;
  align-items: center;
  align-self: stretch;
  flex: 0 0 auto;
  padding: 0 2px 0 12px;
  cursor: pointer;
}
.gal-group-check .bbi-checkbox {
  margin: 0;
}
/* 有复选框时触发器的左 padding 收窄,免得箭头被推得太靠右 */
.gal-group-check + .gal-fold-trigger {
  padding-left: 8px;
}
/* 圆角只在两端瞬时切换,不参与过渡:收起中途的「下两角正在变圆」会让 .gal-fold-body
   那条满宽 border-top 的线头戳出圆角外(hover 有底色时尤其明显)。
   展开时立刻恢复直角(0s 无延迟),收起时等高度收完再变圆(0s + --bbi-dur 延迟)。 */
.gal-group.is-collapsed > .gal-fold-head {
  border-radius: var(--bbi-radius);
  transition:
    background var(--bbi-dur) var(--bbi-ease),
    border-radius 0s var(--bbi-dur);
}
.gal-caret {
  flex: 0 0 auto;
  color: var(--bbi-ink-muted);
  transition:
    transform var(--bbi-dur) var(--bbi-ease),
    color 0.15s;
}
.gal-caret.is-collapsed {
  transform: rotate(-90deg);
}
.gal-fold-trigger:hover .gal-caret,
.gal-fold-trigger:focus-visible .gal-caret {
  color: var(--bbi-accent);
}
.gal-name {
  min-width: 0;
  font-size: 14px;
  font-weight: 600;
  color: var(--bbi-ink);
  word-break: break-word;
}
.gal-badge {
  flex: 0 0 auto;
  padding: 2px 9px;
  border-radius: var(--bbi-radius-pill);
  background: var(--bbi-surface-2);
  color: var(--bbi-ink-soft);
  font-family: var(--bbi-font-mono);
  font-size: 11px;
  font-weight: 600;
  line-height: 1.6;
}
/* 体积:跟在张数角标右边,不给底色——它是附注不是标签,压过角色名就喧宾夺主了。
   margin-left:auto 把它推到行尾,与右侧留白对齐。 */
.gal-size {
  flex: 0 0 auto;
  margin-left: auto;
  padding-left: 8px;
  color: var(--bbi-ink-muted);
  font-family: var(--bbi-font-mono);
  font-size: 11px;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.gal-fold-wrap {
  display: grid;
  grid-template-rows: 1fr;
  transition: grid-template-rows var(--bbi-dur) var(--bbi-ease);
}
.gal-fold-wrap.is-collapsed {
  grid-template-rows: 0fr;
}
@media (prefers-reduced-motion: reduce) {
  .gal-fold-wrap {
    transition: none;
  }
}
.gal-fold-inner {
  min-height: 0;
  overflow: hidden;
}
/* padding 与分隔线都放这一层:它是 inner 的子级,收起时随 0fr 一并被裁掉,
   不会像挂在 inner 上那样留下一截撑开的残高(同 Collapsible.vue)。
   左 padding 12px + .gal-grid 自身 2px = 14px,正好与标题栏箭头左缘对齐。 */
.gal-fold-body {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 12px;
  border-top: 1px solid var(--bbi-line);
}

/* —— 缩略图网格 —— */
.gal-grid {
  list-style: none;
  margin: 0;
  padding: 2px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(118px, 1fr));
  gap: 8px;
}
.gal-cell {
  min-width: 0;
}
.gal-thumb {
  display: block;
  width: 100%;
  padding: 0;
  border: 1px solid var(--bbi-line);
  border-radius: var(--bbi-radius-sm);
  background: var(--bbi-surface-2);
  cursor: zoom-in;
  overflow: hidden;
  transition:
    border-color var(--bbi-dur) var(--bbi-ease),
    box-shadow var(--bbi-dur) var(--bbi-ease),
    transform var(--bbi-dur) var(--bbi-ease);
}
.gal-thumb:hover {
  border-color: var(--bbi-accent);
  box-shadow: 0 8px 20px -12px var(--bbi-overlay);
  transform: translateY(-1px);
}
.gal-thumb:focus-visible {
  outline: 2px solid var(--bbi-accent);
  outline-offset: 2px;
}
/* 取侧写提示词的那一小会儿:降透明度示意「在忙」,不改布局免得网格抖动 */
.gal-thumb.is-busy {
  opacity: 0.55;
  cursor: progress;
}
/* 选择态:光标改指针(点击不再是放大),选中时主色描边 + 轻微内缩示意「被拿起」 */
.gal-thumb.is-selectable {
  cursor: pointer;
  position: relative;
}
.gal-thumb.is-selected {
  border-color: var(--bbi-accent);
  box-shadow: 0 0 0 2px var(--bbi-accent) inset;
}
.gal-thumb.is-selected .gal-img {
  opacity: 0.72;
}
/* 勾选角标:右上角圆形。未选中时是半透明底的空圈(提示「这里可以点选」),
   选中后填主色显白勾。 */
.gal-check {
  position: absolute;
  top: 5px;
  right: 5px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 19px;
  height: 19px;
  border: 1.5px solid var(--bbi-surface);
  border-radius: 50%;
  background: var(--bbi-overlay);
  color: #fff;
}
.gal-thumb.is-selected .gal-check {
  background: var(--bbi-accent);
  border-color: var(--bbi-accent);
}
/* 固定 3:4 竖构图:生图多为竖版,统一比例让整格网格对齐,溢出由 cover 裁切 */
.gal-img {
  display: block;
  width: 100%;
  aspect-ratio: 3 / 4;
  object-fit: cover;
}

.gal-more {
  align-self: center;
}

/* —— 选择态操作条 ——
   紧跟工具条 + sticky 吸顶:呼出它的「选择」钮就在上一行,一按就看见;
   往下翻多久它都还在,不用滚回顶部才能删。
   top 给 calc(-1 * pad):滚动容器是 .bbi-body,它有 --bbi-page-pad 的内边距,
   滚动视口顶边落在内边距处;top:0 会让操作条停在内边距下沿、上方露出一条缝
   让缩略图从那里滚过去。抵消掉内边距才贴齐真实顶边(同 base.css 的 .bbi-modal-head)。 */
.gal-actionbar {
  position: sticky;
  top: calc(-1 * var(--bbi-page-pad));
  z-index: 2;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  padding: 10px 12px;
  border: 1px solid var(--bbi-line);
  border-radius: var(--bbi-radius);
  /* 不透明底:下面是缩略图网格,半透明会把图透上来,数字读不清 */
  background: var(--bbi-surface);
  box-shadow: 0 6px 18px -14px var(--bbi-overlay);
}
.gal-actionbar-count {
  flex: 1 1 auto;
  font-size: 12.5px;
  color: var(--bbi-ink-soft);
  font-variant-numeric: tabular-nums;
}
.gal-export-status {
  flex-basis: 100%;
  margin: 0;
  font-size: 12.5px;
  color: var(--bbi-ink-soft);
  overflow-wrap: anywhere;
}
/* .bbi-btn-danger 只声明在 ConfirmDialog 的 scoped 块里(base.css 没有),
   本组件要用就得把 base 与 hover 两条整份复制过来——只补 hover 的话平时是默认墨色、
   鼠标一过才变红,静态截图完全看不出问题。 */
.bbi-btn-danger {
  color: var(--bbi-danger);
  border-color: var(--bbi-line-strong);
}
.bbi-btn-danger:hover:not(:disabled) {
  color: var(--bbi-danger);
  border-color: var(--bbi-danger);
  background: var(--bbi-danger-soft);
}

@media (max-width: 640px) {
  .gal-grid {
    grid-template-columns: repeat(auto-fill, minmax(96px, 1fr));
  }
  .gal-name {
    font-size: 13px;
  }
}
</style>
