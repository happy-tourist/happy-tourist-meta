---
name: client-locate-change-points
description: Finds files and exact places that need to be changed or where new files should be added in the happy-tourist Vue 3 tourist client based on a task description. Use when the user asks to analyze a task, locate implementation points, find affected files, or identify where changes should be made without editing code. Content hotspots include compose dialogs SC-PACK-256…263, never-live draft autosave/discard SC-PACK-264…268, persisted draft lifecycle SC-PACK-234/269…275 (`hasUnsubmittedChanges` / `canHardDelete` / hidden shell).
---

# Locate Change Points

Use this skill when the user gives a task statement and wants only analysis of where changes are needed in this client package (`happy-tourist.github.io`).

Stack: Vue 3 Composition API / `<script setup>`, Vue Router 5 (hash mode), Pinia 4, Quasar 2 + `@quasar/app-vite`, vue-i18n 11, `@colyseus/sdk` 0.18, TypeScript. Skills path for now: `.agents/skills/client/` in this repo (canonical copy may later live under `happy-tourist-meta`).

## Hard Rule

Do NOT edit, create, delete, format, or commit files.

Only inspect the codebase and report:

- existing files that likely need changes;
- exact pages, components, Pinia stores/actions/getters, boot files, routes, i18n, CSS, env/CI, or related server touch points;
- places where new files should be added, if the task requires new code;
- open questions when the implementation location cannot be determined confidently.

## Client Layer Map

Composition is flat under `src/`. Search and assign ownership top-down.

| Layer | Path | Role |
|-------|------|------|
| Routes | `src/router/routes.ts` + `index.ts` | hash routes + guards |
| Pages | `src/pages/*Page.vue` | LoginPage, LobbyPage, Support*, Content*, AdminUsersPage, GamePage |
| Components | `src/components/` | reusable widgets (`PasswordStrengthMeter`, `MapGridPreview`, `MapListCardTile`, `PackTasksCsvControls`, `PackTaskComposeDialog` peek-like task compose SC-PACK-258…263/276…281, portrait `PackAnswerCardTile` SC-PACK-222/225/282/283, portrait `PackTaskTile` SC-PACK-278/283, `PackListCardTile` catalog ~180×260 + published-only set preview SC-PACK-228/249…255, `PackTaskSetCardTile` task-set summary); prefer pages→stores for I/O |
| Lib | `src/lib/` | pure helpers (`passwordPolicy`, `boardGeometry` one center tile per finish cell SC-BOARD-55, `tileSkins` shared board/preview/palette PNGs, `packContentCsv`, `taskFilledSlots` / `resolveTaskFilledSlots` for list tiles SC-PACK-278, `editorDirty` pack autosave dedupe / map Submit baseline, …) |
| Boot | `src/boot/` | theme, i18n, colyseus |
| Stores | `src/stores/` | auth, theme, game, support, content, maps, example-store |
| CSS | `src/css/` | app.scss, quasar.variables.scss |
| Assets | `src/assets/` | brand / tourists / `tiles/{start,tile,tile-back,finish}.png` (via `lib/tileSkins`) / `board/{peek,push,return,flag,focus,end-turn,rescue,say}.png` (GamePage affordance `<img>`) / grilles / catapults; pack task-set SVG masks in `content/task-set-*.svg` (SC-PACK-248) |
| i18n | `src/i18n/` | en-US |
| Env/CI | `.env.*`, `.github/workflows/deploy.yml` | VITE_*, GitHub Pages |

Allowed dependency direction: `pages` → `stores` / `boot` / `components`. Keep **Colyseus I/O inside Pinia stores** (`auth`, `theme`, `game`, `support`, `content`) — do not scatter `client.*` across many components. Prefer importing `client` from `@/boot/colyseus` over `$colyseus`.

Scaffold leftovers (`EssentialLink.vue`, `example-store.ts`) are not part of the game flow — prefer login / lobby / support / content / game. Dead `pages/index*` were removed with brand cleanup.

