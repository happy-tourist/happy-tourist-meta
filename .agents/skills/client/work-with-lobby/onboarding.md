# Lobby onboarding overlay (`lobby/onboarding`)

Read with [SKILL.md](SKILL.md) when changing the Lobby first-visit welcome /
Driver tour / per-hint device progress / Complete training / people create-join
gate while game training incomplete. Create/join/listing contract stays
`lobby/rooms` — this overlay is **client-only** (no server sync). Game bundles /
`trainingPause`: `work-with-pages/game-onboarding.md`.

Guest and registered share the same empty-progress gate (SC-ONBOARD-08).

## Contract

| Piece | Contract |
|-------|----------|
| Welcome | Persistent `q-dialog` — only when lobby `doneHints` is **empty**; «Объяснить правила» / «Уже умею играть»; no Esc/overlay/X dismiss (SC-ONBOARD-01). Partial progress → **no** auto welcome; resume next applicable hint (SC-ONBOARD-21) |
| Explain | Close dialog → `markTourStarted()` → surface `useDriver().start('lobby')` after `nextTick`/`rAF` — one drive with remaining `createBtn`→`rooms` so **Назад** works on `rooms` (SC-ONBOARD-02) |
| Already know | `lobbyOnboarding.markCompleted()` **and** `gameOnboarding.markAllDone()`; **no** tour (SC-ONBOARD-03 / SC-ONBOARD-22) |
| Explicit dismiss | Popover close / Далее / Готово → `markHintDone(activeHintId)` via boot `onDestroyed` → lobby `onTourDestroyed` **only if** `activeHintId` still set — **not** full complete (SC-ONBOARD-04) |
| Abort leave/close | Leave Lobby or **Cancel** create (cancel stays enabled mid-hint): `clearActiveHintId()` **before** Driver destroy so abort does **not** mark the current hint; same remaining hint resumes later. Form fields stay `:disable` while a create popover is active; cancel is the escape hatch |
| Mid-tour leave | LobbyPage `onUnmounted`: abort-clear active, then tear down (vue3-driver may not fire `onDestroyed` on route change) |
| Full lobby complete | Every catalog id ∈ `doneHints` (`isFullyComplete` / compat `lobbyCompleted`) — no auto welcome / auto tour (SC-ONBOARD-05); revisit same browser profile keeps skip (SC-ONBOARD-09) |
| Complete vs Repeat | While `!gameOnboarding.isFullyComplete`: show **«Завершить обучение»** (`lobby-onboarding-complete`) instead of Repeat — finishes **both** lobby + game catalogs without tours (SC-ONBOARD-23/24). When game catalog fully done: Repeat → `lobbyOnboarding.reset` + `gameOnboarding.clear` + reopen welcome (SC-ONBOARD-06/25) |
| People gate | While `!gameOnboarding.isFullyComplete`: block **people** multi create (`opponentMode==='people'` ∧ `maxSeats≥2`) and **any** listed-room join; show persistent people-only dialog (`lobby-training-people-only` — SC-LOBBY-60…61). Solo (`maxSeats===1`) and AI create remain allowed (SC-LOBBY-62/63) |
| Catalog IDs | Ordered: `createBtn` → `rooms` → `map` → `pack` → `seats` → `opponent` → `taskSets` |
| Create chain | After `rooms` done → waiting-for-create (not full complete). On create open: one drive for remaining `map`→`pack` intros (lock until both advanced; **Назад** on pack); unlock; selection + **500ms** + wait target mounted (pack: `!packDetailLoading`) → one drive remaining `seats`→`opponent` and/or `taskSets` alone by **first selection** (separate map/pack epochs; SC-ONBOARD-13…16). Driver API only `start`/`refresh`/`clear` — multi-step via step hooks `onNextClick`/`onPrevClick`/`onCloseClick`/`onHighlighted` (`moveNext`/`movePrevious`/`destroy`); «pause» = segment end + session gate |
| Готово vs Далее | **Готово** only when shown hint is last remaining in **full** catalog; segment-terminal but more catalog left → primary = **Далее** (SC-ONBOARD-11/18) |
| Anchors | Remounting registration hosts (`lobby-onboarding-step-host` × remaining segment ids) with `target: () => document.querySelector(...)` — surface `lobby-create-open` / `lobby-available-games`; create full-width `.lobby-onboarding-highlight` wrappers bearing `lobby-create-map` / `lobby-create-pack` / `lobby-create-max-seats` / `lobby-create-opponent-mode` / `lobby-create-task-sets` (do **not** put `v-driver-step` on the create button / rooms wrapper) |
| Segment Next/Prev | Mid-segment **Далее** → `markHintDone(current)` + `moveNext()` (keep `activeHintId`; no `continueAfterHint`). **Назад** → `movePrevious()` only (do not remove from `doneHints`). Close / last-segment Next / Done → `markHintDone` + `clearActiveHintId` + `destroy` → watch `continueAfterHint` for **segment end** only |
| Store (lobby) | `src/stores/lobbyOnboarding.ts` — `doneHints`, `isFullyComplete` (+ alias `lobbyCompleted`), session `activeHintId` / `tourStarted`, `markHintDone` (**does not** clear `activeHintId` — mid-segment Next) / `markCompleted` / `setActiveHintId` / `clearActiveHintId` / `markTourStarted` / `reset` / `onTourDestroyed` (mark + clear); key `ht-lobby-onboarding` JSON `{ doneHints }` (migrate legacy `{ completed: true }` / `'1'` → all catalog ids; `'0'` / incomplete → `[]`) |
| Store (game) | `src/stores/gameOnboarding.ts` — device `doneBundles` under `ht-game-onboarding`; lobby Complete / Already know / Repeat couple both stores — details in `work-with-pages/game-onboarding.md` |
| Boot | `src/boot/driver.ts` — `Vue3DriverPlugin` from `@gfmois/vue3-driver` + `driver.js/dist/driver.css`; `defaultScope: 'lobby'`; RU chrome `nextBtnText`/`prevBtnText`/`doneBtnText` via `$t` + static fallbacks Далее/Назад/Готово (SC-ONBOARD-11); `onDestroyed` routes by `getActiveDriverScope()` (`lobby` → lobby store; `game` → game store — design D2); Lobby sets `setActiveDriverScope('lobby')` before `start('lobby')`; boot `i18n` before `driver` |
| Deps | Install/import **`@gfmois/vue3-driver`** + peer `driver.js` — never bare `vue3-driver` / `from 'vue3-driver'` / `drive()` (upstream README is wrong) |
| Dark popover | `body.body--dark .driver-popover` (+ title/description/footer-btn/close/arrow) in `src/css/app.scss` — light stays stock `driver.css` (SC-ONBOARD-12) |
| i18n | `lobby.onboarding.*` incl. `next`/`prev`/`done` / `complete` / `trainingPeopleOnlyBody`/`Ok` + create `mapHint`…`taskSetsHint` — see `work-with-localization` |

