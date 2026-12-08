---
name: work-with-styles
description: >-
  Use when adding, changing, reviewing, or debugging Vue 3 / Quasar 2 styles in
  the happy-tourist client: Quasar Dark, quasar.variables.scss, app.scss, scoped
  page CSS, Quasar utilities, Material Icons / Roboto. Core in SKILL.md; topic
  details in theme.md (Dark + /api/theme + app-page-bg SC-BRAND-21), board.md
  (GamePage tourist CSS), pack-cards.md (`.pack-card-grid` underlay SC-PACK-285;
  cascade yellow + portrait PackAnswerCardTile SC-PACK-222/225/282/283
  + portrait PackTaskTile SC-PACK-278/283 + compose width/dots/Save SC-PACK-279…281
  + catalog PackListCardTile ~180×260 + PackTaskSetCardTile + MapListCardTile
  + lobby LobbyRoomCardTile shared `--pack-card-*` SC-LOBBY-33; peek/compose
  mini-card pool SC-PACK-260/277 + SC-BOARD-50…54; quoted Vite mask `url("${…}")`).
---

# Work With Styles

Use this skill when working with styles in the **happy-tourist client**
(`happy-tourist.github.io`).

Stack: Vue 3 Composition API (`<script setup>`) + Quasar 2 + `@quasar/app-vite`
+ Sass/SCSS. Theming is Quasar Sass variables, Quasar utility classes, and the
built-in **Quasar `Dark` plugin** — no Vuetify, no brand-profile color system,
no co-located `styles.scss` next to components.

`quasar.config.ts` registers `css: ['app.scss']`, extras `roboto-font` +
`material-icons`, `framework.plugins: ['Dark', 'Notify']` (Notify = peek
outcome toasts SC-BOARD-88), boots `theme` before `i18n` / `colyseus`. Tokens:
`src/css/quasar.variables.scss`.

## Specialized Topics

Read the matching file in this folder when the change involves that area
(do not load every file at once):

| Topic | File |
|-------|------|
| Quasar Dark + GET/POST `/api/theme` + header toggle + shell `.app-page-bg` (SC-BRAND-21) + catalog chrome tokens / theme wordmarks 28px + toolbar 40 (SC-BRAND-25/26/29/30) + dark Driver `.driver-popover` (SC-ONBOARD-12) | [theme.md](theme.md) |
| Tourist board / presence / HUD / say CSS on GamePage | [board.md](board.md) |
| Cascade yellow + `.pack-card-grid` underlay (SC-PACK-285) / `.peek-chrome` + portrait `PackAnswerCardTile` SC-PACK-282/283 + portrait `PackTaskTile` + catalog/list + `PackTaskSetCardTile` + map tiles + lobby `LobbyRoomCardTile` + peek/compose mini-card pool SC-PACK-260/277…281 (SC-MAP-68 mask `url`) | [pack-cards.md](pack-cards.md) |

## Project Style Model

| Layer | Role | Location |
|-------|------|----------|
| Quasar Dark (runtime) | Chrome light / dark / device `auto` | See [theme.md](theme.md) |
| Brand logo / breadcrumbs CSS | Theme wordmarks `logo-light`/`logo-dark` height 28px, toolbar min-height 40 (SC-BRAND-29/30); `.app-breadcrumbs` inside `q-page-container`; header/crumb/catalog-list tokens in `app.scss` | `App.vue` scoped + [theme.md](theme.md) / [shell.md](../work-with-pages/shell.md) |
| Quasar theme Sass variables | `$primary`, `$negative`, … | `src/css/quasar.variables.scss` |
| Global app CSS | `.text-muted`, `.app-page-bg`, catalog chrome `.catalog-list-*`, `.pack-card-grid` (+ underlay / catalog cream) | `src/css/app.scss` |
| Page / component CSS | Board, login card, tiles | `<style scoped>` / topic files |
| Template layout | Quasar utility / color props | Template `class` / `color` / `icon` |

Do **not** add a second theme engine — use Quasar `Dark` only.

## Default Choices

- Prefer Quasar props (`color="primary"`, `flat`, `dense`) and utility classes.
- Prefer Material Icons via `icon` / `q-icon` (already in extras). Game leave is
  the brand logo in `App.vue`, not a Material `logout` icon. Pack task-set
  total/badge icons are custom SVG + CSS mask under `src/assets/content/`
  (see [pack-cards.md](pack-cards.md) SC-PACK-248) — do not keep Material
  placeholders once those assets exist.
- Custom board / tile visuals → scoped SFC CSS (see topics). Do not invent
  co-located `styles.scss` folders.
- Keep `app.scss` for true globals only; do not dump board CSS there.
- Theme toggle lives in `App.vue` — do not duplicate per-page.

## Quasar Theme Variables

```scss
// src/css/quasar.variables.scss
$primary: #1976d2;
$secondary: #26a69a;
$accent: #9c27b0;
$dark: #1d1d1d;
$dark-page: #121212;
$positive: #21ba45;
$negative: #c10015;
$info: #31ccec;
$warning: #f2c037;
```

Change branding here first; board wood tones / piece gradients may stay outside
the Quasar palette on purpose.

## Global CSS

```scss
// src/css/app.scss
.text-muted { color: rgba(0, 0, 0, 0.54); }
.body--dark .text-muted { color: rgba(255, 255, 255, 0.7); }
```

