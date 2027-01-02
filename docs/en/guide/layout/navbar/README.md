---
title: Navbar Configuration
createTime: 2026/08/31 22:38:00
permalink: /en/guide/layout/navbar/
---

`navbarConfig.ts` configures the top application bar, preset navigation entries, and custom navigation menus.

## Presets Table (LinkPresets)

Shirone provides 17 type-safe presets for standard pages:

| Preset Identifier | Target Route | Description |
| --- | --- | --- |
| `LinkPresets.Home` | `/` | Blog homepage |
| `LinkPresets.Archive` | `/archive/` | Chronological archive |
| `LinkPresets.Friends` | `/friends/` | Friend links page |
| `LinkPresets.Moments` | `/moments/` | Microblogging / status stream |
| `LinkPresets.Anime` | `/anime/` | Bangumi / anime watchlist |
| `LinkPresets.Compass` | `/compass/` | Site navigation bookmarks |
| `LinkPresets.Skills` | `/skills/` | Skills matrix |
| `LinkPresets.Projects` | `/projects/` | Project showcase |
| `LinkPresets.Devices` | `/devices/` | Hardware devices list |
| `LinkPresets.Games` | `/games/` | Games showcase |
| `LinkPresets.Timeline` | `/timeline/` | Milestones timeline |
| `LinkPresets.Albums` | `/albums/` | Photography albums |
| `LinkPresets.Categories` | `/categories/` | Categories index |
| `LinkPresets.Tags` | `/tags/` | Tags index |
| `LinkPresets.Series` | `/series/` | Serial post series index |
| `LinkPresets.About` | `/about/` | About page |
| `LinkPresets.GitHub` | External URL | Theme GitHub repository |

## Navigation Structure (links)

```ts title="src/config/navbarConfig.ts"
export const navbarConfig = withUserConfig("navbar", {
  links: [
    LinkPresets.Home,
    LinkPresets.Archive,
    {
      name: "Pages",
      icon: "material-symbols:widgets-outline",
      children: [
        LinkPresets.Friends,
        LinkPresets.Moments,
        LinkPresets.Anime,
        LinkPresets.About,
      ],
    },
  ],
})
```

## Custom Links

You can insert custom external or internal navigation items:

```ts
{
  name: "Documentation",
  url: "https://docs.example.com/",
  icon: "material-symbols:menu-book-outline",
  external: true,
}
```

## Content Repo Overlay (Dual-Repo Mode)

In dual-repo setups, create `config/nav-bar.yaml` in the content repo (use `preset` or `"$t:<I18nKey>"` so labels follow the active locale when localization is enabled):

```yaml title="config/nav-bar.yaml"
links:
  - Home
  - Archive
  - name: Docs
    url: https://docs.example.com/
```

## Practical Examples

**Compact Navigation**

```ts title="src/config/navbarConfig.ts"
export const navbarConfig = withUserConfig("navbar", {
  links: [
    LinkPresets.Home,
    LinkPresets.Archive,
    LinkPresets.About,
  ],
})
```

## Mobile drawer, search, and language switcher

The menu button opens the mobile navigation drawer. It uses the same `links` as the top bar and expands the group containing the current page. The avatar and artwork come from the [profile settings](/en/guide/layout/footer-profile/).

On a phone, the search button opens a full-screen view. On desktop, search expands on hover and shows results below the top bar. Both views offer a retry button when search fails. Press Esc to close search.

When [multilingual static sites](/en/guide/layout/i18n/) are enabled, a language switcher appears to the right of the search button (a no-JS `<details>` link list that uses Swup soft switching when JS is available, preserving scroll position and archive filter queries). Nothing is rendered when localization is disabled.

## Category bar

Select a category chip above the post list to open the archive filtered to that category. When the chips overflow, scroll over the bar with a mouse wheel or swipe horizontally to reveal more. The bar scrolls the current category into view.

## FAQ

::: collapse
- Dropdown menu does not open

  Verify that the `children` array contains valid navigation items or LinkPresets.

- External link icon doesn't show

  Add `external: true` to indicate external navigation targets.

- Preset text does not change with language

  Preset names are automatically translated via i18n dictionary files in `src/i18n/`.
:::
