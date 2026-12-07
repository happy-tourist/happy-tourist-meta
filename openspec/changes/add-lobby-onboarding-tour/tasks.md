## 0. Server — none

- Нет server-задач и нет правок `happy-tourist-server`: room messages / HTTP / schema / DB / auth API без изменений; LobbyRoom / `tourist` listing / create-join `lobby/rooms` as-is; флаг онбординга только device `localStorage` ключ `ht-lobby-onboarding` (SC-ONBOARD-09) — см. `design.md` «Server contract».

## 1. Client: deps + Driver boot

- [x] 1.1 Перед работой: `design.md` D1 + «Server contract» (client-only); `../happy-tourist.github.io/package.json`; `quasar.config.ts` `boot`; skills `work-with-env-deploy` (только если заденет config) / структура boot из `client-work-with-structure`
- [x] 1.2 В client установить `@gfmois/vue3-driver` и `driver.js` (не bare `vue3-driver`); зафиксировать в `package.json` / lockfile
- [x] 1.3 Добавить Quasar boot: `import { Vue3DriverPlugin } from '@gfmois/vue3-driver'` (не bare `vue3-driver`) + `import 'driver.js/dist/driver.css'` + `app.use(Vue3DriverPlugin, { defaultScope: 'lobby', … })`; зарегистрировать в `quasar.config.ts` `boot`; `npm run typecheck` проходит с новым boot

## 2. Client: onboarding store + localStorage

- [x] 2.1 Перед работой: `design.md` D4; `specs/lobby/onboarding` SC-ONBOARD-05/09; аналог persist в `src/boot/theme.ts` / `stores/theme.ts`; skill `work-with-stores`
- [x] 2.2 Добавить setup Pinia store `lobbyOnboarding`: read/write ключ `ht-lobby-onboarding`, `lobbyCompleted`, `markCompleted` / `reset`, session `tourStarted` (не ретраить `start`)
- [x] 2.3 Vitest на store: incomplete по умолчанию; `markCompleted` пишет localStorage; `reset` очищает; revisit читает completed (SC-ONBOARD-09); `npm test` на этот файл

## 3. Client: Lobby welcome + tour + repeat

- [x] 3.1 Перед работой: `design.md` D2/D3/D5; delta SC-ONBOARD-01…08; `LobbyPage.vue`; skills `work-with-lobby`, `work-with-localization`, `work-with-pages`
- [x] 3.2 Добавить i18n `lobby.onboarding.*` по таблице D5 (welcomeTitle/Body, explain, alreadyKnow, createHint, roomsHint, repeat) — RU в `en-US` catalog
- [x] 3.3 На Lobby: persistent welcome dialog (только две кнопки); «Объяснить правила» → `useDriver().start('lobby')` (после `nextTick`/`rAF`); «Уже умею играть» → `markCompleted`; `v-driver-step` на create (`scope: 'lobby'`, `index: 0`, `target` → DOM `data-test-id="lobby-create-open"`) и на wrapper `data-test-id="lobby-available-games"` (`index: 1`, заголовок + loading/empty/grid); любое закрытие тура → `markCompleted` (`onDestroyed` / эквивалент); кнопка «Повторить обучение» всегда рядом с «Привет, …» → `reset` + снова dialog
- [x] 3.4 Vitest Lobby/onboarding UI (mock `useDriver`): SC-ONBOARD-01/02/03/04/05/06/07/08 — modal gate, explain вызывает start, already-know без start, dismiss → completed, completed без auto modal, repeat reopen, host `lobby-available-games` есть при empty; guest/registered gate одинаков
- [x] 3.5 В client: `npm test` (затронутые) + `npm run lint` + `npm run typecheck`

## 4. Meta — skills sync (после UI)

- [x] 4.1 Перед работой: delta `specs/lobby/onboarding` SC-ONBOARD-01…09; `design.md` D1–D5; текущие `.agents/skills/client/work-with-lobby/SKILL.md`, `work-with-localization/SKILL.md`, `client-work-with-test/SKILL.md` (+ `stores.md` при необходимости)
- [x] 4.2 Обновить `work-with-lobby`: Lobby onboarding overlay (`lobby/onboarding`) — persistent welcome fork, Driver tour create + `lobby-available-games` (loading/empty/grid), device `ht-lobby-onboarding`, «Повторить обучение»; без server sync; deps `@gfmois/vue3-driver` + `driver.js` (не bare `vue3-driver`); import from `@gfmois/vue3-driver`
- [x] 4.3 Кратко в `work-with-localization` / `client-work-with-test`: ключи `lobby.onboarding.*`; vitest store + LobbyPage (mock `useDriver`) SC-ONBOARD-01…09
