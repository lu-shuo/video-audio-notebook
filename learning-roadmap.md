# 前端音视频学习路线

> 目标：封装一个支持点播、直播，兼容 Web 和移动设备的前端播放器 JS 库

---

## 阶段一：音视频基础理论

### 1.1 编解码基础

- **视频编码格式**
  - H.264 (AVC)：最广泛支持，兼容性最好
  - H.265 (HEVC)：压缩率更高，移动端逐步普及
  - VP8 / VP9：Google 开源，WebRTC 常用
  - AV1：新一代开放标准，YouTube/Netflix 在用
- **音频编码格式**
  - AAC：主流，兼容性好
  - MP3：老牌，广泛支持
  - Opus：WebRTC 标准，低延迟
  - PCM：无损，体积大
- **关键概念**
  - 码率（Bitrate）、帧率（FPS）、分辨率
  - I 帧 / P 帧 / B 帧（关键帧与差分帧）
  - GOP（Group of Pictures）
  - 量化参数 QP、CRF

### 1.2 封装格式（容器格式）

| 格式 | 特点 | 适用场景 |
|------|------|----------|
| MP4 (MPEG-4) | 最通用，支持 H.264/H.265/AAC | 点播 |
| FLV | Flash 时代产物，低延迟 | 直播推流 |
| MKV | 开放格式，支持多音轨字幕 | 本地播放 |
| WebM | 开放 Web 标准，VP8/VP9 | Web 点播 |
| TS (MPEG-TS) | 流式传输，HLS 分片格式 | 直播分片 |
| fMP4 | 分片 MP4，DASH/HLS 现代化格式 | 直播/点播 |

### 1.3 流媒体协议

- **HLS (HTTP Live Streaming)**
  - Apple 发明，`.m3u8` 索引 + `.ts`/`.fmp4` 分片
  - 延迟：普通 10-30s，低延迟 HLS (LLHLS) 可到 2-5s
  - 兼容性最好，iOS Safari 原生支持
- **MPEG-DASH**
  - 国际标准，`.mpd` 描述文件 + 分片
  - 自适应码率（ABR）能力强
- **RTMP (Real-Time Messaging Protocol)**
  - Flash 协议，常用于推流端（OBS → 服务器）
  - 浏览器端已基本不支持播放
- **WebRTC**
  - 浏览器原生支持，超低延迟（< 1s）
  - 用于实时互动直播、视频会议
- **HTTP-FLV**
  - FLV 格式通过 HTTP 长连接传输
  - 延迟低（2-5s），国内直播广泛使用

---

## 阶段二：浏览器音视频 API

### 2.1 HTMLMediaElement

```js
const video = document.createElement('video')
video.src = 'https://example.com/video.mp4'
video.play()

// 关键属性
video.currentTime     // 当前播放时间
video.duration        // 总时长
video.buffered        // 已缓冲范围 (TimeRanges)
video.readyState      // 就绪状态 0-4
video.networkState    // 网络状态
video.playbackRate    // 播放速率
video.volume          // 音量
video.muted           // 静音

// 关键事件
video.addEventListener('loadedmetadata', () => {})  // 元数据加载完成
video.addEventListener('canplay', () => {})          // 可以开始播放
video.addEventListener('timeupdate', () => {})       // 播放进度更新
video.addEventListener('ended', () => {})            // 播放结束
video.addEventListener('error', () => {})            // 播放错误
video.addEventListener('waiting', () => {})          // 缓冲中（卡顿）
video.addEventListener('stalled', () => {})          // 网络停滞
```

### 2.2 MediaSource Extensions (MSE)

MSE 是实现自定义播放器的核心 API，允许 JS 动态向 `<video>` 喂数据。

```js
const mediaSource = new MediaSource()
video.src = URL.createObjectURL(mediaSource)

mediaSource.addEventListener('sourceopen', () => {
  // 创建 SourceBuffer，指定 MIME + codec
  const sb = mediaSource.addSourceBuffer('video/mp4; codecs="avc1.42E01E, mp4a.40.2"')

  // 追加二进制数据
  fetch('segment.mp4')
    .then(res => res.arrayBuffer())
    .then(buffer => {
      sb.appendBuffer(buffer)
    })

  sb.addEventListener('updateend', () => {
    // 数据追加完成，可以继续追加下一段
  })
})
```

