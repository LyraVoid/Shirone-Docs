---
title: Internationalization & Multilingual
createTime: 2026/09/01 03:40:00
permalink: /en/guide/layout/i18n/
---

Shirone ships 10 UI language packs and also supports building a multilingual static site. Multilingual routing is off by default, so single-language blogs stay unchanged.

## Change the UI Language

Set `lang` in `config/site.yaml` (or `src/config/siteConfig.ts` in source mode):

```yaml
lang: "en"
```

Supported codes: `en`, `es`, `id`, `ja`, `ko`, `th`, `tr`, `vi`, `zh_CN`, `zh_TW`.

To change specific button or menu labels without editing the theme source, override keys from `src/i18n/i18nKey.ts` in `config/i18n.yaml` (or `src/config/i18nConfig.ts`):

```yaml title="config/i18n.yaml"
zh_CN:
  home: "首页"
  search: "搜索"
en:
  home: "Home"
  search: "Search"
```

Keep any `{placeholder}` names intact. This only changes fixed UI labels, not posts or data entries.

## Enable a Multilingual Site

Add `localization` to `config/site.yaml` (or `src/config/siteConfig.ts`):

```yaml title="config/site.yaml"
lang: "en"
localization:
  enable: true
  locales:
    en: "/"
    zh_CN: "/zh/"
    ja: "/ja/"
  prefixDefaultLocale: false
```

English stays at `/`, Chinese uses `/zh/`, and Japanese uses `/ja/`. To prefix the default locale too (for example `/en/`), change `en` to `"/en/"` and set `prefixDefaultLocale: true`. The root path redirects to `/en/`, and you should add redirects on your host for old links.

Keep each prefix to one URL segment, avoid duplicates, and don't reuse built-in routes such as `posts`, `archive`, or `404`. The default locale must be listed in `locales`.

### Turn it off again

If translated folders like `zh/` or `ja/` are still in your repo, set `enable: false` and keep `locales`. Default-locale folders (such as `posts/en/`) keep publishing at the root path, while other locale folders stay excluded. Remove the whole `localization` block only after deleting those translated folders.

## Add Translated Content

- **Posts (`posts/`)**: put each language in its own folder, such as `posts/en/`, `posts/zh/`, or `posts/ja/`. You can also set `lang` in frontmatter; the folder wins if both are set. Give translations the same `translationKey` so they can use different filenames and slugs. Without it, only files with the same relative path inside locale folders link together. Hidden posts (`hidden: true`) don't link to translations.
- **About (`spec/`)**: keep the default at `spec/about.md` and put translations at `spec/zh/about.md` or `spec/ja/about.md`. A page is created only when that file exists; otherwise the switcher points to that language's homepage.
- **Moments (`moments/`)**: put translations at `moments/<locale>/<same-filename>.md`. Each language shows only its own entries, with no fallback to default-language text.
- **Series (`series/`)**: put translations at `series/<locale>/<slug>.md` to override the title, status, and intro (falls back to default metadata when missing). A series page is emitted for a locale only when that locale has listed posts in it.
- **Albums (`public/images/albums/<id>/info.json`)**: add an `i18n` object for `title`, `description`, `location`, `tags`, and `passwordHint`, plus `alt` and `title` on external photos.

## Localize Config and Data Text

With `localization` enabled, these configs and data files accept an optional `i18n` object. Missing fields fall back to base values, and arrays replace as a whole:

- `site.yaml`: `title`, `subtitle`, `homeTextTitle`, `homeTextSubtitle`
- `profile.yaml`: `name`, `bio`, `links`
- `announcement.yaml`: `title`, `content`, `text`, `link`
- `llms.yaml`: `corePages`, `customSections`, and their items
- `devices.yaml`, `games.yaml`, `projects.yaml`, `skills.yaml`, `timeline.yaml`: `categories`
- `data/*.ts`: display fields on entries (titles, descriptions, tags, etc.)

In `config/nav-bar.yaml`, built-in `preset` items switch languages automatically. For custom items, set `name` to a built-in key like `"$t:more"`; plain strings stay as written.

## Switching, Search, and 404

When enabled, a language switcher appears to the right of the search button. Switching updates the top bar, menu, sidebar, banner, and footer without a full reload and keeps your scroll position. Without JS, it works as plain links.

Each language gets its own feeds, `llms.txt`, and search index. A language with no indexed posts returns empty search results rather than pulling from another language. Missing paths under `/zh/...` or `/ja/...` redirect via the root `404.html` to that language's `404/` page.

Remote Memos posts, anime snapshots, embedded audio tags, and comments stay in their original language.

## Add a Built-in UI Language

To add a language beyond the 10 built-in dictionaries, copy the closest file in `src/i18n/languages/`, keep the keys and translate the values, then register it in `src/i18n/locale-aliases.ts` and `src/i18n/translation.ts`.
