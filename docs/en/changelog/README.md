---
title: Changelog
permalink: /en/changelog/
---

## 2.3.0 — 2027-01-02

- Added: optional site-wide static localization (`siteConfig.localization`, disabled by default with zero extra burden), supporting per-language URL prefixes, post `translationKey` and locale directories, `i18n` overrides for `spec/`, `moments/`, `series/`, albums, configs, and data entries, plus isolated Pagefind search indexes, RSS/Atom feeds, `llms.txt`, and localized 404 redirection.
- Added: Simplified Chinese and Japanese translations of the sample posts.
- Improved: switching languages without a full reload preserves scroll position and updates the top bar, mobile drawer, sidebar, banner copy, and footer/navigation localization (added `allRightsReserved` and `sitemap` keys and completed Japanese translations).
- Improved: disabling localization still reads content from default-language directories, and build checks verify that the language-switching runtime is excluded.
- Fixed: entry animations play once per reload, and new content remains visible after Swup navigation.
- Fixed: integrated `remark-cjk-friendly` and `remark-cjk-friendly-gfm-strikethrough` (`parseOnly`) so Markdown emphasis and strikethrough parse cleanly next to CJK punctuation (#246).
- Fixed: updated `robots.txt` to `Allow: /` (stop blocking `/_astro/`), and trimmed pagination plus `/rss/` and `/atom/` guide pages from the sitemap.

[Internationalization & Multilingual](/en/guide/layout/i18n/)

## 2.2.2 — 2026-12-28

- Added: optional Memos public source for the Moments page with `provider` modes `local` (default, zero extra cost), `memos`, and `mixed`, automatic support for Memos 26.x and 0.30/0.31 API and attachment routes, local fallback and retry handling, and `config/moments.yaml` overlay support (#240)
- Added: confirmation dialog before resetting display settings to defaults, with updated localized copy
- Improved: unified `Menu` keyboard navigation and Escape focus restoration, aligning top-bar navigation groups and the theme switch menu with menu/disclosure semantics
- Improved: shared modal focus trapping with reference-counted scroll locking so stacked overlays no longer release each other's locks; switched page scrolling to overlay scrollbars to reduce layout offset
- Improved: unified empty and no-results states across collection organisms and static index pages on the shared `EmptyState` component for consistent spacing, typography, and icon sizing
- Fixed: visibility filtering and in-series neighbor calculation in adjacent post navigation
- Fixed: Meting lyric parsing to handle common platform lyric formats, with new lyric parser tests
- Fixed: reveal action parameters on remaining collection cards, and first-frame input focus in the mobile search dialog under reduced motion
- Tests and docs: added Memos unit tests and fixture-mocked enabled-mode Playwright specs wired into CI, updated the pipeline pin assertion and texture reset test, and refreshed remote-data, config-overlay, and Node-test docs plus related AI skills

[Memos setup](/en/guide/pages/moments/)

## 2.2.1 — 2026-12-27

- Improved: renamed the npm package to `@matsuzakayuki/shirone`, updating docs, import examples, footer links, and the release validation pipeline
- Improved: aligned content page details, shared content atoms, and list toolbars with M3E conventions, expanding coarse-pointer touch targets to 48px
- Fixed: archive SSR state and pagination semantics, full music player dialog style loading, and desktop search panel right alignment
- Added: pointer-following glow feedback on article covers
- Performance: switched the site icon to a 192px WebP and subset fonts to only the active locale dictionary
- Tests and docs: verified disabled-feature build artifacts and pruned provider chunks, documented and tested local lyrics for remote audio, and corrected atom manifest landed flags

[npm package guide](/en/guide/npm-package/)

## 2.2.0 — 2026-12-27

- Added: rebuilt display settings with Colors, Background, and Layout tabs, connected segmented controls, keyboard-stepped sliders with double-click reset, texture intensity and 0.5×–8× pattern size controls, as a desktop popover and mobile bottom sheet
- Added: solid flat top app bar with tonal pill navigation and standard M3E menu geometry, hover-expanding desktop search, and a mobile drawer with collapsible groups and profile artwork
- Added: shared loading, empty, retryable error, and result states for desktop and mobile search, with Escape focus return, outside-click dismissal, and Swup cleanup
- Added: optional full music player with synchronized lyrics, queue controls, on-demand high-resolution artwork, local audio metadata and embedded cover extraction, six cover effects, and sidebar lyric synchronization
- Added: immersive reading with continuous article navigation, refined article TOC and reading controls, direct link copying, and native article sharing
- Improved: album, moment, compass, anime, archive, timeline, friend, skill, project, device, and game layouts; yearly post heatmap in the calendar; responsive cover blending; connected pagination segments; image loading with retryable fallbacks
- Fixed: list markers inside Markdown containers, and removed deprecated DOM event and editing command usage
- Tests: expanded browser, accessibility, offline-fallback, and unit test coverage

[Full player and lyrics](/en/guide/widgets/music/) · [Mobile navigation and search](/en/guide/layout/navbar/) · [Immersive reading](/en/guide/article/fab/)

## 2.0.6 — 2026-12-22

- Fixed: long Markdown tab titles show their full text on hover via a native `title` tooltip, without leaking sync values (#237, #238)
- Fixed: restored blockquote typography and removed automatic quotes
- Fixed: Mermaid browser modules are emitted with a `.js` extension
- Fixed: spoiler text stays visible on dark cards
- Fixed: centered top app bar labels stay on one line
- Fixed: Bilibili player starts with sound when the reader presses play
- Fixed: the Moments row is hidden in site stats when Moments is disabled
- Fixed: adjacent linked sized images no longer produce stray blank lines
- Fixed: project and device cards lay out before hydration
- Fixed: search result titles drop the trailing period

## 2.0.5 — 2026-11-29

- Added: pinned posts, series post cards, and unlisted posts
- Added: pagination for Friends and Anime pages
- Added: Bangumi cover mode for Anime
- Added: encrypted Moments
- Added: expanded Markdown table previews
- Added: plugin scripts and package-mode icon fixes
- Fixed and hardened: CLI scaffolding validation, content mount-root file protection, YAML schema merging, font subsetting and byte budgets, tag normalization, permalink normalization and conflict detection, SEO/Sitemap/llms.txt filtering, i18n fallback, Umami statistics retries, runtime listener cleanup, and dialog lifecycles
- Fixed and hardened: Markdown directive parsing, code trees, image grids, option-group labels, and include resumption
- Improved accessibility (mobile drawer focus management, localized code-tree controls), style details, and dependency safety
- Split CI validation entry points while keeping the `astro check` and `svelte-check` gates

## 2.0.0 — 2026-11-02

- Changed: requires Node.js 26.13.0
- Changed: the default color scheme ships as static CSS
- Changed: build and browser-regression CI run in parallel with path filtering
- Added: captions for images that sit on their own line
- Added: frontmatter overrides for the license card
- Fixed: icon hot-update path and the Swup TOC container

## 1.0.6 — 2026-10-21

- Added: Waline comment provider
- Added: optional monospace CJK font role
- Fixed: code-block collapse arrow points at the action it performs
- Fixed: the date picker reads the locale week start from `getWeekInfo()`
- Fixed: inline code preserves author emphasis
- Fixed: font roles use a single source and code typography was tightened
- Fixed: icon migration, peer range checks, and cleared the svelte-check baseline
- Fixed: banner `<picture>` sources detach on theme switch
- Fixed: Twikoo's browser and system row no longer collides with reply forms

## 1.0.3 — 2026-09-18

- Added: content and configuration separation (separate content directory, remote content repository, external YAML config overlays, and content sync/export/clean CLIs)
- Added: video embeds (Bilibili, YouTube, AcFun, ArtPlayer) and an audio reader
- Added: article permalinks (dual routing and configurable formats)
- Added: localized 404 page and Giscus comment provider
- Added: unified pagination, custom page titles, and site-wide page switches
- Added: custom i18n text overrides grouped by language
- Added: theme-aware banner images and JSON Schema generation for config domains
- Added: games showcase page, full M3 standard alignment, and accessibility regression tests
- Fixed: subpath deployments and non-root base URLs, plus Swup history state
- Fixed: Anime snapshots keep valid data, caching, and WebP compression
- Fixed: music player loading state and shuffle mode
- Fixed: timeline ordering, display-settings panel height, and mobile password-gate overflow
- Fixed: code-tree fullscreen, field parameter cards, Mermaid contrast and syntax, and the context menu

## 1.0.0 — 2026-09-01

- Added: video embeds and an audio reader
- Added: content separation with remote content repositories, YAML config overlays, content CLIs, and dual-repository CI
- Added: article permalinks
- Added: IDE-style fullscreen expansion for code trees
- Added: field parameter card Markdown syntax
- Added: unified link actions in the context menu
- Added: theme version display in the footer
- Fixed: publication ordering is timezone aware
- Fixed: Umami loads on demand and statistics stay aligned
- Fixed: post link copy works after Swup navigation
- Fixed: image dimension reservations, album masonry, and Moments viewer layout
- Fixed: package-mode canonical URLs, `astro:server` override registration, and Mermaid diagram contrast

## 0.0.10 — 2026-08-29

- Merged npm package mode (`shirones`) support: `init` CLI, package-mode config integration, and the packaging contract
- Fixed package-mode starter config replacement, shadowing files, Tailwind scanning `node_modules` source, inlined article styles, and content-root resolution
- Documented package mode and the release workflow

## 0.0.2 – 0.0.9 — 2026-08-28

- npm package-mode iterations: approve pnpm build scripts reliably, drop unreachable prebundle hints, and fix CLI/style/package-mode issues

## 0.0.1 — 2023-09-26 (through 2026-08-28)

Project creation and long-term evolution into a complete M3E blog theme:

- Core layout, responsive design, light/dark themes, i18n, TS configuration, KaTeX math, categories and tags, table of contents, reading time, RSS/Sitemap/SEO, and Pagefind search
- Svelte 5 and Swup page transitions, Expressive Code blocks, PhotoSwipe/Fancybox image viewing, code copy and collapse, spoilered text, admonitions, and GitHub repository cards
- M3E component system and design tokens, atomic design layering, Tailwind 4, and Stylus
- Data-driven sidebar with a widget registry, FAB, Banner (wallpaper/carousel/typewriter/motion), dynamic archive, and category/tag index pages
- Pages: Friends, Moments, Anime, Compass, Albums (including protected albums), Skills, Projects, Devices, Timeline, and About
- Markdown extensions: MDX, Mermaid, image grids and sized images, admonitions, tabs, steps, code trees, field cards, and more
- On-demand optional features: Twikoo comments, music player (4 providers), Umami analytics, custom font subsetting, ambient textures, Atom feed, and custom footer
- Performance work: SSR-first rendering, local icons, responsive images, and font/first-paint optimizations
