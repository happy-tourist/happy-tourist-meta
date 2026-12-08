## 1. Server — training pause contract

- [x] 1.1 Перед работой: `design.md` (D3), delta `specs/game/move/spec.md` + `specs/game/ai/spec.md` (ADDED idle + **MODIFIED** Easy bot); skills `.agents/skills/server/work-with-messages`, `work-with-game`, `server-work-with-test`; `MyRoom` turn deadline + AI schedule.
- [x] 1.2 Добавить в room `tourist` `onMessage('trainingPause', { active })` (owner non-bot seat); freeze: store remaining deadline ms, park synced `turnUntil=0`, cancel via `turnTimerGeneration`; **hold paced trap pipeline** (cancel in-flight presentation timeout, keep `pipelineLand` + remaining ms; grille mark-at-reveal OK — SC-MOVE-144 / SC-BOARD-100); silent-reject board/peek while paused; clear on end/definitive leave (not mid-reconnect grace); боты `clearBotTimers` + re-schedule — код + mocha SC-MOVE-140…144, SC-AI-20.
- [x] 1.3 В `happy-tourist-server`: `npm test` (затронутые mocha) — зелёный.

## 2. Client — game onboarding store + i18n

- [x] 2.1 Перед работой: delta `specs/game/onboarding/spec.md` (каталог + copy), `design.md` D1/D7; skills `work-with-stores`, `work-with-localization`, `client-work-with-test`; аналог `stores/lobbyOnboarding.ts`.
- [x] 2.2 Store `gameOnboarding` (catalog bundles, `ht-game-onboarding` `{ doneBundles }`, markBundleDone / markAllDone / clear) + i18n `game.onboarding.*` дословно по spec + `lobby.onboarding.complete` / `trainingPeopleOnlyBody` / `trainingPeopleOnlyOk` — vitest SC-GAMEON-01.
- [x] 2.3 В `happy-tourist.github.io`: `npm test` на store — зелёный.

## 3. Client — Lobby Complete / Repeat / Already know + people gate

- [x] 3.1 Перед работой: delta `lobby/onboarding` (**MODIFIED** Already know / Repeat+Complete), `lobby/rooms`; `design.md` D4; skills `work-with-lobby`, `work-with-pages`; текущие Lobby onboarding handlers.
- [x] 3.2 Already know / Complete / Repeat связывают lobby+game catalogs; UI Complete (`lobby-onboarding-complete`) вместо Repeat при неполном game; модалка people create/join (`lobby-training-people-only`, copy «В режиме обучения…») — vitest SC-ONBOARD-22…25, SC-LOBBY-60…63.
- [x] 3.3 `npm test` на Lobby onboarding/rooms gate — зелёный.

## 4. Client — Driver game scope + Game bundles + catapult hold

- [x] 4.1 Перед работой: `design.md` D2/D3/D5/D6; delta `game/onboarding` + `game/board` (**MODIFIED** catapult presentation / SC-BOARD-100); skills `work-with-game-board`, `colyseus-client`, `client-work-with-test`; `boot/driver.ts`, `game.sendTrainingPause`, GamePage triggers (countdown→playing, legal moves, peek, grille, rescue, catapult, finish).
- [x] 4.2 Scope `game` в driver boot + session `activeDriverScope` для dual `onDestroyed` (plugin не даёт scope); `sendTrainingPause` start/end (+ abort/unmount); связки на GamePage; moves timer → own outer ring + **frozen ring** пока pause паркует `turnUntil`; correct/wrong → `game-status`; Back disabled на 1-м шаге; Готово = bundle done; mid-dismiss ≠ mark; catapult static→fling after; finish skips standings in solo — vitest SC-GAMEON-02…15, SC-BOARD-100 (по возможности unit/contract).
- [x] 4.3 `npm test` + `npm run lint` + `npm run typecheck` в client — зелёные.

## 5. Server verify after client message names freeze

- [x] 5.1 Перед работой: канон `trainingPause` `{ active: boolean }` уже в design/delta move/ai/onboarding; сверить client send с ним.
- [x] 5.2 Добить/подправить server tests под literal `trainingPause` + trap-pipeline hold; `npm test` + `npm run build` в server — зелёные.