**MSE 工作流程：**
```
fetch 分片数据 → ArrayBuffer → SourceBuffer.appendBuffer()
                                       ↓
                              HTMLVideoElement 解码播放
```

### 2.3 Web Audio API

```js
const audioCtx = new AudioContext()

// 从视频元素创建音频源
const source = audioCtx.createMediaElementSource(videoElement)

// 连接音频处理节点
const gainNode = audioCtx.createGain()
gainNode.gain.value = 0.5  // 音量控制

source.connect(gainNode)
gainNode.connect(audioCtx.destination)
```

**常用节点：**
- `GainNode`：音量控制
- `AnalyserNode`：频谱分析（可视化）
- `BiquadFilterNode`：均衡器
- `ConvolverNode`：混响效果

### 2.4 Encrypted Media Extensions (EME)

用于 DRM 版权保护播放（Widevine / FairPlay / PlayReady）。

```js
navigator.requestMediaKeySystemAccess('com.widevine.alpha', [{
  initDataTypes: ['cenc'],
  videoCapabilities: [{ contentType: 'video/mp4; codecs="avc1.42E01E"' }]
}]).then(access => access.createMediaKeys())
  .then(mediaKeys => video.setMediaKeys(mediaKeys))
```

### 2.5 WebRTC API

```js
// 获取本地媒体流
const stream = await navigator.mediaDevices.getUserMedia({
  video: true, audio: true
})

// RTCPeerConnection 建立点对点连接
const pc = new RTCPeerConnection({ iceServers: [...] })
stream.getTracks().forEach(track => pc.addTrack(track, stream))
```

---

## 阶段三：自适应码率（ABR）

### 3.1 HLS 协议深入

**M3U8 结构解析：**

```m3u8
#EXTM3U
#EXT-X-VERSION:3

# 主播放列表（Master Playlist）- 多码率
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=1280x720
720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1920x1080
1080p.m3u8
```

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10

# 媒体播放列表（Media Playlist）- 分片列表
#EXTINF:9.009,
http://media.example.com/001.ts
#EXTINF:9.009,
http://media.example.com/002.ts
#EXT-X-ENDLIST   # 点播结尾标记，直播没有这行
```

### 3.2 ABR 算法

```
带宽估算 → 选择合适码率分片 → 下载 → 追加到 SourceBuffer
    ↑                                          |
    └──────────── 持续监测下载速度 ←────────────┘
```

**核心指标：**
- 下载带宽（throughput）
- 缓冲区长度（buffer length）
- 切换平滑度（避免频繁切换）

---

## 阶段四：主流开源播放器源码研究

在封装自己的库之前，先研究成熟方案：

| 库 | 协议支持 | 特点 |
|----|----------|------|
| **hls.js** | HLS | 纯 JS，MSE 实现 HLS，最广泛使用 |
| **dash.js** | MPEG-DASH | DASH 参考实现 |
| **flv.js** | HTTP-FLV | 哔哩哔哩开源，国内直播常用 |
| **video.js** | 通用播放器框架 | 插件化架构，UI 完整 |
| **Shaka Player** | HLS + DASH | Google 出品，DRM 支持好 |
| **mpegts.js** | HLS/FLV/MPEG-TS | flv.js 继任者，功能更全 |

**重点研读：**
1. `hls.js` —— 理解 HLS 加载、分片管理、ABR 实现
2. `flv.js` / `mpegts.js` —— 理解 FLV demux、MSE 追加流程

---

## 阶段五：播放器库架构设计

### 5.1 整体架构

```
┌─────────────────────────────────────────────────────┐
│                    Player API 层                     │
│         play() pause() seek() setVolume()           │
├─────────────────────────────────────────────────────┤
│                    Core 层                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ 协议处理  │  │ 媒体管理  │  │    事件总线       │  │
│  │ HLS/DASH │  │ MSE 封装  │  │  EventEmitter    │  │
│  │ FLV/MP4  │  │ 缓冲管理  │  │                  │  │
│  └──────────┘  └──────────┘  └──────────────────┘  │
├─────────────────────────────────────────────────────┤
│                    适配层                           │
│  ┌──────────────┐  ┌──────────────────────────────┐ │
│  │  Web 适配器   │  │       移动端适配器             │ │
│  │ MSE / Native │  │  iOS HLS / Android WebView   │ │
│  └──────────────┘  └──────────────────────────────┘ │
├─────────────────────────────────────────────────────┤
│                    UI 层（可选）                      │
│         控制条、进度条、音量、全屏、画质切换            │
└─────────────────────────────────────────────────────┘
```

### 5.2 核心模块设计

```typescript
// 播放器主类
class Player {
  private mediaElement: HTMLVideoElement
  private loader: ILoader        // 数据加载器
  private demuxer: IDemuxer      // 解封装器
  private mse: MSEController     // MSE 控制器
  private abr: ABRController     // 码率自适应控制器
  private events: EventEmitter   // 事件系统

