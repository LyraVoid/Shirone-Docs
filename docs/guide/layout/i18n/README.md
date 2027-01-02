---
title: 多语言与国际化
createTime: 2026/09/01 03:40:00
permalink: /guide/layout/i18n/
---

Shirone 支持两层国际化能力：内置 **10 种界面语言包**（按 `siteConfig.lang` 或页面 locale 切换 UI 词条，支持 `i18nConfig` / `config/i18n.yaml` 自定义覆盖），以及**可选的静态多语言站点**（`siteConfig.localization`，默认关闭，零额外负担）。

## 单语界面配置

在 `src/config/siteConfig.ts`（或内容仓 `config/site.yaml`）设置默认语言：

```ts
export const siteConfig = withUserConfig("site", {
  lang: "zh_CN",
});
```

内置支持 10 种语言代码：`en`、`es`、`id`、`ja`、`ko`、`th`、`tr`、`vi`、`zh_CN`、`zh_TW`。

## 覆盖内置 UI 文案

无需直接修改源码词典。在 `src/config/i18nConfig.ts`（包模式为 `shirone/config/i18nConfig.ts`）或内容仓 `config/i18n.yaml` 中按语言代码覆盖 `I18nKey`（键名见 `src/i18n/i18nKey.ts`）：

```yaml title="config/i18n.yaml"
zh_CN:
  home: "首页"
  search: "搜索"
en:
  home: "Home"
  search: "Search"
ja:
  home: "ホーム"
  search: "検索"
```

带 `{placeholder}` 的文案必须保留同名占位符。该配置只处理界面固定词条，不翻译文章正文或数据内容。

## 开启静态多语言站点（可选）

在 `src/config/siteConfig.ts` 或内容仓 `config/site.yaml` 中启用 `localization`：

```yaml title="config/site.yaml"
lang: "zh_CN"
localization:
  enable: true
  # 字典代码 → 单段 URL 前缀；默认语言必须列出
  locales:
    zh_CN: "/"
    en: "/en/"
    ja: "/ja/"
  # 默认语言是否也带前缀；true 时默认语言不能使用 "/"
  prefixDefaultLocale: false
```

### 四套标识与校验规则

- **字典代码**：`en`、`es`、`id`、`ja`、`ko`、`th`、`tr`、`vi`、`zh_CN`、`zh_TW` 之一；
- **URL 前缀**：单段 URL 安全字符（如 `/zh/`、`/en/`、`/ja/`），不能重复、嵌套或占用保留路由（`archive`、`categories`、`tags`、`series`、`about`、`posts`、`rss`、`atom`、`robots.txt`、`sitemap-index.xml`、`sitemap-0.xml`、`llms.txt`、`llms-full.txt`、`_astro`、`pagefind`、`404`）；
- **`<html lang>` / `hreflang`**：由代码自动派生（如 `zh_CN` → `zh-CN`）；
- **内容目录名**：支持代码、前缀段或别名（如 `zh_CN` 接受 `zh`、`zh_CN`、`zh-cn`）；
- 默认语言必须位于 `locales` 中，且 `prefixDefaultLocale` 必须与默认语言是否使用 `/` 一致，冲突会在构建时直接报错并列出双方。

### 默认中文站点

- **单语中文站（保留历史译文目录时）**：设 `lang: "zh_CN"`、`enable: false` 并保留 `locales`。默认语言目录（如 `posts/zh/`）会归一化到根路径保留，`en/`、`ja/` 等非默认目录继续排除。只有确认已删除译文目录后，才可移除整个 `localization` 块。
- **中文默认 + 多语言**：设 `lang: "zh_CN"`、`enable: true`、`locales: { zh_CN: "/", en: "/en/", ja: "/ja/" }`。中文在 `/`、英文在 `/en/`、日文在 `/ja/`。若默认中文也需要 `/zh/` 前缀，将 `prefixDefaultLocale` 设为 `true`（根路径会静态跳转到 `/zh/`，旧链接需在托管侧配置重定向）。

## 翻译内容与译文关联