### Routes

Router mode: hash (`/#/lobby`, `/#/support`, `/#/content/packs`, `/#/content/staff`, `/#/game/...`). Guards in `src/router/authGuard.ts` (`authBeforeEach`, wired from `index.ts`): await `auth.whenReady()`; ordinary `requiresAuth` → silent `loginAnonymously`; fail / no-session → `/lobby` once (or stay if already Lobby — never Login); staff/admin without session → `/lobby` (no anonymous); Login bounce only for registered; other `meta.guest` / staff-admin meta as in [guards.md](../client-work-with-auth/guards.md).

| Path | Name | Page / meta |
|------|------|-------------|
| `/` → `/lobby` | — | redirect |
| `/login` | `login` | `LoginPage`; `meta.guest` |
| `/lobby` | `lobby` | `LobbyPage`; `meta.requiresAuth` |
| `/support` | `support` | `SupportPage`; `meta.requiresAuth` |
| `/support/staff` | `support-staff` | `SupportStaffPage`; `requiresAuth` + `requiresStaff` |
| `/support/:id` | `support-ticket` | `SupportTicketPage`; `meta.requiresAuth` |
| `/admin/users` | `admin-users` | `AdminUsersPage`; `requiresAuth` + `requiresAdmin` |
| `/content/packs` | `content-catalog` | `ContentCatalogPage`; unified list filters/statuses/star; staff soft-unpublish; `meta.requiresAuth` |
| `/content/collection` | `content-collection` | **redirect** → `content-catalog` |
| `/content/my-moderation` | `content-my-moderation` | `ContentMyModerationPage`; deep-link retained; no non-staff nav; `meta.requiresAuth` |
| `/content/packs/new` | `content-pack-new` | `ContentPackCreatePage`; → working-copy editor; `meta.requiresAuth` |
| `/content/packs/:id` | `content-pack` | `ContentPackPage`; staff Edit+lock + unpublish/republish; add-task-set beside «Задания» (in-catalog); `meta.requiresAuth` |
| `/content/packs/:id/edit` | `content-pack-edit` | `ContentPackEditorPage` (creator working copy / staff save+lock session); `meta.requiresAuth` |
| `/content/packs/:id/add-task-set` | `content-pack-add-task-set` | `ContentPackAddTaskSetPage`; post-publish add-only; `meta.requiresAuth` |
| `/content/packs/:id/tasks/:taskSetId` | `content-pack-tasks` | `ContentPackTasksPage`; nested unpublished/staff session; `meta.requiresAuth` |
| `/content/packs/:id/moderation` | `content-pack-moderation` | `ContentPackModerationPage`; `meta.requiresAuth` |
| `/content/staff` | `content-staff` | `ContentStaffPage`; pending\|needs_revision queue; `requiresAuth` + `requiresStaff` |
| `/content/staff/requests/:id` | `content-staff-request` | `ContentStaffRequestPage`; Approve / needs-revision; no block UI |
| `/content/staff/requests/:id/tasks` | `content-staff-request-tasks` | `ContentStaffTasksPage`; redirect → hub |
| `/game/:roomId` | `game` | `GamePage`; `meta.requiresAuth` |
| `/:catchAll(.*)*` | — | redirect to `/lobby` |

## Decision Guidance

Use these rules to pick the layer before naming files.

### Where does UI live?

