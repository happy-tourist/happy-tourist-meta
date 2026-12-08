---
name: client-work-with-structure
description: >-
  Use when placing or moving UI in the happy-tourist Vue 3 client: pages
  (*Page.vue), components, Pinia stores, Quasar boot files, dependency
  direction, pages vs components vs stores vs App shell. Core placement in
  SKILL.md; Game/App standings + board chrome placement in game.md; pack/map
  tile details in work-with-stores topics. Shell: theme wordmarks 28px /
  icon-only session/leave; no page «В лобби»; no blocks/ or dialogs/ registry.
---

# Work With Structure

## Overview

Use this skill when creating or relocating UI under `src`. Feature UI is
layered as **pages → stores / boot / components**. There are **no** `blocks/`
or `dialogs/` registry layers (unlike B2B).

Stack: Vue 3 Composition API (`<script setup>`), TypeScript, Vue Router 5
(hash), Pinia 4, Quasar 2 (`@quasar/app-vite`), vue-i18n, `@colyseus/sdk`.

Path alias: `@/` → `src/`.

Skills for this client live under `.agents/skills/client/` (this package; meta
may also host copies later).

## Specialized Topics

Read the matching file in this folder when the change involves that area
(do not load every file at once):

| Topic | File |
|-------|------|
| Game / App placement (board + standings) | [game.md](game.md) |

## Core Rules