  constructor(container: HTMLElement, options: PlayerOptions) {}

  play(): Promise<void> {}
  pause(): void {}
  seek(time: number): void {}
  destroy(): void {}

  on(event: string, handler: Function): this {}
  off(event: string, handler: Function): this {}
}

// 加载器接口
interface ILoader {
  load(url: string): Promise<ArrayBuffer>
  abort(): void
}

// 解封装器接口
interface IDemuxer {
  demux(data: ArrayBuffer): DemuxedData
}
```

### 5.3 格式检测与加载器路由

```typescript
function detectFormat(url: string, mimeType?: string): Format {
  if (url.includes('.m3u8') || mimeType?.includes('mpegurl')) return 'hls'
  if (url.includes('.mpd') || mimeType?.includes('dash')) return 'dash'
  if (url.includes('.flv') || mimeType?.includes('flv')) return 'flv'
  return 'mp4'
}

function createLoader(format: Format): ILoader {
  switch (format) {
    case 'hls':  return new HLSLoader()
    case 'dash': return new DASHLoader()
    case 'flv':  return new FLVLoader()
    default:     return new NativeLoader()
  }
}
```

### 5.4 MSE 封装核心流程

```typescript
class MSEController {
  private mediaSource: MediaSource
  private sourceBuffers: Map<string, SourceBuffer> = new Map()

  async init(video: HTMLVideoElement): Promise<void> {
    this.mediaSource = new MediaSource()
    video.src = URL.createObjectURL(this.mediaSource)
    await new Promise(resolve =>
      this.mediaSource.addEventListener('sourceopen', resolve, { once: true })
    )
  }

  addSourceBuffer(type: 'video' | 'audio', mimeCodec: string): void {
    const sb = this.mediaSource.addSourceBuffer(mimeCodec)
    sb.mode = 'segments'
    this.sourceBuffers.set(type, sb)
  }

  async appendBuffer(type: 'video' | 'audio', data: ArrayBuffer): Promise<void> {
    const sb = this.sourceBuffers.get(type)!
    if (sb.updating) {
      await new Promise(resolve => sb.addEventListener('updateend', resolve, { once: true }))
    }
    sb.appendBuffer(data)
    await new Promise(resolve => sb.addEventListener('updateend', resolve, { once: true }))
  }

  // 移除已播放的缓冲，防止内存溢出
  evictBuffer(type: 'video' | 'audio', currentTime: number): void {
    const sb = this.sourceBuffers.get(type)!
    if (currentTime > 30) {
      sb.remove(0, currentTime - 20)
    }
  }
}
```

---

## 阶段六：直播特性实现

### 6.1 直播与点播的差异

| 特性 | 点播 | 直播 |
|------|------|------|
| 时长 | 固定 | 未知/无限 |
| seek | 支持 | 受限（DVR） |
| M3U8 | 有 `#EXT-X-ENDLIST` | 持续更新 |
| 缓冲策略 | 预加载 | 追边沿（catch up） |
| 延迟 | 不敏感 | 越低越好 |

### 6.2 直播追边沿策略

```typescript
class LiveEdgeController {
  private readonly TARGET_LATENCY = 3  // 目标延迟秒数

  catchUp(video: HTMLVideoElement, liveEdge: number): void {
    const latency = liveEdge - video.currentTime
    if (latency > this.TARGET_LATENCY + 2) {
      video.playbackRate = 1.25  // 加速追赶
    } else if (latency < this.TARGET_LATENCY - 1) {
      video.playbackRate = 0.9   // 放慢等待
    } else {
      video.playbackRate = 1
    }
  }
}
```