- **文章（`posts/`）**：目录优先于 frontmatter `lang`，都没有则归默认语言；冲突或未知代码会报错。不同语言可用不同 slug、`alias` 或 `permalink`，推荐填写相同的 `translationKey` 显式关联译文；未填写时仅语言目录内相对源路径相同的文章自动关联。草稿排除；`hidden: true` 不进入公开列表、订阅、搜索与译文等价组。
- **关于页（`spec/`）**：默认语言为 `spec/about.md`，译文为 `spec/<locale>/about.md`。仅在对应语言存在真实文件时生成页面与 `hreflang`，缺译时切换器回退目标语言首页。
- **瞬间（`moments/`）**：译文放在 `moments/<locale>/<同名文件>.md`。每个语言列表只收录该语言条目，缺译不会回退默认语言正文。
- **系列（`series/`）**：译文放在 `series/<locale>/<slug>.md` 覆盖标题、状态与总览（缺译回退默认语言元数据）；仅在该语言存在已列出成员文章时生成系列页。
- **相册（`public/images/albums/<id>/info.json`）**：相册支持可选 `i18n` 覆盖 `title`、`description`、`location`、`tags`、`passwordHint`，外部照片条目支持 `alt`、`title`。隐藏相册不输出 `hreflang`。

## 配置与数据 `i18n` 覆盖

仅在 `localization.enable: true` 时生效（按字段浅合并，数组整体替换）：

- `siteConfig`：`title`、`subtitle`、`homeTextTitle`、`homeTextSubtitle`
- `profileConfig`：`name`、`bio`、`links`
- `announcementConfig`：`title`、`content`、`text`、`link`
- `llmsConfig`：`corePages[]`、`customSections[]` 及其子项
- `devicesConfig` / `gamesConfig` / `projectsConfig` / `skillsConfig` / `timelineConfig`：`categories[]`
- `src/data/*.ts`：各数据条目的展示字段
- `navBarConfig` / `config/nav-bar.yaml`：内置 `preset` 与 `"$t:<I18nKey>"` 均随当前页面语言动态解析；普通字面量保持原样。

## 切换、SEO、搜索与 404

- **无刷新切换**：语言切换器位于顶栏搜索按钮右侧，无 JS 时为原生 `<details>` 链接列表；开启 JS 时经 Swup 软切换保持滚动位置、顶栏与侧栏状态不闪白，同步抽屉、右键菜单、横幅、公告、页脚、悬浮按钮与元数据，归档页保留 `category`、`tag`、`uncategorized` 查询与 hash。文字动画尊重 `prefers-reduced-motion` 与站点“减少动效”设置。
- **零额外负担（关闭时）**：不生成 `[locale]` 路由、切换器 DOM/CSS/JS、404 跳转脚本与 `LocalizationRuntime`，客户端词典仅含 `siteConfig.lang`，并忽略所有 `i18n` 覆盖。
- **SEO 与端点**：自指 canonical，真实译文互指 `hreflang`，仅在存在默认语言版本时输出 `x-default`；各语言独立生成 `rss.xml`、`atom.xml`、`llms.txt`、`llms-full.txt` 与 `widget-data/calendar.json`。
- **Pagefind 搜索**：索引按 `<html lang>` 隔离，目标语言无索引时返回空结果，不会回退到其他语言。
- **404**：根 `404.html` 的内联脚本按 `base` 与路径首段识别语言并跳转到 `/<prefix>/404/`；所有 404 页面均 `noindex` 并从 sitemap 剔除。
- **范围外**：远端 Memos 动态、Anime 快照条目文本、音频内嵌元数据与评论区内容保持来源语言。

## 验证命令

```bash
pnpm content:validate          # 双仓 YAML 校验
pnpm check:localization-disabled # 关闭多语言产物审计
npx astro check
pnpm build                     # 生产构建并按语言生成 Pagefind 索引
```

## 新增内置界面语言（开发）

如需在 10 种内置语言之外新增语言词典：

1. 在 `src/i18n/languages/` 复制最接近的词典，保持 key 名不变并翻译 value；
2. 在 `src/i18n/locale-aliases.ts` 与 `src/i18n/translation.ts` 登记新语言；
3. 为全部语言同步补齐新增的 `I18nKey`；
4. 运行 `npx astro check` 与 `pnpm build` 验证。
