# Lobby onboarding overlay (`lobby/onboarding`)

Read with [SKILL.md](SKILL.md) when changing the Lobby first-visit welcome /
Driver tour / device completion flag. Create/join/listing contract stays
`lobby/rooms` — this overlay is **client-only** (no server sync).

Guest and registered share the same incomplete gate (SC-ONBOARD-08).

## Contract

| Piece | Contract |
|-------|----------|
| Welcome | Persistent `q-dialog` — only «Объяснить правила» / «Уже умею играть»; no Esc/overlay/X dismiss (SC-ONBOARD-01) |
| Explain | Close dialog → `markTourStarted()` → `useDriver().start('lobby')` after `nextTick`/`rAF` — create hint then available-games (SC-ONBOARD-02) |
| Already know | `markCompleted()`; **no** tour (SC-ONBOARD-03) |
| Tour dismiss | Any finish/close/abort → `markCompleted()` via boot `onDestroyed` → `onTourDestroyed` (SC-ONBOARD-04) |
| Mid-tour leave | LobbyPage `onUnmounted`: if `tourStarted` → `onTourDestroyed()` (vue3-driver may not fire `onDestroyed` on route change) |
| Completed | No auto welcome / auto tour (SC-ONBOARD-05); revisit same browser profile keeps skip (SC-ONBOARD-09) |
| Repeat | Always next to «Привет, …» → `reset` + reopen welcome (SC-ONBOARD-06) |
| Anchors | Create: `v-driver-step` `index: 0` + `target: '[data-test-id=lobby-create-open]'`; list: wrapper `data-test-id="lobby-available-games"` around heading **and** loading/empty/grid, `index: 1` (SC-ONBOARD-07) |
| Store | `src/stores/lobbyOnboarding.ts` — `lobbyCompleted`, session `tourStarted`, `markCompleted` / `markTourStarted` / `reset` / `onTourDestroyed`; key `ht-lobby-onboarding` JSON `{ completed }` (also read legacy `'1'`/`'0'`) |
| Boot | `src/boot/driver.ts` — `Vue3DriverPlugin` from `@gfmois/vue3-driver` + `driver.js/dist/driver.css`; `defaultScope: 'lobby'`; RU chrome `nextBtnText`/`prevBtnText`/`doneBtnText` via `$t` + static fallbacks Далее/Назад/Готово (SC-ONBOARD-11); `onDestroyed` → store; boot `i18n` before `driver` |
| Deps | Install/import **`@gfmois/vue3-driver`** + peer `driver.js` — never bare `vue3-driver` / `from 'vue3-driver'` / `drive()` (upstream README is wrong) |
| Dark popover | `body.body--dark .driver-popover` (+ title/description/footer-btn/close/arrow) in `src/css/app.scss` — light stays stock `driver.css` (SC-ONBOARD-12) |
| i18n | `lobby.onboarding.*` incl. `next`/`prev`/`done` — see `work-with-localization` |

## Do / Don't

| Do | Don't |
|----|--------|
| Welcome = persistent Quasar dialog (two actions only); Explain → `start('lobby')` after paint; Already know / any tour dismiss → `markCompleted`; Repeat → `reset` + reopen | Auto-show welcome when completed; dismiss via Esc/overlay/X; bare `vue3-driver`; sync completion to server |
| Keep stable `lobby-available-games` host for empty/loading/grid | Highlight only the rooms grid; drop wrapper when empty; start tour before steps register |
| Wire RU chrome via Driver config + i18n (+ static Далее/Назад/Готово fallbacks); dark popover only under `body.body--dark` | Leave EN Next/Previous/Done; restyle light stock popover; JS theme class on each `start` |
| Persist only device `ht-lobby-onboarding` | HTTP / account sync; pinia-plugin-persistedstate for this flag |

## Vitest

- Store: `src/stores/__tests__/lobbyOnboarding*.test.ts` (SC-ONBOARD-09).
- LobbyPage: `src/pages/__tests__/LobbyOnboarding.test.ts` — mock
  `@gfmois/vue3-driver` / `useDriver` in `test/setup.ts` (do **not** drive real
  Driver.js in jsdom); stub `v-driver-step`; `localStorage.clear()` in
  `beforeEach` (SC-ONBOARD-01…08); welcome journey body / RU chrome wiring /
  `app.scss` dark popover contract (SC-ONBOARD-10/11/12).
- Details: `client-work-with-test` topics `stores.md` + `plugins.md`.

## Related

- Core lobby list/create: [SKILL.md](SKILL.md)
- Store ownership pointer: `work-with-stores` (`lobbyOnboarding`)
- i18n keys: `work-with-localization` (`lobby.onboarding.*`)
