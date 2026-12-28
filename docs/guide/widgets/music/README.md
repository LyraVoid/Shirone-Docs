---
title: 音乐播放器
createTime: 2026/09/01 00:42:00
permalink: /guide/widgets/music/
---

侧栏音乐播放器是 Shirone 最复杂的可选组件，由 `musicConfig.ts` 统一配置，支持四种数据源模式。它挂在持久侧栏中，Swup 站内导航**不会中断播放**。

> [!NOTE]
> **持久化全局播放器**
> Shirone 音乐播放器挂载于 Swup 页面持久层。在站内点击链接切换文章与独立页面时，音乐将保持连续播放而不中断。

## 三重启用条件

音乐功能必须**同时满足**以下三项才加载渲染（缺一即零 DOM、零请求）：

1. `musicConfig.enable` 为 `true`（全局开关）
2. 数据源至少包含一首有效曲目（或合法的 Meting 歌单 ID）
3. `sidebarConfig.components` 中 `type: "music"` 条目存在且 `enable: true`

## 配置速览

```ts title="src/config/musicConfig.ts"
export const musicConfig = withUserConfig("music", {
  enable: true,
  provider: "mixed",        // "local" | "custom" | "meting" | "mixed"
  meting: {
    server: "netease",      // Meting 服务（网易云等）
    type: "playlist",
    id: "14164869977",      // 歌单 ID
  },
  defaultVolume: 0.7,       // 初始音量
  defaultMode: "sequence",  // 初始播放模式
})
```

## 四种数据源模式

### 1. local 本地独立模式（默认）

```ts
provider: "local"
```

数据源为 `src/data/music.ts`。零外部 API 依赖、首屏毫秒级就绪、静态打包直出、**断网也能正常播放**。

### 2. custom 自定义列表模式

```ts
provider: "custom",
tracks: [
  {
    id: "song-1",
    title: "曲目名",
    artist: "艺术家",
    cover: "https://…/cover.jpg",   // 封面（可外链）
    source: "https://…/audio.mp3",  // 音频地址（可外链）
    duration: 240,                  // 时长秒数（可选）
  },
],
```

直接在配置中传入曲目数组，无需修改通用数据文件，适合临时挂几首外链歌。

### 3. meting 云端歌单模式

```ts
provider: "meting",
meting: { server: "netease", type: "playlist", id: "14164869977" },
```

接入 Meting API（网易云、QQ 音乐、酷狗等），客户端异步按需拉取海量曲库与封面。**依赖外部接口可用性**。

### 4. mixed 混合增强模式（推荐）

```ts
provider: "mixed",
meting: { server: "netease", type: "playlist", id: "14164869977" },
```

首屏立即播放本地曲目，后台无感拉取 Meting 远端歌单并在就绪后无缝扩容；断网或接口故障时**自动静默降级**为本地曲目，绝不报错破版。

## 播放初始状态

```ts
defaultVolume: 0.7,       // 0 ~ 1
defaultMode: "sequence",  // 初始播放模式
```

两个字段只定义**首次初始化**的音量与播放模式。播放器挂载后由持久侧栏运行时持有当前曲目、播放位置、音量与模式——Swup 切页不会重读默认值或重建播放器。

## 挂载到侧栏

```ts title="src/config/sidebarConfig.ts"
{ type: "music", enable: true, slot: "top" }
```

`slot: "top"` 固定在侧栏顶部；播放器卡片包含专辑封面、歌曲信息、进度条、播放/上一首/下一首/音量控制。

## 实战示例

**开箱即用的混合模式**

```ts title="src/config/musicConfig.ts"
{
  enable: true,
  provider: "mixed",
  meting: { server: "netease", type: "playlist", id: "你的歌单ID" },
  defaultVolume: 0.5,
  defaultMode: "sequence",
}
```

**纯本地离线歌单**

```ts title="src/data/music.ts"
// 维护曲目清单（id/title/artist/cover/source/duration）
```

```ts title="src/config/musicConfig.ts"
{
  enable: true,
  provider: "local",
  defaultVolume: 0.6,
  defaultMode: "sequence",
}
```

## 常见问题

::: collapse
- 播放器不出现

  按三重条件逐层检查：`musicConfig.enable` → 数据源是否有有效曲目/歌单 ID → `sidebarConfig` 中 music 条目 `enable: true`。任一不满足即零 DOM（设计行为）。

- Meting 歌单拉取失败

  Meting 依赖第三方 API 服务，接口波动时 `mixed` 模式会自动降级为本地曲目；`meting` 纯云端模式则会暂时无歌单。配置一个有曲目的本地数据源是最稳的兜底。

- 切页后音乐会重头播吗

  不会。播放器挂在 Swup 容器外的持久侧栏中，站内导航全程连续播放，进度与状态保持。

- 音量每次刷新都回到默认吗

  `defaultVolume` 只作用于首次初始化；访客调整后的音量由播放器运行时持有（会话内保持）。
:::

## 完整播放器与歌词

点侧栏播放器标题右侧的展开按钮即可打开完整播放器。桌面上是双栏，手机上是全屏，可以切换封面、歌词和播放队列。只想保留侧栏时，把 `fullPlayer` 设为 `false`。

```yaml title="config/music.yaml"
fullPlayer: true
showLyrics: true
parseMetadata: false
```

`showLyrics` 控制侧栏歌词入口，当前曲目有歌词来源时才显示。在线曲目用接口返回的歌词地址。本地曲目可在 `data/music.ts` 填 `lyrics`，也可以在音频旁放同名的 `.lrc`。译文填 `translation`，或在 `lyricsById` 里按曲目 ID 覆盖。带时间戳的歌词会跟随播放进度，点一句就能跳到对应位置。

想直接用音频文件里的标题、歌手或封面，可开启 `parseMetadata`，然后把曲目登记为 `{ source: "/music/demo.mp3" }`。文件放在 `public/music/`。已有的手填字段会优先使用，外链音频仍需填写 `id`、`title` 和 `source`。

### 外链音频配本站歌词

音频放在外链也能用本站的歌词。把 LRC 放进 `public/music/lyrics/`，再在 `config/music.yaml` 按曲目 ID 指定路径。音频地址照旧。

```yaml title="config/music.yaml"
lyricsById:
  demo:
    lyrics: "/music/lyrics/demo.lrc"
```

把 `demo` 换成实际的曲目 ID。歌词文件会随站点部署，配置里的路径从 `public/` 下一级写起。

## 封面

`cover` 是侧栏用的普通图。想给完整播放器单独配一张大图，在曲目上填 `coverHD`。高清图等到打开完整播放器、显示当前封面时才加载，加载失败时继续用普通图。

`coverEffect` 设置初始样式，可选 `rotating-cookie`（曲奇形旋转，默认）、`swaying-square`（圆角方形轻摆）、`circle`（正圆）、`rounded-square`（圆角方形）、`disc`（唱片）或 `slanted`（斜切圆角）。点侧栏封面可以轮流试一遍，刷新后回到配置值。桌面完整播放器的封面也能切换样式，手机全屏时点封面会打开歌词。