Also hosts:

- `.app-page-bg` — shell fixed theme×viewport page backgrounds (SC-BRAND-21; see [theme.md](theme.md) / [shell.md](../work-with-pages/shell.md))
- `.pack-card-grid` + shared `--pack-card-*` resting tokens (SC-PACK-255) and layout-only translucent underlay (SC-PACK-285; **not** on `.peek-chrome` — see [pack-cards.md](pack-cards.md))
- Lobby Driver tour: `body.body--dark .driver-popover` (+ title/description/footer-btn/close/arrow) dark overrides in `app.scss` (SC-ONBOARD-12); light stays stock `driver.css`

## Fonts And Icons

`extras: ['roboto-font', 'material-icons']`. Do not add MDI / Font Awesome unless
`extras` is updated on purpose. Themed one-off pack chrome (task-set total /
status badges) uses Vite-imported SVG + CSS `mask` + `currentColor` from
`src/assets/content/` — see [pack-cards.md](pack-cards.md).

## Scoped Page Styles

Custom CSS lives **inline in the SFC** with `scoped`.

### Login card

```vue
<style scoped>
.login-card { width: 100%; max-width: 400px; }
</style>
```

### Content cascade / pack tiles / board

See [pack-cards.md](pack-cards.md) and [board.md](board.md).

## Template Utilities And Color Props

Prefer Quasar helpers already in login / lobby / game:

- Layout: `flex`, `flex-center`, `column`, `row`, `items-center`, `justify-between`
- Spacing: `q-pa-md`, `q-mb-md`, `q-gutter-md`, …
- Typography: `text-h5`, `text-subtitle2`, `text-muted` (prefer over `text-grey-7`)
- Color: `color="primary"`, `bg-negative`, `text-white`

## Where Style Files Live

| Area | Path |
|------|------|
| Dark plugin + boot | `quasar.config.ts`, `boot/theme.ts`, `stores/theme.ts` |
| Header toggle / logo / crumbs | `App.vue` |
| Variables / globals | `src/css/quasar.variables.scss`, `app.scss` |
| Board / pieces | `GamePage.vue` scoped → [board.md](board.md) |
| Pack/map tiles | tile components + [pack-cards.md](pack-cards.md) |

## How To Add Or Change Styles

1. Surface: Quasar chrome vs custom board vs pack tiles → pick topic.
2. Ordinary spacing/flex/type → Quasar classes; secondary labels → `text-muted`.
3. Light/dark chrome → [theme.md](theme.md).
4. Palette → `quasar.variables.scss`; globals → `app.scss` sparingly.
5. Board / tiles → scoped CSS; do not theme tourist tile fills for Dark.
6. Do not add Vuetify, brand profiles, or a design-token package for one-offs.

## Common Mistakes

- Vuetify utilities (`pa-8`, `d-flex`) — this client is Quasar.
- Second CSS theme system instead of Quasar `Dark`.
- Theme GET/POST from page templates; guest theme saved to server.
- JWT-only theme restore; `watch(() => […])` + replace `auth.user` after GET
  (SC-THEME-10) — see [theme.md](theme.md).
- `text-grey-7` for secondary chrome; retuning tile fills for Dark.
- Board CSS moved into `app.scss`; co-located `styles.scss` folders.
- `cascade-gap-outline` without warning outline; pack lists as `q-chip` rows;
  compose/`PackTaskTile` slots as dense `q-chip` instead of `.peek-slot-like`;
  reverting `PackTaskTile` to 300×200 / digit badge / compact labeled empty
  slots (use portrait pack-card + filled `.peek-slot-like--portrait` —
  SC-PACK-278); reverting `PackAnswerCardTile` to dual 150×200 / 300×200 or
  horizontal splitter (use portrait 156×≈206, content 24px, Edit `content.edit` — SC-PACK-222/225/282/283); fixed
  compose min 360/max 400, enlarging shared peek 6px dots, or reintroducing
  Cancel / non-peekSubmit Save (SC-PACK-279…281) — see
  [pack-cards.md](pack-cards.md). wrong tile sizes; `PackCsvImportDialog`;
  maps list as plain `q-item` — see [pack-cards.md](pack-cards.md).
- Task-set badge/total Material `q-icon` after `src/assets/content/task-set-*.svg`
  exist; soft-unpublish muted without `border-style: dashed`.
- Catalog/task-set resting surface re-hardcoded locally (`#2f2f2f`, `#aeaeae`,
  `--pack-list-action-outline`) instead of shared `--pack-card-*` on
  `.pack-card-grid` (SC-PACK-255).
- JS-built CSS mask vars as `` `url(${imported})` `` — Vite `data:` SVGs need
  `` `url("${imported}")` `` or `mask-image` drops (SC-MAP-68; see
  [pack-cards.md](pack-cards.md)).
- Soft status pills left on Quasar solid `color` fills without transparent
  reset before tone classes (map / task-set / catalog badges).
- Per-page background classes instead of shared `q-layout.app-page-bg`
  (SC-BRAND-21); painting underlay on `.peek-chrome` or the joint
  `.pack-card-grid, .peek-chrome` token selector (SC-PACK-285 — underlay
  layout-only on `.pack-card-grid`).