| If the change is… | Prefer |
|-------------------|--------|
| A new screen / URL | `src/router/routes.ts` (+ guard meta; logic in `authGuard.ts`) + new `src/pages/FooPage.vue` |
| Page-specific UI / interaction | owning `src/pages/*Page.vue` |
| Reusable across pages | `src/components/` (only when reuse is real; avoid premature extraction) |
| Global shell / brand logo / section nav / breadcrumbs / theme / leave | `src/App.vue` (elevated `q-header`: theme wordmarks 28px / toolbar 40 SC-BRAND-29/30; Packs/Maps/Support + staff Модерация; narrow burger **rightmost** + Acc/Theme/Logout **or** guest Theme-only SC-BRAND-19/22/24; wide registered account+theme+**icon-only** logout / guest theme only (no login) SC-BRAND-31; Game status + icon-only `header-game-leave` aria `game.leave` SC-LEAVE-13; `app-breadcrumbs` **inside** `q-page-container` SC-BRAND-17…18 + `--with-crumbs` flex SC-BRAND-23; `theme.error` banner; logo leave/toLobby/noop; syncs `auth` → `theme`) |
| Brand asset / title / favicon | `src/assets/brand/logo-light.png` + `logo-dark.png` (theme-aware header mark; **no** `logo.png`); `package.json` `productName` = `Happy Tourist`; `public/favicon.ico` + `index.html` (no PNG favicon set) |
| Account session logout | `src/pages/AccountPage.vue` — icon-only `data-test-id="account-logout"` (aria `auth.logout`, no `:label` — SC-BRAND-32) |
| Theme / Dark preference | `boot/theme.ts`, `stores/theme.ts`, `quasar.config.ts` (`Dark` plugin); guest `localStorage`; registered `GET`/`POST` `/api/theme` (restore ≠ JWT-only) |
| Theme / global styles | `src/css/quasar.variables.scss`, `src/css/app.scss` (`.text-muted`) |
| Copy / locale strings | `src/i18n/` (+ boot `src/boot/i18n.ts` if wiring changes) |

### Pinia as state / Colyseus boundary

Shared mutable session and realtime I/O belong in Pinia, not ad-hoc page-only `client.*` calls.

| Concern | Store surface (typical) |
|---------|-------------------------|
| Auth session | `stores/auth.ts`: `register` / `login` / `loginAnonymously` / `loginWithGoogle` / `logout` / `whenReady`; `isAuthenticated`, `displayName`, `role` / `isStaff` / `isAdmin`; optional `user.theme`; sync via `client.auth.onChange` |
| UI theme (chrome Dark) | `stores/theme.ts`: `syncFromAuthUser` / `toggle`; guest `localStorage` (`ht-theme`); registered `client.http.get('/api/theme')` restore (≠ JWT-only; **no** `auth.user` replace after GET) + `post` on toggle; `App.vue` stable `watch([() => auth.ready, () => auth.user?.id, () => auth.user?.anonymous], …)` (SC-THEME-10) |
| Support tickets / staff / admin | `stores/support.ts`: HTTP `/api/support/*` + `/api/admin/*` via `client.http` (`change_pack`+`packId`; staff `topic`/`status` query; admin `emailVerified`); pages `Support*` / `AdminUsersPage` |
| Content packs (unified list + favorites + working copy / author re-edit `editorKind` + `submitPack` + add-task-set **no** collection gate + staff take/lock/save + soft-unpublish/`inCatalog` + cascade + set marks without fan-out + neverLive ghost + list `openRequestType` + list `taskSetsPreview` SC-PACK-252/253 + persisted dirty/`canHardDelete`/hidden shell SC-PACK-234/269…275 + no moderation `catalogNav` SC-PACK-126…195 / no block UI) | `stores/content.ts`: HTTP `/api/content/*` (`listCatalog` + `openRequestType` + `taskSetsPreview` / `PackTaskSetPreview`, `starPack`/`unstarPack`, `takeModerationRequest`/`releaseModerationRequest`, `submitPack`, add-task-set + `discardAddTaskSetDraft`, `deleteUnpublishedPack`, `hasUnsubmittedChanges`/`canHardDelete`, `acquireEditLock`/`staffSavePack`, soft-unpublish, `listMyModeration`; `editorKind`; `TaskSet.neverLive`; `moderationTakeHeldBy`); pages `Content*` + `ContentCatalogPage`; shared queue type `map` |
| Content maps (list filters/statuses + paint editor + author re-edit + staff lock gated by `authorRequestOpen` + soft-unpublish; no collection; SC-MAP) | `stores/maps.ts` + `MapsListPage` / `MapEditorPage` + `MapGridPreview` / `MapListCardTile`; take via `content` store |
| Lobby room list | `stores/game.ts` `subscribeLobby` / `unsubscribeLobby` → LobbyRoom `rooms` / `+` / `-` |
| Enter / leave room | `createGame` / `joinGame` / `leaveGame` (`TOURIST_ROOM` / `LOBBY_ROOM`) |
| Room attach | `_attachRoom` `onStateChange` / `onLeave`; getter `isInRoom` |
| Errors / loading flags | store `error` / `loading` / `listing`; pages show `q-banner`; theme save fail → `App.vue` banner |

