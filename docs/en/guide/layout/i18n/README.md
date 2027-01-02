---
title: Internationalization & Multilingual
createTime: 2026/09/01 03:40:00
permalink: /en/guide/layout/i18n/
---

Shirone provides two layers of internationalization: **10 built-in UI language packs** (driven by `siteConfig.lang` or the active page locale, with custom overrides via `i18nConfig` / `config/i18n.yaml`) and **optional static multilingual sites** (`siteConfig.localization`, disabled by default with zero extra burden).

## Single-Language UI Setup

Set the default interface language in `src/config/siteConfig.ts` (or `config/site.yaml` in a content repository):

```ts
export const siteConfig = withUserConfig("site", {
  lang: "en",
});
```

Built-in locale codes: `en`, `es`, `id`, `ja`, `ko`, `th`, `tr`, `vi`, `zh_CN`, `zh_TW`.

## Override Built-in UI Copy

Avoid editing source dictionaries directly. Override `I18nKey` entries (defined in `src/i18n/i18nKey.ts`) per locale in `src/config/i18nConfig.ts` (or `shirone/config/i18nConfig.ts` in package mode, or `config/i18n.yaml` in a content repository):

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

Preserve matching `{placeholder}` tokens in parameterized strings. This config overrides static UI labels only, not post bodies or data entries.

## Enable Static Multilingual Sites (Optional)

Configure `localization` in `src/config/siteConfig.ts` or `config/site.yaml`:

```yaml title="config/site.yaml"
lang: "en"
localization:
  enable: true
  # Locale code -> single-segment URL prefix; default locale must be listed
  locales:
    en: "/"
    zh_CN: "/zh/"
    ja: "/ja/"
  # Whether the default locale also uses a prefix; true forbids "/"
  prefixDefaultLocale: false
```

### Identifiers and Validation Rules

- **Dictionary code**: one of `en`, `es`, `id`, `ja`, `ko`, `th`, `tr`, `vi`, `zh_CN`, `zh_TW`;
- **URL prefix**: a single-segment, URL-safe path (e.g. `/zh/`, `/en/`, `/ja/`). Prefixes cannot duplicate, nest, or collide with reserved routes (`archive`, `categories`, `tags`, `series`, `about`, `posts`, `rss`, `atom`, `robots.txt`, `sitemap-index.xml`, `sitemap-0.xml`, `llms.txt`, `llms-full.txt`, `_astro`, `pagefind`, `404`);
- **`<html lang>` / `hreflang`**: derived automatically from the code (e.g. `zh_CN` → `zh-CN`);
- **Content directory names**: match the code, URL prefix segment, or alias (e.g. `zh_CN` accepts `zh`, `zh_CN`, `zh-cn`);
- The default locale must appear in `locales`, and `prefixDefaultLocale` must match whether the default locale uses `/`. Conflicts fail the build and list both sides.

### Chinese-Default Sites

- **Single-language Chinese (keeping historical translation dirs)**: set `lang: "zh_CN"`, `enable: false`, and keep `locales`. Default-locale directories (such as `posts/zh/`) normalize to root paths while `en/` and `ja/` remain excluded. Remove the entire `localization` block only after deleting translated directories.
- **Chinese default + multilingual**: set `lang: "zh_CN"`, `enable: true`, and `locales: { zh_CN: "/", en: "/en/", ja: "/ja/" }`. Chinese serves `/`, English `/en/`, and Japanese `/ja/`. Set `prefixDefaultLocale: true` if Chinese should also carry `/zh/` (root redirects statically to `/zh/`; add hosting redirects for previously published links).

## Translating Content and Linking Translations

- **Posts (`posts/`)**: locale directory overrides frontmatter `lang`, falling back to the default locale; conflicts or unsupported codes fail the build. Each locale can use localized slugs, `alias`, or `permalink`. Link translations explicitly via a shared `translationKey`; otherwise only posts sharing the same relative path inside locale directories link automatically. Drafts are excluded; `hidden: true` stays out of lists, feeds, search, and translation groups.
- **About (`spec/`)**: default About lives at `spec/about.md`; translations live at `spec/<locale>/about.md`. Localized pages and `hreflang` entries are emitted only when real files exist; otherwise the switcher falls back to the target locale home.
- **Moments (`moments/`)**: place translations at `moments/<locale>/<same-filename>.md`. Each locale timeline includes only matching entries without falling back to default-locale body text.
- **Series (`series/`)**: place translations at `series/<locale>/<slug>.md` to override title, status, and overview (falling back to default metadata when absent). Series pages are emitted only when that locale has listed member posts.
- **Albums (`public/images/albums/<id>/info.json`)**: optional `i18n` covers `title`, `description`, `location`, `tags`, and `passwordHint` on albums, plus `alt` and `title` on external photos. Hidden albums omit `hreflang`.

## Config and Data `i18n` Overrides

Active only when `localization.enable: true` (shallow-merged per locale; arrays replace entirely):

- `siteConfig`: `title`, `subtitle`, `homeTextTitle`, `homeTextSubtitle`
- `profileConfig`: `name`, `bio`, `links`
- `announcementConfig`: `title`, `content`, `text`, `link`
- `llmsConfig`: `corePages[]`, `customSections[]`, and their items
- `devicesConfig` / `gamesConfig` / `projectsConfig` / `skillsConfig` / `timelineConfig`: `categories[]`
- `src/data/*.ts`: display fields on data entries
- `navBarConfig` / `config/nav-bar.yaml`: built-in `preset` items and `"$t:<I18nKey>"` labels resolve dynamically per page locale; plain literals stay static.

## Switching, SEO, Search, and 404

- **Soft switching**: the language switcher sits to the right of the search button in the top app bar as a no-JS-friendly `<details>` link list. With JS enabled, Swup transitions cross-locale pages while preserving scroll position and hydrated header/sidebar islands, refreshing the drawer, context menu, banner, announcement, footer, FAB, and metadata, and preserving `category`, `tag`, and `uncategorized` archive queries plus hashes. Text transitions honor `prefers-reduced-motion` and the site reduce-motion setting.
- **Zero extra burden (when disabled)**: omits `[locale]` routes, switcher DOM/CSS/JS, 404 redirect script, and `LocalizationRuntime`, embeds only `siteConfig.lang`, and ignores all `i18n` overrides.
- **SEO and endpoints**: self-canonicals, mutual `hreflang` for real equivalents, and `x-default` only when a default-locale version exists. Per-locale `rss.xml`, `atom.xml`, `llms.txt`, `llms-full.txt`, and `widget-data/calendar.json` are generated separately.
- **Pagefind search**: indexes are isolated per `<html lang>`. Locales without indexed posts return empty results rather than falling back to another language.
- **404**: root `404.html` embeds an inline script that strips `base`, matches the first path segment, and redirects to `/<prefix>/404/`. All 404 pages are `noindex` and excluded from sitemaps.
- **Out of scope**: remote Memos entries, Anime snapshot text, embedded audio metadata, and user comments remain in their source language.

## Verification Commands

```bash
pnpm content:validate          # Validate dual-repo YAML configs
pnpm check:localization-disabled # Audit disabled-mode zero-burden output
npx astro check
pnpm build                     # Production build with per-locale Pagefind indexes
```

## Adding a Built-in UI Language (Development)

To add a dictionary beyond the 10 built-in locales:

1. Copy the closest file under `src/i18n/languages/`, keeping keys unchanged and translating values;
2. Register the locale in `src/i18n/locale-aliases.ts` and `src/i18n/translation.ts`;
3. Add every new `I18nKey` across all supported locales;
4. Run `npx astro check` and `pnpm build`.
