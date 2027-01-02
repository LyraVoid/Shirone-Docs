---
title: 多语言与国际化
createTime: 2026/09/01 03:40:00
permalink: /guide/layout/i18n/
---

Shirone 内置了 10 种界面语言，也支持把整个博客做成多语言站点。默认是关闭的，用单语言时不会多出任何东西。

## 只改界面语言

在 `config/site.yaml`（源码仓为 `src/config/siteConfig.ts`）里改 `lang` 就行：

```yaml
lang: "zh_CN"
```

支持的语言代码：`en`、`es`、`id`、`ja`、`ko`、`th`、`tr`、`vi`、`zh_CN`、`zh_TW`。

想改某几个按钮或菜单的默认文案，不用动主题源码，在 `config/i18n.yaml`（或 `src/config/i18nConfig.ts`）里覆盖对应的键即可，键名看 `src/i18n/i18nKey.ts`：

```yaml title="config/i18n.yaml"
zh_CN:
  home: "首页"
  search: "搜索"
en:
  home: "Home"
  search: "Search"
```

文案里如果有 `{page}` 这种占位符，改的时候留着别删。这里只管界面上的固定文字，不管文章和配置里的内容。

## 开启多语言站点

在 `config/site.yaml`（或 `src/config/siteConfig.ts`）里加上 `localization`：

```yaml title="config/site.yaml"
lang: "zh_CN"
localization:
  enable: true
  locales:
    zh_CN: "/"
    en: "/en/"
    ja: "/ja/"
  prefixDefaultLocale: false
```

这样中文还在 `/`，英文走 `/en/`，日文走 `/ja/`。想让默认语言也带前缀（比如 `/zh/`），把 `zh_CN` 改成 `"/zh/"`，再把 `prefixDefaultLocale` 设为 `true`。根路径会自动跳到 `/zh/`，已经公开过的旧链接记得在托管平台配一下跳转。

前缀只能写一层路径，别重复，也别和 `posts`、`archive`、`404` 这些已有页面重名。默认语言必须写进 `locales`。

### 暂时关掉多语言

仓库里还留着 `en/`、`ja/` 这些译文目录时，把 `enable` 改成 `false` 就行，别急着删 `locales`。这样默认语言的目录（比如 `posts/zh/`）照样会按根路径发布，其他语言目录不会编进去。等译文目录真删干净了，再把整个 `localization` 块去掉。

## 放译文文件

- **文章（`posts/`）**：按语言建目录就行，比如 `posts/zh/`、`posts/en/`、`posts/ja/`。不想放子目录也可以在 frontmatter 里写 `lang`，两者都写时以目录为准。同一篇文章的各语言版本建议填同一个 `translationKey`，文件名和 slug 可以各写各的；不填的话，只有放在语言目录里、相对路径完全一样的文件会自动配对。隐藏文章（`hidden: true`）不会和译文配对。
- **关于页（`spec/`）**：默认放 `spec/about.md`，译文放 `spec/en/about.md`、`spec/ja/about.md`。有哪个语言的文件就生成哪个语言的页面，没有的话切换过去会跳到那个语言的首页。
- **瞬间（`moments/`）**：译文放 `moments/<语言>/<同名文件>.md`。每个语言的动态页只显示这个语言写过的内容，缺哪条就不显示哪条，不会拿默认语言顶上。
- **系列（`series/`）**：译文放 `series/<语言>/<slug>.md`，用来换标题、状态和简介；没翻译就继续用默认语言的简介。只有这个语言里有文章用到该系列，才会生成系列页。
- **相册（`public/images/albums/<id>/info.json`）**：加一段 `i18n` 就能改 `title`、`description`、`location`、`tags` 和 `passwordHint`，外链照片条目也能改 `alt` 和 `title`。

## 改配置和数据里的文字

打开 `localization` 后，下面这些地方都可以加一段 `i18n`，没写的语言和字段会用回默认值（数组是整组替换，改的时候把列表写全）：

- `site.yaml`：`title`、`subtitle`、`homeTextTitle`、`homeTextSubtitle`
- `profile.yaml`：`name`、`bio`、`links`
- `announcement.yaml`：`title`、`content`、`text`、`link`
- `llms.yaml`：`corePages`、`customSections` 和里面的条目
- `devices.yaml`、`games.yaml`、`projects.yaml`、`skills.yaml`、`timeline.yaml`：`categories`
- `data/*.ts`：各个数据页条目里的标题、简介、标签等文字

导航栏 `config/nav-bar.yaml` 用 `preset` 的项会自动跟着换语言；自定义项想跟着换，把 `name` 写成 `"$t:more"` 这种内置词条引用就行，直接写中文或英文会原样保留。

## 切换语言、搜索和 404

打开多语言后，顶栏搜索按钮右边会出现语言切换器。切语言不用整页刷新，滚动位置会留着，顶栏、菜单、侧栏、横幅和页脚文字会一起换过去；没有 JS 时也能当普通链接点。

每种语言有自己的订阅源、`llms.txt` 和站内搜索索引，某个语言还没文章时搜索结果就是空的，不会串到别的语言。访问不存在的 `/en/...` 或 `/ja/...` 路径时，根 `404.html` 会跳到对应语言的 `404/` 页面。

远端拉来的 Memos 动态、番剧快照、音频文件里的信息和评论区内容不会翻译，原本是什么语言就显示什么语言。

## 想加新语言词典

内置 10 种之外的语言需要改源码：复制 `src/i18n/languages/` 里最接近的一份，保留键名只翻值，然后补齐到 `src/i18n/locale-aliases.ts` 和 `src/i18n/translation.ts`。