### 6.3 直播重连机制

```typescript
class LiveReconnector {
  private retryCount = 0
  private readonly MAX_RETRY = 5
  private readonly BASE_DELAY = 1000

  async reconnect(player: Player): Promise<void> {
    while (this.retryCount < this.MAX_RETRY) {
      const delay = this.BASE_DELAY * Math.pow(2, this.retryCount)  // 指数退避
      await sleep(delay)
      try {
        await player.reload()
        this.retryCount = 0
        return
      } catch {
        this.retryCount++
      }
    }
    player.emit('error', { code: 'LIVE_RECONNECT_FAILED' })
  }
}
```

---

## 阶段七：移动端兼容

### 7.1 iOS Safari 特殊处理

```typescript
const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent)

if (isIOS) {
  // iOS Safari 原生支持 HLS，直接赋值即可
  video.src = hlsUrl
} else {
  // 其他平台用 hls.js + MSE
  const hls = new HLS()
  hls.loadSource(hlsUrl)
  hls.attachMedia(video)
}
```

**iOS 坑点：**
- 不支持自动播放（需要用户手势触发）
- 全屏 API 不同（`webkitEnterFullscreen`）
- 需要 `playsinline` 属性支持内联视频
- MSE 支持有限（iOS 17+ 逐步改善）

```html
<video playsinline webkit-playsinline></video>
```

### 7.2 自动播放策略

```typescript
async function attemptAutoplay(video: HTMLVideoElement): Promise<void> {
  try {
    await video.play()
  } catch (err) {
    if ((err as Error).name === 'NotAllowedError') {
      // 浏览器阻止自动播放，尝试静音播放
      video.muted = true
      try {
        await video.play()
        showUnmuteButton()  // 提示用户点击取消静音
      } catch {
        showPlayButton()    // 等待用户手势
      }
    }
  }
}
```

### 7.3 全屏适配

```typescript
class FullscreenManager {
  enter(element: HTMLElement): void {
    if (element.requestFullscreen) {
      element.requestFullscreen()
    } else if ((element as any).webkitRequestFullscreen) {
      (element as any).webkitRequestFullscreen()
    }
  }

  exit(): void {
    if (document.exitFullscreen) {
      document.exitFullscreen()
    } else if ((document as any).webkitExitFullscreen) {
      (document as any).webkitExitFullscreen()
    }
  }

  onChange(handler: (isFullscreen: boolean) => void): void {
    document.addEventListener('fullscreenchange', () => handler(!!document.fullscreenElement))
    document.addEventListener('webkitfullscreenchange', () =>
      handler(!!(document as any).webkitFullscreenElement)
    )
  }
}
```

---

## 阶段八：性能优化

### 8.1 内存管理

- **SourceBuffer 清理**：定期移除已播放的早期分片，防止内存无限增长
- **对象池**：复用 ArrayBuffer、Uint8Array 等频繁创建的对象
- 在事件监听和回调中注意避免内存泄漏，`destroy()` 时清理所有监听器

### 8.2 网络优化

```typescript
// 带宽探测（调和平均值，对低值更敏感）
class BandwidthEstimator {
  private samples: number[] = []

  addSample(bytes: number, durationMs: number): void {
    const bps = (bytes * 8 * 1000) / durationMs
    this.samples.push(bps)
    if (this.samples.length > 5) this.samples.shift()
  }

  getBandwidth(): number {
    const sum = this.samples.reduce((acc, v) => acc + 1 / v, 0)
    return this.samples.length / sum
  }
}
```

### 8.3 首帧优化

- 优先加载含关键帧（I 帧）的首个分片
- 使用 Service Worker 缓存常用分片
- 合理设置 CDN 缓存策略

---

## 阶段九：库封装与发布

### 9.1 项目结构