## Do / Don't

| Do | Don't |
|----|--------|
| Welcome only when lobby `doneHints` empty; Explain → surface `start('lobby')` after paint; Already know / Complete → **both** catalogs done; explicit dismiss → `markHintDone` current only; abort leave/Cancel → clear `activeHintId` first (form `:disable`, cancel stays on); Repeat only when game catalog complete → reset **both** + reopen | Auto-show welcome when partial or fully complete; treat dismiss/abort as full complete; dismiss welcome via Esc/overlay/X; bare `vue3-driver`; sync progress to server; shared selection epoch that cancels the other create branch; show Repeat while game training incomplete |
| Gate people multi create + join while game training incomplete; allow solo/AI create | Block solo/AI; invent server-side training gate for listing |
| Keep stable `lobby-available-games` host for empty/loading/grid; wait create targets mounted before selection-triggered hints | Highlight only the rooms grid; drop wrapper when empty; start create chain before modal open / before pickers ready |
| Wire RU chrome via Driver config + i18n (+ static Далее/Назад/Готово fallbacks); segment-terminal Далее when catalog incomplete; dark popover only under `body.body--dark`; set `activeDriverScope` before lobby `start` | Leave EN Next/Previous/Done; show Готово before last remaining catalog hint; restyle light stock popover; JS theme class on each `start`; assume boot `onDestroyed` is lobby-only |
| Persist only device `{ doneHints }` under `ht-lobby-onboarding` (+ game `{ doneBundles }` separately) | Binary `{ completed }` as sole model (legacy migrate only); HTTP / account sync; pinia-plugin-persistedstate for these keys |

## Vitest

- Store: `src/stores/__tests__/lobbyOnboarding*.test.ts` — empty/`doneHints` migrate / `markHintDone` ≠ full complete / abort clears `activeHintId` before `onTourDestroyed` / SC-ONBOARD-09.
- LobbyPage: `src/pages/__tests__/LobbyOnboarding.test.ts` — mock
  `@gfmois/vue3-driver` / `useDriver` in `test/setup.ts` (do **not** drive real
  Driver.js in jsdom); stub `v-driver-step`; `localStorage.clear()` in
  `beforeEach` (SC-ONBOARD-01…08/13…25); welcome journey body / RU chrome /
  catalog-last Готово / dark popover (SC-ONBOARD-10/11/12); create-hint copy
  SC-ONBOARD-20; Already know / Complete / Repeat couple game catalog
  (SC-ONBOARD-22…25).
- People gate: `src/pages/__tests__/LobbyCreateWire.test.ts` SC-LOBBY-60…63
  (seed incomplete `ht-game-onboarding` when asserting gate).
- Details: `client-work-with-test` topics `stores.md` + `plugins.md`.

## Related

- Core lobby list/create: [SKILL.md](SKILL.md)
- Game training bundles: `work-with-pages/game-onboarding.md`
- Store ownership pointer: `work-with-stores` (`lobbyOnboarding` + `gameOnboarding`)
- i18n keys: `work-with-localization` (`lobby.onboarding.*`)