1. Before adding folders, inspect a nearby peer in the **same layer** and match its file name and import style.
2. Create only the files the feature needs. Do not add empty stubs “for later”.
3. Place UI by layer role (route page vs reusable widget vs store-owned I/O).
4. Respect **allowed dependency direction** (see below). Never invert layers.
5. Import `.vue` / `.ts` by direct path. No per-feature `index.ts` barrels required.
6. Keep `App.vue` as the shared shell: `q-layout` → shared elevated `q-header` (theme wordmarks `logo-light`/`logo-dark` via `$q.dark.isActive`, height **28px** / toolbar min-height **40** SC-BRAND-29/30 left always as the **same** interactive button; section Packs/Maps/Support + staff Модерация off-Game; **wide** theme + icon-only registered logout (guest: theme only, no login) SC-BRAND-22/31; **narrow** section burger rightmost with Acc/Theme/Logout **or** Theme-only for guest — SC-BRAND-19/24; on **Game** centered match status + icon-only right-side leave aria `game.leave` SC-LEAVE-13, no section-burger fold; leave = logo click **and** `header-game-leave` + confirm) → `q-page-container` (packs/maps/**moderation** breadcrumbs first — SC-BRAND-17…18 / D13 + `--with-crumbs` flex SC-BRAND-23; not sibling above container; not inside `q-header`) → theme `q-banner` + `<router-view />`. Logo click modes: auth → lobby / lobby noop / Game leave / other authenticated → lobby (never swap to bare decorative `img`; never revive `brand/logo.png`). Page banners stay **inside each page**; do **not** reintroduce Lobby section/logout toolbar, Material `logout` as Game leave, page-level «В лобби» / list «К наборам» / «К картам» / moderation `catalogNav` when crumbs cover the path, or a page-local Game leave/status header; do not duplicate the theme toggle per page.
7. Keep Colyseus auth/room/theme/support/content/maps I/O inside Pinia stores (`auth`, `theme`, `game`, `support`, `content`, `maps`); device-local lobby `doneHints` in `lobbyOnboarding` and game `doneBundles` in `gameOnboarding` (no HTTP). Prefer `import { client } from '@/boot/colyseus'` over `$colyseus` in script.
8. Use Quasar auto-imported components (`q-page`, `q-btn`, …). Do not manually register Quasar UI components.
9. Prefer Composition API + `<script setup lang="ts">`. Do not introduce Options API pages.

## Stop: prop-passthrough / slot-relay wrappers

Do **not** add thin wrapper components (or “facade” pages) that only forward props/slots/events to a child without owning layout, state, or domain logic.

Red flags:

- new `FooWrapper.vue` / `FooContainer.vue` whose template is mostly `<Child v-bind="$attrs">` / slot relay;
- page that only mounts one component and re-exports its events with no page-level concern;
- shared component invented so two pages can share passthrough shells they then customize via more slots.

**Gate before creating such a wrapper:**

1. Prefer the flatter shape: put markup in the parent page, or one shared leaf component with real UI logic.
2. **Warn in chat**: name the planned wrapper, say it looks like prop/slot passthrough, propose the flatter alternative.
3. **Wait for explicit confirmation** before creating or expanding that wrapper. Silence / “continue the task” is **not** confirmation for this gate.
4. Only after the user confirms — create it.

When reviewing, flag existing passthrough wrappers the same way and prefer removing them when the flatter shape is clear. This does **not** ban legitimate pages that compose stores + several children, or shared widgets with real presentation logic.

## Folder Map (`src`)

| Layer | Path | Role |
|-------|------|------|
| Pages | `src/pages/*Page.vue` | Route-level screens; compose stores + Quasar + optional components |
| Components | `src/components/` | Reusable widgets (e.g. `PasswordStrengthMeter.vue`, `MapGridPreview.vue`, `MapListCardTile.vue`, `LobbyRoomCardTile.vue` lobby listing ~180 + `--pack-card-*` SC-LOBBY-25/33/36, `GameKnowledgeStandingsTable.vue` shared standings rows for App header status+list + multi knowledge modal — SC-PRESENCE-72…75 / D5; `PackTasksCsvControls.vue`, `PackTaskComposeDialog.vue` dots+badge + portrait slots + mini-card pool SC-PACK-258…263/276…281, portrait `PackAnswerCardTile.vue` SC-PACK-222/225/282/283, portrait `PackTaskTile.vue` SC-PACK-278/283, `PackListCardTile.vue` catalog ~180×260 + published-only set preview SC-PACK-228/249…255, `PackTaskSetCardTile.vue` live/editor task-set summary; plus Quasar scaffold leftovers) |
| Lib | `src/lib/` | Pure helpers without Pinia/Colyseus I/O (`passwordPolicy.ts`, `passwordStrength.ts`, `formatAuthError.ts` — OAuth/`Error.code` → readable store `error` for Google SC-AUTH-05/16; `packContentCsv.ts` — `;` CSV answers/tasks + `downloadCsvText`; `taskFilledSlots.ts` — list-tile filled slots SC-PACK-278; `editorDirty.ts` — Submit dirty fingerprint / pack session baseline SC-PACK-234 / SC-MAP-65; `boardGeometry.ts` — one `center` tile per finish/`7` (SC-BOARD-55); `tileSkins.ts` — shared PNG CSS vars for GamePage / `MapGridPreview` / map palette; `travelClip.ts` — finish/return paint helpers for GamePage presentation clip; `knowledgeStandings.ts` — pure delivered/`deliveredAt`/join order for store getter — D2 / SC-MOVE-132…134; `preloadGameImages.ts` — warm-decode static Game play URLs on mount — SC-BOARD-96; `activeDriverScope.ts` — lobby\|game Driver `onDestroyed` routing; `gameOnboardingSteps.ts` — game training step defs; details [game.md](game.md) / `work-with-pages/game-onboarding.md`) |
| Stores | `src/stores/` | Pinia: `auth`, `theme`, `game`, `support`, `content`, `maps`, `lobbyOnboarding`, `gameOnboarding` (+ unused scaffold `example-store`) |
| Boot | `src/boot/` | Quasar boot: `theme`, `i18n`, `colyseus`, `driver` (registered in `quasar.config.ts`; `framework.plugins: ['Dark', 'Notify']` — Notify for peek outcome toasts SC-BOARD-88; `driver` = `@gfmois/vue3-driver` lobby|game onboarding via `activeDriverScope`) |
| Router | `src/router/` | `routes.ts` + `authGuard.ts` (`authBeforeEach`; wired from `index.ts`; `filenameBasedRouting: false`) |
| i18n | `src/i18n/` | Locale message trees (`en-US`) |
| CSS | `src/css/` | `app.scss` (`.app-page-bg` shell theme×viewport fixed cover SC-BRAND-21; catalog chrome `.catalog-list-*` + header/crumb tokens SC-BRAND-25 — create CTA = Lobby Quasar primary, **no** `.catalog-list-create` sizing SC-BRAND-27; `.q-page-container--with-crumbs` flex SC-BRAND-23; `.pack-card-grid` wrap + shared `--pack-card-*` SC-PACK-255 + layout-only translucent underlay SC-PACK-285 / SC-BRAND-28 — **not** on `.peek-chrome`, **no** solid cream/navy catalog override), `quasar.variables.scss` |
| Assets | `src/assets/` | Static assets (`brand/logo-light.png` + `brand/logo-dark.png` theme wordmarks SC-BRAND-29 — **no** `logo.png` mascot; `packs/pack-bg-{desktop|mobile}-{light|dark}.jpg` shell page art SC-BRAND-21; `tourists/…`, `tiles/{start,tile,tile-back,finish}.png` via `src/lib/tileSkins.ts` (board + MapGridPreview + map palette), `board/{peek,push,return,flag,focus,end-turn,rescue,say}.png` illustrated GamePage affordances as `<img class="board-action-icon">` (not Material `q-icon`), `grilles/grille.png`, `catapults/catapult.png` + `catapult-broken.png`, `content/task-set-card-tasks.svg` + `content/task-set-badge-{revise,pending,unpublished,draft}.svg` for `PackTaskSetCardTile` CSS masks — SC-PACK-248; `content/map-card-players.svg` + `content/map-card-tourists.svg` for `MapListCardTile` capacity masks — SC-MAP-55; `content/lobby-room-card-seats.svg` for `LobbyRoomCardTile` seats mask — SC-LOBBY-25/36, …) |

Outside `src`: `public/` (product `favicon.ico` only — no scaffold PNG icon set), `quasar.config.ts`, `package.json` (`productName` = `Happy Tourist`), `.env.development` / `.env.production`, `.github/workflows/`.

**Not used in this project:** `src/blocks/`, `src/dialogs/`, Vuex, axios BFF layer, `*View` page suffix.

Scaffold leftovers (`EssentialLink.vue`, `example-store.ts`) — prefer the login / forgot / account / lobby / game flow; do not extend scaffold paths for new features. Dead `pages/index*` and Quasar logo SVG were removed.

## Dependency Direction

Allowed:

```text
pages       →  stores / boot / components / router (params)
components  →  other components (keep lean; prefer props over store)
stores      →  boot/colyseus (client); theme store also uses boot/theme helpers
boot        →  env / SDK / i18n / early Dark apply / app-wide plugins (e.g. vue3-driver)
App.vue     →  layout (`q-layout.app-page-bg` SC-BRAND-21) + elevated header (theme wordmarks 28px / toolbar 40 SC-BRAND-29/30; sections; wide Acc/Theme/icon-only Logout or guest Theme-only SC-BRAND-22/31; narrow burger fold SC-BRAND-19/24; Game status+list group SC-PRESENCE-75 + icon-only header-game-leave SC-LEAVE-13) + crumbs inside q-page-container (SC-BRAND-17 + `--with-crumbs` SC-BRAND-23) + banner + auth→theme sync
```

Also normal:

- Pages call Pinia actions (`useAuthStore`, `useGameStore`, `useMapsStore`, …) and read store state.
- `App.vue` uses `useThemeStore` / `useAuthStore` / `useContentStore` / `useMapsStore` for shared chrome (theme, sections, crumbs, registered logout; guest theme only — no login) and on Game also `useGameStore` for leave (logo + `header-game-leave`) + match status + standings list in `game-status-group` (not pages; SC-PRESENCE-75).
- Router `authGuard` awaits `useAuthStore().whenReady()`; ordinary `requiresAuth` → silent `loginAnonymously` (fail → Lobby once / stay on Lobby — never Login; staff/admin → `/lobby`, no anonymous); Login bounce only for registered; other `meta.guest` bounce any authenticated.
- Quasar components used in templates without local imports (auto-import).

**Forbidden inversions:**

| Wrong | Why |
|-------|-----|
| `components` → `pages` | Widgets stay page-agnostic |
| `stores` → `pages` / `components` | Data layer must not import UI |
| `boot` → `pages` / `components` | Boot is app setup only |
| Scattering `client.*` across many components | Keep Colyseus I/O in `stores/auth`, `stores/theme`, `stores/game`, `stores/support`, `stores/content`, `stores/maps` (lobby `doneHints` → `lobbyOnboarding`; game `doneBundles` → `gameOnboarding`; no HTTP) |
| Adding `blocks/` or `dialogs/` registry “like B2B” | This app has no those layers |

## Where New UI Belongs

Decide in this order:

1. **New route / screen?** → `src/pages/<Name>Page.vue` + route in `src/router/routes.ts`
2. **Reusable control used in 2+ pages or clearly generic?** → `src/components/<Name>.vue` (or small folder if peers do)
3. **Auth / room / move / listing / theme preference / content packs / content maps / device lobby or game onboarding logic?** → Pinia store (`stores/auth.ts`, `stores/theme.ts`, `stores/game.ts`, `stores/support.ts`, `stores/content.ts`, `stores/maps.ts`, `stores/lobbyOnboarding.ts`, or `stores/gameOnboarding.ts`), not inline in the page beyond thin wiring
4. **App-wide plugin / SDK singleton / early Dark apply / Driver.js tour plugin?** → Quasar boot file under `src/boot/` + register in `quasar.config.ts` (`driver` for `@gfmois/vue3-driver`; dual lobby|game `onDestroyed` via `activeDriverScope`)
5. **Page-local overlay / dialog?** → Keep in the page (or extract a component) with local `ref` / Quasar dialog props — **do not** invent a global dialogs registry. Exception: Game leave confirm **and** header standings dialog live in `App.vue` (shared shell); reuse `GameKnowledgeStandingsTable` from `GamePage` knowledge modal when multi.

### Pages vs components — what belongs where

**Put in pages**

- Route entry (`*Page.vue`) and page orchestration (form state, selection, route params).
- Screen chrome for that route (title, filters). Brand logo + section nav +
  session logout + Game leave/status + packs/maps/moderation breadcrumbs
  (**inside** `q-page-container` offset zone, SC-BRAND-17…18) live in `App.vue`,
  not on Lobby/Game/list pages; do not add page «В лобби» / «К наборам» / «К картам»
  / moderation `catalogNav` when crumbs cover the path.
- Markup that exists only on that route (lobby list, board + sticky `.game-hud`, login forms).
- Thin wiring: call store actions, show page `store.error` via `q-banner`.

**Put in components**

- Small reusable widgets shared by 2+ pages (or clearly extractable board/cell chrome once reused).
- Prefer extracting only when reuse or page size justifies it — pages may own substantial markup today.

**Put in stores**

- Colyseus auth: register / login / anonymous / Google / logout / `whenReady`.
- Theme preference: Quasar Dark + guest `localStorage` / registered `GET`+`POST` `/api/theme` (restore ≠ JWT-only; `stores/theme.ts`).
- Room lifecycle: `subscribeLobby`, `unsubscribeLobby`, `createGame`, `joinGame`, `leaveGame`.
- Mirrored room state: `board`, `myColor`, `currentTurn`, `status`, `rooms`, errors.

**Put in boot**

- `theme` — early `Dark.set` from `localStorage` (`ht-theme`) or `auto`.
- `i18n` — `createI18n` + `app.use`.
- `colyseus` — `new Client(...)`, export `client`, optional `$colyseus` globalProperty.

### What NOT to put

| Avoid | Prefer |
|-------|--------|
| Per-page theme toggle or theme HTTP | Shared `App.vue` header + `stores/theme` |
| Colyseus `client.create` / `send` / `auth.*` / theme POST in a random component | `stores/auth`, `stores/theme`, `stores/game`, `stores/support`, `stores/content`, or `stores/maps` |
| New `*View.vue` naming | `*Page.vue` |
| `src/blocks/` or `src/dialogs/index` registry | Page-local UI or a plain component |
| Empty layer folders “for later” | Add when the first file is needed |
| Extending unused scaffold pages / Quasar logo / PNG favicon set | Add `*Page.vue` + `routes.ts`; brand logo in App; `productName` + `favicon.ico` only |
| Manual Quasar component registration | Auto-import |
| New axios/API module for Colyseus HTTP | LobbyRoom via store (`subscribeLobby`); `client.http` only as unused fallback |

## Naming

| Kind | Convention | Examples |
|------|------------|----------|
| Page file | PascalCase + `Page` suffix | `LoginPage.vue`, `ForgotPasswordPage.vue`, `ConfirmEmailPage.vue`, `ResetPasswordPage.vue`, `AccountPage.vue`, `LobbyPage.vue`, `GamePage.vue` |
| Route `name` | lowercase (existing) | `login`, `lobby`, `game` |
| Component file | PascalCase | `EssentialLink.vue` (scaffold); new: `BoardCell.vue` |
| Store file | kebab or descriptive | `auth.ts`, `theme.ts`, `game.ts` |
| Boot file | lowercase | `theme.ts`, `i18n.ts`, `colyseus.ts` |
| Imports | Alias `@/` | `import { client } from '@/boot/colyseus'` |

Pages are **flat files** under `src/pages/` (not `pages/LoginPage/LoginPage.vue` folders), matching current peers.

## Typical Shapes

### Page

```text
src/pages/LobbyPage.vue   # <script setup lang="ts"> + Quasar template
```

Existing pages: `LoginPage`, `ForgotPasswordPage`, `ConfirmEmailPage`, `ResetPasswordPage`, `AccountPage`, `LobbyPage`, `GamePage`.

### Component (when extracted)

```text
src/components/BoardCell.vue
```

### Store

```text
src/stores/auth.ts              # setup store
src/stores/theme.ts             # setup store — Quasar Dark preference
src/stores/game.ts              # options store
src/stores/support.ts           # setup store
src/stores/content.ts           # setup store
src/stores/maps.ts              # setup store
src/stores/lobbyOnboarding.ts   # setup store — device lobby doneHints progress
src/stores/gameOnboarding.ts    # setup store — device game doneBundles progress
src/stores/index.ts             # Quasar Pinia entry
```

### Boot

```text
src/boot/theme.ts
src/boot/i18n.ts
src/boot/colyseus.ts
src/boot/driver.ts   # @gfmois/vue3-driver + driver.js CSS; defaultScope lobby; dual onDestroyed
```

Registered in `quasar.config.ts` boot array: `theme`, `i18n`, `colyseus`, `driver` (+ `framework.plugins: ['Dark', 'Notify']`).

## Real Composition Examples

**Auth pages** — `LoginPage` / `ForgotPasswordPage` / `ConfirmEmailPage` / `ResetPasswordPage` / `AccountPage` use `useAuthStore()` (register / login / anonymous / Google / forgot / confirmEmail / resetPassword / send-confirm / change-email); show `error` banner / dialogs; no Colyseus calls outside the store. Confirm/reset product UX is **SPA + JSON** (`/#/confirm-email`, `/#/reset-password`) — not API HTML.

**Lobby / Game / App Game chrome** — create options, board/presence placement, shared `GameKnowledgeStandingsTable`, App header standings/leave/status: see [game.md](game.md). Lobby first-visit welcome + Driver tour + Complete/people gate: `work-with-lobby/onboarding.md` (`lobbyOnboarding` + `gameOnboarding` + `boot/driver`). Game training bundles: `work-with-pages/game-onboarding.md`.

**Boot** — `theme.ts` applies early Dark (`readStoredTheme` / `clearStoredTheme`); `colyseus.ts` exports singleton `client`; `driver.ts` installs `@gfmois/vue3-driver` (`defaultScope: 'lobby'`, `onDestroyed` routes by `activeDriverScope` → lobby marks `activeHintId` when set / game clears active only); stores import them.

## Creating New Pieces — Checklist

**New page**

1. `src/pages/<Name>Page.vue` with `<script setup lang="ts">`.
2. Add route in `src/router/routes.ts` (lazy `() => import('@/pages/...')`), set `meta.requiresAuth` or `meta.guest` as needed.
3. Wire UI to Pinia; keep Colyseus I/O in stores.
4. Keep Lobby greeting/list chrome in the page; shared brand logo + section nav + theme + registered logout (guest: theme only) + Game leave/status + breadcrumbs stay in `App.vue` (no page «В лобби» / Lobby Packs-Maps-Support-logout toolbar; no header guest login).

**New component**

1. `src/components/<Name>.vue`.
2. Import from pages (or other components); do not import pages/stores unless clearly justified — prefer props/emits.
3. Do not call Colyseus directly; emit events or accept callbacks from the page/store consumer.

**New store logic**

1. Extend `stores/auth.ts`, `stores/theme.ts`, `stores/game.ts`, `stores/support.ts`, `stores/content.ts`, `stores/maps.ts`, `stores/lobbyOnboarding.ts`, or `stores/gameOnboarding.ts` (or add a focused store if domain is new).
2. Import `client` from `@/boot/colyseus` when calling the SDK (skip for pure device prefs like `lobbyOnboarding` / `gameOnboarding`).
3. Surface `error` / loading flags for pages (or `App.vue` for theme) to display.

**New boot file**

1. `src/boot/<name>.ts`.
2. Register in `quasar.config.ts` boot list.
3. Export symbols for stores/pages to import; avoid putting feature UI there.

## Domain Anchors

| Domain | Page | Store / boot |
|--------|------|----------------|
| Auth | `LoginPage` / `ForgotPasswordPage` / `ConfirmEmailPage` / `ResetPasswordPage` / `AccountPage` | `stores/auth` + `boot/colyseus`; policy/meter: `lib/passwordPolicy` + `components/PasswordStrengthMeter` |
| Theme (chrome Dark) | `App.vue` header | `stores/theme` + `boot/theme` |
| Lobby / Game / App standings | see [game.md](game.md); lobby onboarding → `work-with-lobby/onboarding.md`; game training → `work-with-pages/game-onboarding.md` | `stores/game` + `lib/knowledgeStandings` + `GameKnowledgeStandingsTable` + `lib/preloadGameImages`; onboarding: `lobbyOnboarding` + `gameOnboarding` + `boot/driver` + `lib/activeDriverScope` / `gameOnboardingSteps` |
| Content packs | `ContentCatalogPage` (~180×260 `PackListCardTile` grid SC-PACK-228/249…255; published-only set preview; soft-unpub `:muted`; staff unpublish/republish + confirm; body click opens pack — not root `:to`; actions/star `@click.stop`; hidden untouched shells SC-PACK-269) / `ContentCollectionPage` (redirect → catalog) / `ContentMyModerationPage` / `ContentPackPage` (task-set `PackTaskSetCardTile` SC-PACK-229/239…248; staff Edit+lock; pack chrome long `unpublish`/`republish`; **card** short `taskSetCardUnpublish`/`taskSetCardRepublish`; ordinal `taskSetLabel` `#{n}` no author; add-task-set beside «Задания»; answer tiles) / `ContentPackCreatePage` / `ContentPackEditorPage` (set soft-hide; `cascade-gap-outline`; editor `PackTaskSetCardTile` SC-PACK-229/239…248 + short card Снять/Вернуть; answers CSV framed panel + add-answer control + answer compose `q-dialog` fields-only SC-PACK-256/257 + portrait `PackAnswerCardTile` list SC-PACK-210…227/282/283; Submit = server dirty; top delete by `canHardDelete`) / `ContentPackAddTaskSetPage` (top delete by `canHardDelete` SC-PACK-266/274 → add-question → `PackTasksCsvControls` → portrait `PackTaskTile` + `resolveTaskFilledSlots` SC-PACK-278/283; quiet debounce `saveAddTaskSet` SC-PACK-264/265/271; task compose via `PackTaskComposeDialog` mini-card pool SC-PACK-258…263/276…281; **no** top `live-answer-card-grid` SC-PACK-261; thread) / `ContentPackTasksPage` (live drill-in; `taskSetLabel` `#{n}` heading; `content.back`; same add → CSV → list + `PackTaskComposeDialog`; set unpublish inside Edit may keep long copy) / `ContentPackModerationPage` / `ContentStaffPage` / `ContentStaffRequestPage` (Approve / needs-revision; answer/task tiles + `taskSetLabel`; **no** unpublish; no block UI) / `ContentStaffTasksPage` (→ hub) | `stores/content` HTTP (`client.http`); working copy + `submitPack` + add-task-set + `discardAddTaskSetDraft` / `deleteUnpublishedPack` + `hasUnsubmittedChanges`/`canHardDelete` SC-PACK-264…275 (meta `pack-lifecycle.md`) + staff lock session + soft-unpublish pack+set (`unpublishPack`/`republishPack`/`unpublishTaskSet`/`republishTaskSet`, `inCatalog`) + cascadeGap* + `authorDisplayName` (ACL/API; not UI labels) + SC-PACK-126…136/239…248/256…283 + needs_revision; CSV parse/serialize in `lib/packContentCsv` (no new HTTP); framed CSV panel — no `PackCsvImportDialog` |
| Content maps | `MapsListPage` (`MapListCardTile` ~180 grid SC-MAP-55/66/67/68 — overlay short badges, capacity rows, outline actions, no author; quoted Vite mask `url("${…}")`; author draft/pending/needs_revision → Edit; clean published → View) / `MapEditorPage` (title-row Edit SC-MAP-51; board field + under-map palette SC-MAP-54; centered seats SC-MAP-56; anti-stale quiet save SC-MAP-53; + `MapGridPreview`) | `stores/maps` HTTP (`client.http`); take via `content` store; no collection |
| Support | `SupportPage` / `SupportTicketPage` / `SupportStaffPage` | `stores/support` |
| Brand / title / favicon | `App.vue` + `package.json` / `index.html` / `public/favicon.ico` | `assets/brand/logo-light.png` + `logo-dark.png` (theme-aware; height 28px); `productName` Happy Tourist; single favicon |
| Shell | `App.vue` | layout + sections + crumbs + theme + logout / Game leave + status+list standings (SC-PRESENCE-75) + `router-view` |

Routes (from `src/router/routes.ts`):

| Path | Name | Meta |
|------|------|------|
| `/` → `/lobby` | — | redirect |
| `/login` | `login` | `guest` |
| `/lobby` | `lobby` | `requiresAuth` |
| `/game/:roomId` | `game` | `requiresAuth` |
| `/:catchAll(.*)*` | — | → `/lobby` |

Router mode: **hash** (`/#/lobby`, `/#/game/...`).

Board geometry from synced `grid` via `src/lib/boardGeometry.ts` (+ `focusActionable.ts` for presence focus); authority for seating/turn/move is server schema + `move` `{ pieceId, row, col }`.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Naming a screen `*View.vue` | Use `*Page.vue` |
| Adding `blocks/` or a dialogs registry | Keep UI in page/component |
| Putting room/auth/theme/support/content SDK calls in the page body | Move to `stores/auth` / `stores/theme` / `stores/game` / `stores/support` / `stores/content` |
| Collection list row with `:to` plus side Edit/trash | Quasar router-link races icons — use `@click` navigate + `@click.stop` on side actions (`work-with-pages`) |
| Showing Edit on a `blocked` pack (collection or live) | Hide Edit when `blocked` (SC-PACK-25); collect may stay disabled |
| Importing a page from a component | Invert: page imports the component |
| Duplicating theme toggle on every page | Keep shared toggle in `App.vue` |
| Reintroducing page-local Game leave/status/standings or Lobby section/logout toolbar | Keep leave via brand logo **and** `header-game-leave` + status+list (`game-status-group` SC-PRESENCE-75) / sections/logout in `App.vue` (`work-with-pages`) |
| Swapping logo button ↔ bare `img` / decorative auth / reviving `brand/logo.png` | Keep one always-button theme wordmark control (60px SC-BRAND-29/30); auth/other → lobby, lobby noop (`work-with-pages`) |
| Adding page «В лобби» buttons | Use App brand logo (`auth.backToLobby` aria-only) |
| Using removed scaffold `pages/index*` / Quasar logo for new routes | Add `*Page.vue` + `routes.ts` entry |
| Reintroducing Vuex or axios for Colyseus | Pinia + `client` / `client.http` |
| Manual Quasar imports for auto-imported tags | Use `q-*` in template as-is |
| Pack task-set / map-card badge/total/capacity icons as Material `q-icon` or under `public/` | Keep SVGs in `src/assets/content/`; wire via CSS mask + `currentColor` on `PackTaskSetCardTile` / `MapListCardTile` (see `work-with-styles/pack-cards.md`) |
| Board-action affordances (peek/rescue/push/return/say/focus/end-turn/flag) as Material `q-icon` or under `public/` | Keep PNGs in `src/assets/board/`; wire as `<img class="board-action-icon">` on GamePage (see `work-with-game-board` / `work-with-styles/board.md`); budgets HUD + ready stay Material |
| JS-built mask CSS vars as `` `url(${imported})` `` | Quote Vite imports: `` `url("${imported}")` `` on map/pack/task-set tiles (SC-MAP-68) |

## Related Skills

- Page routing / guards → `work-with-pages`
- Pinia auth/theme/game → `work-with-stores`
- Quasar Dark / muted chrome → `work-with-styles`
- Sibling server contracts → `../happy-tourist-server` (coordinate room name `tourist`, move payload, state shape, `/api/theme`)

## Verification

For structure-only placement tasks, confirm:

- [ ] Correct layer (`pages` / `components` / `stores` / `boot`)
- [ ] `*Page.vue` naming (not `*View`)
- [ ] No new `blocks/` or `dialogs/` registry
- [ ] Dependency direction respected
- [ ] Colyseus I/O stays in stores (`auth` / `theme` / `game` / `support` / `content`)
- [ ] Route registered in `routes.ts` with correct meta
- [ ] Shared theme wordmarks 28px / toolbar 40 (SC-BRAND-29/30) + section nav + crumbs + theme + icon-only registered logout (guest theme only — no login) (SC-BRAND-31) stay in `App.vue`; Game leave via logo **and** icon-only `header-game-leave` (aria `game.leave`) + status+list (`game-status-group` SC-PRESENCE-75) in App; Account logout icon-only (SC-BRAND-32); Game mount preload via `lib/preloadGameImages` (SC-BOARD-96); no page «В лобби» / Lobby section toolbar; other route chrome stays in pages