```
my-player/
├── src/
│   ├── core/
│   │   ├── player.ts          # 主类
│   │   ├── events.ts          # 事件系统
│   │   └── errors.ts          # 错误定义
│   ├── loaders/
│   │   ├── hls-loader.ts
│   │   ├── flv-loader.ts
│   │   └── fetch-loader.ts
│   ├── mse/
│   │   └── mse-controller.ts
│   ├── abr/
│   │   └── abr-controller.ts
│   ├── live/
│   │   ├── live-edge.ts
│   │   └── reconnector.ts
│   ├── adapters/
│   │   └── ios-adapter.ts
│   ├── ui/                    # 可选 UI 组件
│   └── index.ts               # 公共 API 入口
├── dist/
│   ├── my-player.esm.js
│   ├── my-player.cjs.js
│   └── my-player.umd.js
├── package.json
├── vite.config.ts
└── tsconfig.json
```

### 9.2 构建配置（Vite Library Mode）

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import dts from 'vite-plugin-dts'

export default defineConfig({
  build: {
    lib: {
      entry: 'src/index.ts',
      name: 'MyPlayer',
      fileName: (format) => `my-player.${format}.js`,
      formats: ['es', 'cjs', 'umd']
    }
  },
  plugins: [dts({ rollupTypes: true })]
})
```

### 9.3 公共 API 设计

```typescript
// src/index.ts
export { Player } from './core/player'
export type { PlayerOptions, PlayerEvents } from './core/types'
export { isHLSSupported, isMSESupported } from './utils/support'
```

```typescript
// 选项类型
export interface PlayerOptions {
  src: string
  type?: 'hls' | 'dash' | 'flv' | 'mp4' | 'auto'
  autoplay?: boolean
  muted?: boolean
  volume?: number
  live?: boolean
  hlsConfig?: Partial<HLSConfig>
}