Local page state is fine for ephemeral UI (selected cell, form fields) that never leave that page. Game rules and board truth live on the server; client highlights are UI hints only.

### Colyseus / server contract

| If the change is… | Prefer |
|-------------------|--------|
| Client singleton / base URL | `src/boot/colyseus.ts` (`VITE_COLYSEUS_URL`) |
| Auth API usage | `stores/auth.ts` via `client.auth.*` (not `@colyseus/auth` — that package is server-side) |
| Room name, join options, move message, state fields | `stores/game.ts` + matching page; coordinate with sibling `../happy-tourist-server` |
| Env defaults / typed Vite keys | `.env.development`, `.env.production`, `env.d.ts` |
| GitHub Pages build / inject vars | `.github/workflows/deploy.yml` |

Do not invent room schemas, HTTP routes, or move payloads — note the server package when the contract must change.

### Forms, i18n, deploy

- Login / register / guest / Google → `pages/LoginPage.vue` + `stores/auth.ts` + `lib/passwordPolicy.ts` + `components/PasswordStrengthMeter.vue`.
- Forgot / confirm / reset SPA → `pages/ForgotPasswordPage.vue` / `ConfirmEmailPage.vue` / `ResetPasswordPage.vue` + `stores/auth`.
- Cabinet displayName / change-password / email → `pages/AccountPage.vue` + `stores/auth` (`updateDisplayName` / `changePassword` / `canChangePassword`).
- Lobby create / join / list (map+pack+taskSets pickers; `LobbyRoomCardTile` + `.pack-card-grid` listing + metadata `taskCount`; join busy-lock; clear stale rooms) → `pages/LobbyPage.vue` + `components/LobbyRoomCardTile.vue` + `stores/game.ts` (+ `stores/maps` / `stores/content` for pickers).
- Support create / list / thread / staff / admin roles → `pages/Support*.vue` / `AdminUsersPage.vue` + `stores/support.ts` (+ `auth.role` gating; `change_pack` + **in-catalog** pack select).
- Content packs unified catalog (filters/statuses/star; staff unpublish; **no** non-staff my-moderation nav) / live (author+staff Edit gates; star; add-task-set no collection) / editor (`editorKind` + author resubmit) / staff hub (**Take**) → `pages/Content*.vue` + `stores/content.ts`.
- Pack answers/tasks CSV import/export (SC-PACK-210…221; client-only `;` dialect + framed panel) + portrait pack-card list tiles SC-PACK-222…227/282/283 (answer ~156×206 column, content 24px + Edit `content.edit`; task portrait + filled peek minis) + catalog `PackListCardTile` ~180×260 + published-only set preview SC-PACK-228/249…255 + task-set `PackTaskSetCardTile` SC-PACK-229/239…248 (spacing retune SC-PACK-247; SVG total+badge via CSS mask from `src/assets/content/task-set-*.svg` SC-PACK-248; live/editor `#status` uses `*ModerationBadgeIconClass` span masks, not Material `q-icon`) + portrait `PackTaskTile` (dots + word badge + filled `.peek-slot-like--portrait`; `:filled-slots` via `lib/taskFilledSlots` — SC-PACK-278/283) → `lib/packContentCsv.ts` + `lib/taskFilledSlots.ts` + `PackTasksCsvControls` + `PackAnswerCardTile` / `PackTaskTile` / `PackListCardTile` / `PackTaskSetCardTile` + `ContentCatalogPage` / `ContentPackPage` / `ContentPackEditorPage` (answers + task-set cards) / `ContentPackAddTaskSetPage` + `ContentPackTasksPage` (tasks) + live/staff tile chrome; maps list `MapListCardTile` ~180 + overlay short badges + capacity rows + outline actions + quoted mask `url("${…}")` SC-MAP-55/66/67/68 (`MapsListPage` wires `taskSetCardBadge.*` / muted / short Снять/Вернуть; confirm long `maps.unpublish*`); Lobby selected map mini SC-LOBBY-31; i18n `content.export*Csv` / `import*Csv` / `csv*` / ordinal `taskSetLabel` (`#{n}`) / `packCardSetsOverflow` / card stats `taskSetCardTotal`/`taskSetCardDiff*` / short card `taskSetCardUnpublish`/`taskSetCardRepublish` on catalog + task-set + maps cards (SC-PACK-241/243/250; pack **header** + maps confirm keep long `unpublish`/`republish`) / `taskSetCardBadge.*` / `maps.mapCardPlayers`/`mapCardTourists`; tests `packContentCsv` / `taskFilledSlots` / `PackTasksCsvControls` / `ContentPackEditorCsv` / `ContentPackListCards` / `PackTaskSetCardTile` / `MapListCardTile` / `ContentMaps` / tile smoke.
- Staff published boot / author dirty Submit / live Tasks CSV hide / peek-slot chrome (SC-PACK-231…238/234/271…273, SC-MAP-62…65) → pack/add-task-set Submit from store `hasUnsubmittedChanges`; `lib/editorDirty.ts` = pack autosave dedupe (+ map Submit baseline) + `ContentPackEditorPage` / `ContentPackTasksPage` / `ContentPackAddTaskSetPage` / `MapEditorPage` + `.peek-slot-like` in `app.scss` / `PackTaskTile`; tests `editorDirty` / `ContentPackStaffBoot` / `ContentPackDirtySubmit` / `ContentPackDraftLifecycle` / `ContentPackTasksCsvHide` / `ContentMaps`.
- Answer/task compose dialogs (SC-PACK-256…263/276…281): Editor answer create/edit `q-dialog` (fields only, add control above list); Tasks/AddTaskSet `PackTaskComposeDialog` (interactive dots+word badge SC-PACK-276; width = four pool mini-cards + pad + ≈50px SC-PACK-279; compose-only larger dots SC-PACK-280; Save = peekSubmit-like / **no Cancel** SC-PACK-281; centered `.peek-slot-like--portrait` + `.peek-answer-mini` pool reusable without used-state chrome SC-PACK-263/277; no page `slot-picker-grid` / no AddTaskSet top `live-answer-card-grid`; CSV stays on page); Game peek same mini-card chrome + reuse (SC-BOARD-49/50…54) → `ContentPackEditorPage` / `ContentPackTasksPage` / `ContentPackAddTaskSetPage` / `PackTaskComposeDialog` / `GamePage` + `app.scss` `.peek-chrome`; tests `ContentPackAnswerCompose` / `ContentPackTaskCompose` / `GameBoardWire` (+ csv-hide / FollowUp4 updates).
- Add-task-set / pack draft lifecycle (SC-PACK-264…275): quiet `saveAddTaskSet` + top delete by `canHardDelete` (`discardAddTaskSetDraft` / `deleteUnpublishedPack`); hidden shell until activate; pending→draft; dirty needs_revision; tests `ContentPackAddTaskSetDraft` / `ContentPackDraftLifecycle` / `ContentPackDirtySubmit` / `content.draftLifecycle`.
- Content maps list filters/statuses / paint editor (board-sized field + under-map palette skins SC-MAP-54/71/72 via `lib/tileSkins`; quiet-save block + anti-stale SC-MAP-53) / author re-edit / staff Edit when no open author request → `MapsListPage` / `MapEditorPage` / `MapGridPreview` + `stores/maps.ts`.
- App Lobby breadcrumb → lobby (SC-BRAND-20) → `App.vue` crumbs + `AppHeaderChrome` tests.
- Board interaction / continuous board-busy / presence reserve / focus / shared peek / `rejoinGame` / tile skins + per-cell finish → `pages/GamePage.vue` + `stores/game.ts` + `lib/boardGeometry.ts` + `lib/tileSkins.ts` + `lib/focusActionable.ts` (+ `MapGridPreview` / map palette for shared skins).
- Locale messages → `src/i18n/` (default `en-US`; auth policy/cabinet + support incl. `change_pack` + `content.*` keys incl. `unpublish`/`republish`/`unpublishedByStaff` / `addTaskSet*` / `statuses.needs_revision` / ordinal `taskSetLabel` «Набор заданий #{n}» (no author; legacy `taskSetLabelFrom`) / card stats `taskSetCardTotal`/`taskSetCardDiff1..3` / short card actions `taskSetCardUnpublish`/`taskSetCardRepublish` on catalog + task-set + **maps list** cards (SC-PACK-241/243/250 / SC-MAP-55; pack **header** + confirm keep long `unpublish`/`republish`) / card badges `taskSetCardBadge.*` (SC-PACK-240; maps list pills too) / thread marks `taskSetStatusMarks.*` / `moderationThread` / `slotEmpty` / `submitHintNotDirty` / `deleteCardConfirm*` by hasLive / trash remove / CSV `export*Csv`/`import*Csv`/`csv*` / `errors.*` incl. `pack_unpublished` + lobby `taskSetOption` / `packSetsCaption` `{sets}` + `maps.*` list/editor/`mapCardPlayers`/`mapCardTourists`/tools/`submitHintNotDirty`/unpublishConfirm/`errors.*`).
- Unit tests (Vitest) → `vitest.config.ts` + `test/setup.ts` + colocated `src/**/__tests__/*` (incl. `Content*Acl.test.ts`, `ContentSoftUnpublish.test.ts`, `ContentFollowUp4.test.ts`, `ContentFollowUp5.test.ts`, `ContentPackTasksHints.test.ts`, `ContentModerationUx.test.ts` SC-PACK-126…136, `ContentPackAnswerCompose` / `ContentPackTaskCompose` SC-PACK-256…263/276…281 /
`PackTaskTile` / `taskFilledSlots` SC-PACK-278/283 / `ContentPackAddTaskSetDraft` SC-PACK-264…268 / `ContentPackDraftLifecycle` / `ContentPackDirtySubmit` SC-PACK-234/269…275 / `GameBoardWire` SC-BOARD-49, `content.simplifyAcl.test.ts` / `content.draftLifecycle.test.ts`, `packContentCsv` / `PackTasksCsvControls` / `ContentPackEditorCsv` / tile + list-card smoke SC-PACK-210…229/239…255 / `PackTaskSetCardTile`, `LobbyRoomCardTile` / `LobbyCreateWire` SC-LOBBY-24/25/26/33/34/35/36, `ContentMaps.test.ts` / `maps.paint.test.ts` SC-MAP-41…54, `AppHeaderChrome` SC-BRAND-17…20/29/30/31 + SC-LEAVE-13, `AccountLogout` SC-BRAND-32, `SupportChangePack.test.ts`, `support.changePack.test.ts`); store helper `isStaffEditSessionNavigation`; see meta `client-work-with-test`.
- Deploy / Pages 404 fallback → `.github/workflows/deploy.yml` (`quasar build -m spa`, `index.html` → `404.html`).

## Domain Hotspots

| Domain | Start here |
|--------|------------|
| Auth (email/password policy, anonymous, Google, cabinet profile, logout, role nav) | `pages/LoginPage.vue` / `AccountPage.vue` + `stores/auth.ts` + `lib/passwordPolicy.ts`; router guards in `router/index.ts` |
| Lobby (greeting + room list / create map+pack+sets / join busy-lock; sections/logout → App header) | `pages/LobbyPage.vue` + `stores/game` + maps/content pickers |
| Content packs (unified list + favorites + author re-edit + staff take; soft-unpublish; cascade; answers/tasks CSV + portrait `PackAnswerCardTile` SC-PACK-222/225/282/283 + portrait `PackTaskTile` SC-PACK-278/283 + catalog/list + set-preview + shared `--pack-card-*` + task-set summary cards SC-PACK-210…229/239…255; compose dialogs SC-PACK-256…263/276…281 + peek mini-card pool SC-BOARD-49/50…54; draft lifecycle SC-PACK-234/264…275) | `pages/Content*.vue` + `stores/content.ts` + `lib/packContentCsv` + `lib/taskFilledSlots` + framed CSV / `PackTasksCsvControls` / `PackTaskComposeDialog` / `PackAnswerCardTile` / `PackTaskTile` / `PackListCardTile` / `PackTaskSetCardTile` + `ContentUnifiedList` / `ContentAuthorEditTake` / FollowUp / CSV + tile / list-card / AnswerCompose / TaskCompose / AddTaskSetDraft / DraftLifecycle / DirtySubmit tests |
| Content maps (list ~180 cards + overlay short badges + outline actions + SC-MAP-68 quoted masks SC-MAP-55/66/67/68; board-sized paint + kind skins SC-MAP-54/71/72 + anti-stale save SC-MAP-53; author re-edit; staff take via content; SC-MAP) | `MapsListPage` / `MapListCardTile` / `MapEditorPage` + `MapGridPreview` + `lib/tileSkins` + `stores/maps.ts` + `ContentMaps.test.ts` / `MapListCardTile.test.ts` |
| Support (tickets / `change_pack` / staff queue / admin roles) | `pages/Support*.vue` / `AdminUsersPage.vue` + `stores/support.ts` |
| Game board (synced `grid` via `lib/boardGeometry` + shared `lib/tileSkins`; per-cell finish SC-BOARD-55 / SC-MOVE-65; illustrated `assets/board/*.png` affordances; unfinished pieces by pieceId, continuous board-busy, finish/timeout UX, dual presence rings + focus affordance, shared peek Q&A, strip, turn select/`sendMove`, rejoin) | `pages/GamePage.vue` + `stores/game` + `lib/boardGeometry` / `lib/tileSkins` / `lib/focusActionable` + `assets/board/` |
| Env / deploy | `.env.*`, `env.d.ts`, `boot/colyseus.ts`, `.github/workflows/deploy.yml` |
| Theme / layout / brand chrome | `App.vue` elevated header (theme wordmarks `logo-light`/`logo-dark` 28px / toolbar 40 SC-BRAND-29/30; sections; wide Acc/Theme/icon-only Logout or guest Theme-only SC-BRAND-22/31; narrow burger fold SC-BRAND-19/24; Game status + icon-only `header-game-leave` SC-LEAVE-13) + crumbs inside `q-page-container` (packs/maps/moderation SC-BRAND-17…18; Lobby crumb → lobby SC-BRAND-20) + Account icon-only logout SC-BRAND-32 + `stores/theme` + `boot/theme` + `assets/brand/` + `css/*` (board CSS ≠ app Dark) |
| App shell Vitest | `src/__tests__/AppHeaderChrome.test.ts` (sections/burger fold SC-BRAND-19 / crumbs / Lobby crumb SC-BRAND-20 / theme wordmarks SC-BRAND-29/30 / icon-only login|logout|leave SC-BRAND-31 / SC-LEAVE-13; Game `game-status` peek flash SC-PRESENCE-36) + `src/pages/__tests__/AccountLogout.test.ts` (SC-BRAND-32) |
| i18n copy | `src/i18n/`, boot `i18n` |

Today: GamePage board + dual presence rings (outer turn from `turnUntil`/`turnBudgetSeconds` — red when exactly 1 eligible seat, not via duration; inner reconnect) + unfinished pieces from synced `seats` (`touristId` + `pieces` (+ `finished`; empty until playing) + `connected` / `reconnectUntil` / `ready` / `finishPlace` / `timeExpired`) / `phase` / `maxSeats` / `countdownRemaining` / `currentTurnSessionId`; top opponents / spectator presence + seated strip (row / HUD ≤~420 → 2×2; no chip/`q-menu`) once own pieces exist; place + timer-only solo end modal (`lib/soloEndModalKind` always `'timer'` SC-PRESENCE-21/35); `removedTaskKeys` holes landable (red hints include them); countdown overlay; ready affordance; on `isPlaying && isMyTurn && !isMySeatFinished && !isMySeatTimeExpired` select/hints → `sendMove` (∞ steps when `budgetsInfinite`). Tourist reconnect via `localStorage` token. Room name `tourist`.

## Workflow

1. Read the task statement and extract:
   - target feature or behavior;
   - entities (auth, lobby rooms, game session/board, env/deploy), routes, store actions, UI labels;
   - whether the task changes existing behavior or adds a new flow;
   - whether the Colyseus server contract (room name, state, `move` message, live LobbyRoom listing) is involved.

2. Search by domain terms:
   - route paths and page names (`login`, `lobby`, `game`);
   - store names and actions (`register`, `login`, `subscribeLobby`, `unsubscribeLobby`, `createGame`, `joinGame`, `rejoinGame`, `leaveGame`);
   - Colyseus symbols (`TOURIST_ROOM`, `LOBBY_ROOM`, `client.auth`, `client.reconnect`, `onStateChange`, `room.send`);
   - env keys (`VITE_COLYSEUS_URL`, `VITE_API_URL`);
   - user-visible strings in pages and `src/i18n/`.

3. Walk ownership:
   - route → page → store / boot / component imports;
   - Pinia usage from the page;
   - Colyseus calls only inside `stores/auth`, `stores/theme`, `stores/game`, `stores/support`, `stores/content`, or `stores/maps` (flag page-level `client.*` as a smell to relocate);
   - server sibling when protocol/schema/room listing must change.

4. Apply decision guidance above to classify each hit as edit vs add, and note related store/boot/env/server touch points.

5. Stop after identifying change points. Do not implement.

## Output Format

Respond in Russian when the user writes in Russian. Prefer this compact plan (one line per file). Keep Layer Map / Domain Hotspots reasoning internal unless useful in a bullet.

```markdown
## План изменений

Добавить: N, Изменить: M, Удалить: K  (optional one-liner)

### Добавить
- `src/.../NewThing.vue` — что за файл и зачем. (confirmed|likely)

### Изменить
- `src/.../Existing.ts` — что меняется. (confirmed|likely)

### Удалить
- `src/.../Old.ts` — почему удаляем. (confirmed|likely)

## Related places
- `path` — why check during implementation.

## Неоднозначности
- only if unresolved; otherwise omit.
```

Also acceptable (legacy aliases): `## Where to add` / `## Where to edit` / `## Where to delete` with the same one-line bullets.

Omit empty groups. Order within a group by execution dependency (types/lib → store → components → page → tests). No code dumps, no step-by-step implementation. Prefer paths under `src/`, plus `.env.*` / `.github/workflows/` when relevant. For server contract work, cite `../happy-tourist-server` under Related (do not edit it from this skill).

## Confidence

Say **likely** when the location is inferred from naming or nearby patterns. Say **confirmed** only when the inspected code directly proves the need. Put the tag at the end of the bullet.