// 事件类型
export interface PlayerEvents {
  ready: void
  play: void
  pause: void
  ended: void
  timeupdate: { currentTime: number; duration: number }
  buffering: { buffering: boolean }
  error: PlayerError
  qualitychange: { quality: QualityLevel }
}
```

---

## 各阶段参考资料

---

### 阶段一：音视频基础理论

#### 书籍
- **《FFmpeg 从入门到精通》** — 刘歧 / 赵文杰著，系统讲解音视频基础 + FFmpeg 实战，是国内最好的入门书之一
- **《数字视频技术》** — 了解数字信号、采样、编码原理，偏学术，选读
- **《H.264 and MPEG-4 Video Compression》** — Iain Richardson 著，深入理解 H.264 编码原理（英文，进阶）

#### 在线资料
- [Video and Audio APIs — MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Video_and_audio_APIs) — 权威入门
- [Digital Video Introduction（GitHub）](https://github.com/leandromoreira/digital_video_introduction) — 图文并茂讲解编解码原理，强烈推荐，有中文版
- [H.264 is Magic — Sid Bala](https://sidbala.com/h-264-is-magic/) — 用通俗语言解释 H.264 帧类型和 GOP
- [The Codec Guide — Streaminglearningcenter](https://streaminglearningcenter.com/codecs) — 覆盖主流编解码格式对比

#### 工具实践
- **FFmpeg 官方文档** — `ffprobe` 查看文件信息，`ffmpeg` 转码实验
  ```bash
  # 查看视频详细信息
  ffprobe -v quiet -print_format json -show_format -show_streams input.mp4
  # 转为 HLS
  ffmpeg -i input.mp4 -codec: copy -start_number 0 -hls_time 10 -hls_list_size 0 -f hls output.m3u8
  ```

---

### 阶段二：浏览器音视频 API

#### 官方文档（首选）
- [MDN HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) — 最权威的属性/事件参考
- [MDN MediaSource Extensions](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource) — MSE 完整 API
- [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) — 音频处理节点详解
- [W3C MSE 规范](https://www.w3.org/TR/media-source/) — 底层规范，遇到边界问题时查阅

#### 教程 & 文章
- [Media Source Extensions — Web.dev](https://web.dev/articles/media-source) — Google 官方 MSE 教程
- [Working with MediaSource — MDN Guide](https://developer.mozilla.org/en-US/docs/Web/API/MediaSource/Using_the_MediaSource_Extensions_API)
- [Web Audio API Book（在线免费）](https://webaudioapi.com/book/) — Boris Smus 著，系统讲解 Web Audio
- [Can I use MSE](https://caniuse.com/mediasource) — 随时查各浏览器兼容性

#### 实验项目
- [MSE Demo — Nick Desaulniers](https://nickdesaulniers.github.io/netfix/) — 用 MSE 手写一个最简播放器，必做

---

### 阶段三：自适应码率（ABR）

#### 规范文档
- [HLS 规范 RFC 8216](https://datatracker.ietf.org/doc/html/rfc8216) — 官方协议规范，M3U8 标签权威参考
- [Low-Latency HLS (LLHLS) 草案](https://developer.apple.com/documentation/http-live-streaming) — Apple 开发者文档
- [MPEG-DASH 规范](https://dashif.org/guidelines/) — DASH 工业论坛规范

#### 论文 & 深度文章
- **BOLA 算法论文**：_BOLA: Near-Optimal Bitrate Adaptation for Online Videos_ — hls.js 默认 ABR 算法原论文
- **MPC 算法论文**：_A Control-Theoretic Approach for Dynamic Adaptive Video Streaming_ — 另一种主流 ABR 算法
- [HLS.js ABR 设计文档](https://github.com/video-dev/hls.js/blob/master/docs/design.md) — 直接看工程实现
- [Understanding HLS — Apple WWDC Session](https://developer.apple.com/videos/play/wwdc2016/504/) — Apple 官方视频讲解

#### 工具
- [HLS Stream Creator](https://github.com/bentasker/HLS-Stream-Creator) — 本地生成测试用 HLS 流
- [Eyevinn/stream-analyzer](https://github.com/Eyevinn/stream-analyzer) — 分析 HLS/DASH 流质量

---

### 阶段四：开源播放器源码研究

#### 必读源码（按优先级）

| 项目 | 重点读的模块 | 原因 |
|------|-------------|------|
| [hls.js](https://github.com/video-dev/hls.js) | `src/controller/`、`src/loader/`、`src/abr/` | 架构最清晰，注释完善 |
| [mpegts.js](https://github.com/xqq/mpegts.js) | `src/demux/`、`src/core/` | FLV demux 最佳参考 |
| [Shaka Player](https://github.com/shaka-project/shaka-player) | `lib/media/`、`lib/hls/` | DRM + 多协议支持参考 |
| [video.js](https://github.com/videojs/video.js) | `src/js/player.js`、`src/js/plugin.js` | 插件化架构参考 |

#### 配套文档
- [hls.js API 文档](https://github.com/video-dev/hls.js/blob/master/docs/API.md) — 配合源码阅读
- [Shaka Player 教程](https://shaka-player-demo.appspot.com/docs/api/tutorial-welcome.html)

---

### 阶段五：播放器架构设计

#### 书籍
- **《JavaScript 设计模式与开发实践》** — 曾探著，事件系统、观察者、策略模式等在播放器中大量使用
- **《Clean Architecture》** — Robert C. Martin，理解分层架构的通用原则

#### 文章
- [How to Build a Video Player — Mux Blog](https://www.mux.com/blog/building-a-custom-html5-video-player) — 工程实践向
- [前端播放器架构设计 — 字节跳动技术博客](https://mp.weixin.qq.com/s) — 国内大厂实战经验（搜索关键词：`字节 播放器架构`）
- [xgplayer 设计思路](https://github.com/bytedance/xgplayer) — 字节西瓜播放器开源，可读设计文档

---

### 阶段六：直播特性

#### 文章 & 文档
- [Low Latency HLS — Apple Developer](https://developer.apple.com/documentation/http-live-streaming/enabling_low-latency_hls) — LLHLS 官方实现指南
- [WebRTC for the Curious（在线免费书）](https://webrtcforthecurious.com/) — WebRTC 原理深入，有中文版
- [直播延迟优化 — Mux Blog](https://www.mux.com/blog/what-is-low-latency-live-streaming) — 讲解各协议延迟对比

#### 工具
- [SRS（Simple Realtime Server）](https://github.com/ossrs/srs) — 国内最流行的开源直播服务器，本地搭建直播环境
- [OBS Studio](https://obsproject.com/) — 本地推流测试

---

### 阶段七：移动端兼容

#### 官方文档
- [Safari HTML Video Guide — Apple](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/Using_HTML5_Audio_Video/) — iOS Safari 视频官方说明
- [Autoplay Policy — Chrome Developers](https://developer.chrome.com/blog/autoplay/) — Chrome 自动播放策略详解
- [Fullscreen API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API) — 全屏兼容性处理

#### 文章
- [iOS Safari Video Issues — CSS Tricks](https://css-tricks.com/video-playback-on-ios/) — iOS 视频播放常见坑汇总
- [Mobile Video Best Practices — Web.dev](https://web.dev/articles/fast-playback-with-preload) — 移动端播放优化建议

---

### 阶段八：性能优化

#### 文章
- [Preload Videos — Web.dev](https://web.dev/articles/fast-playback-with-preload) — 预加载策略详解
- [Memory Management in hls.js](https://github.com/video-dev/hls.js/blob/master/docs/design.md#buffer-management) — 缓冲管理设计
- [Service Worker for Media Caching — Google](https://developer.chrome.com/docs/workbox/serving-cached-audio-and-video/) — SW 缓存音视频分片

#### 性能分析工具
- Chrome DevTools → **Performance** 面板 — 帧率、主线程耗时
- Chrome DevTools → **Media** 面板 — 查看 MSE 事件、解码器状态
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/) — 自动检测播放器性能问题

---

### 阶段九：库封装与发布

#### 工具文档
- [Vite Library Mode](https://vitejs.dev/guide/build.html#library-mode) — 官方文档
- [vite-plugin-dts](https://github.com/qmhc/vite-plugin-dts) — TypeScript 类型声明生成
- [npm 发布指南](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages)
- [Semantic Versioning](https://semver.org/lang/zh-CN/) — 版本号规范

#### 参考项目（作为发布标准对标）
- [hls.js package.json](https://github.com/video-dev/hls.js/blob/master/package.json) — 看 exports、main、module 字段配置
- [tsup](https://tsup.egoist.dev/) — 比 Vite 更轻量的库打包工具，备选方案

---

## 工具总览

| 工具 | 用途 |
|------|------|
| [FFmpeg](https://ffmpeg.org/) | 转码、切片、生成测试素材 |
| [MediaInfo](https://mediaarea.net/en/MediaInfo) | 查看音视频元数据 |
| [SRS](https://github.com/ossrs/srs) | 本地搭建 RTMP/HLS/HTTP-FLV 直播服务器 |
| [OBS Studio](https://obsproject.com/) | 本地推流 |
| Chrome DevTools Media Panel | 调试 MSE 状态、解码器事件 |
| [Bento4](https://www.bento4.com/) | MP4/fMP4 文件分析、DASH 分片工具 |
| [HLS.js Demo](https://hls-js.netlify.app/demo/) | 在线测试 HLS 流 |

---

## 推荐学习路径（资料顺序）

```
1. digital_video_introduction（GitHub）→ 建立感性认识
2. MDN HTMLMediaElement + MSE 文档 → 动手写 Demo
3. FFmpeg 实操（转码 / 切 HLS）→ 验证理论
4. HLS RFC 8216 → 精读 M3U8 标签
5. hls.js 源码（controller 层）→ 看工程化实现
6. MSE Demo（nickdesaulniers/netfix）→ 自己实现一遍
7. mpegts.js demux 模块 → 理解二进制解析
8. WebRTC for the Curious → 直播低延迟原理
9. 《JavaScript 设计模式与开发实践》→ 架构设计支撑
10. Vite Library Mode 文档 → 封装发布
```

---

## 学习顺序建议

```
第 1 周：理论基础（编解码、封装格式、协议概念）
第 2 周：浏览器 API（HTMLMediaElement、MSE、Web Audio）
第 3 周：HLS 协议深入 + hls.js 源码阅读
第 4 周：实现简易 HLS 播放器（fetch m3u8 → 解析 → MSE 喂数据）
第 5 周：flv.js / mpegts.js 源码 + FLV demux 原理
第 6 周：直播特性（追边沿、重连、低延迟）
第 7 周：移动端兼容（iOS/Android 适配）
第 8 周：性能优化 + ABR 算法
第 9-10 周：整体架构设计 + 库封装 + 发布
```
