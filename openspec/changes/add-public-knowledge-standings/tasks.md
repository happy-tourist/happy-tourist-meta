## 1. Server — public knowledge schema + sync

- [x] 1.1 Перед работой: skills `server-work-with-schema`, `work-with-messages`, `work-with-game`, `server-work-with-test`; `design.md` D1/D2/D3; delta `specs/game/move/spec.md` (SC-MOVE-116/130–134); `MyRoomState.ts` Piece/Seat; knowledge helpers in `MyRoom.ts`
- [x] 1.2 Добавить public `Piece.knowledge` (`uint8`), `Seat.deliveredKnowledge` (`uint16`), `Seat.deliveredAt` (`number` Unix ms); зеркалить Map **и** schema при seed / grant / transfer / cut burn (включая `setKnowledgeForTests` / seed helpers — dual-write); `deliveredAt` только при росте delivered (`Date.now` / injectable `nowMs`), иначе 0 на seed; private `knowledge` — outcome (+ optional owner write-through); mocha SC-MOVE-116/130/131
- [x] 1.3 Вынести/покрыть pure ordering helper (delivered desc → deliveredAt asc → seats Map/join order) тестами SC-MOVE-132/133/134; `npm test` в `happy-tourist-server`
- [x] 1.4 Обновить meta server skills под D1: `work-with-schema` (разрешить public carried/delivered/`deliveredAt` на schema; private message — outcome ± write-through), `work-with-game` (убрать anti-goal «public knowledge fields»), blurbs в `work-with-messages` / `server-work-with-test` — чтобы apply не конфликтовал со skills

## 2. Server — finish/cut сохраняют публичные totals

- [x] 2.1 Перед работой: `design.md` D6; main SC-FINISH-30 (transfer economy) + delta `specs/game/finish/spec.md` SC-FINISH-32/40/41; пути `transferPieceKnowledgeOnFinish` / penultimate cut
- [x] 2.2 Убедиться что full finish и cut пишут/оставляют public delivered (burn только carried; `deliveredAt` не трогать при burn) и не ломают gate `finishPlace=1` — mocha SC-FINISH-32 + публичные поля после cut; `npm test`

## 3. Client — store mirrors public scores

- [x] 3.1 Перед работой: skills `work-with-stores`, `colyseus-client`, `client-work-with-test`; `design.md` D2/D7; delta move/presence; `stores/game.ts` knowledge fields
- [x] 3.2 Маппить schema `knowledge` / `deliveredKnowledge` / `deliveredAt` в Pinia; getter порядка standings (D2); private message — `outcome` (scores из schema); vitest SC-MOVE-130–134 (+ store mapping); `npm test` в `happy-tourist.github.io`
- [x] 3.3 Обновить meta client skills под D1/D4–D7: `work-with-game-board` (+ `knowledge.md`), `work-with-styles/board.md`, `work-with-pages/game-page.md`, `colyseus-client` (+ `game-messages.md`), `work-with-stores/game.md` — public carried TL + strip TR; delivered на всех аватарах; standings header/modal; schema authoritative; private `knowledge` = outcome ± write-through; **не** возвращать numeric `finishPlace` badges на presence

## 4. Client — board TL + strip TR + avatars

- [x] 4.1 Перед работой: skills `work-with-game-board`, `work-with-styles`, `client-work-with-test`; delta `game/presence` SC-PRESENCE-50/52/70/71, `game/board` SC-BOARD-85/95; `GamePage.vue` piece/strip/presence chrome
- [x] 4.2 Публичный yellow carried badge TL на всех board pieces; own strip TR сохранить; delivered + lightbulb на всех presence avatars; vitest SC-PRESENCE-70/71 / SC-BOARD-95; `npm test`

## 5. Client — header standings + modal table

- [x] 5.1 Перед работой: skills `work-with-pages`, `work-with-localization`, `client-work-with-test`; `design.md` D5/D6; delta presence SC-PRESENCE-72–74, finish SC-FINISH-31/34/40/41; header chrome + knowledge modal
- [x] 5.2 Кнопка Material `list` в App header при `maxSeats ≥ 2` (скрыть при 1; aria `game.standingsOpenAria`); shared table (place + tourist avatar/`presenceAi` + delivered/lightbulb); встроить в knowledge modal только при `maxSeats ≥ 2` с provisional/final i18n (`game.knowledgeStandingsProvisional` / final без «пока»; live bind); solo modal без таблицы; vitest SC-PRESENCE-72/73/74 + SC-FINISH-33/40/41; `npm run lint` && `npm run typecheck` && `npm test`

## 6. Client — copy «очков знаний» + header list beside status

- [x] 6.1 Перед работой: skills `work-with-localization`, `work-with-pages` (+ shell/header), `client-work-with-test`; `design.md` D5/D6; delta `game/finish` SC-FINISH-42, `game/presence` SC-PRESENCE-75; текущие i18n keys `knowledgeDeliveredModal*` / `knowledgeStandings*`
- [x] 6.2 Заменить во всех delivered-копиях «… знаний» → «… очков знаний» (`knowledgeDeliveredModal`, `knowledgeDeliveredModalCut`, `knowledgeStandingsProvisional`, `knowledgeStandingsFinal`); обновить примеры в meta `work-with-localization`; vitest SC-FINISH-42
- [x] 6.3 Перенести `header-standings` в центрированную группу сразу справа от `game-status` (не в trailing theme/leave); vitest SC-PRESENCE-75; `npm test` в client

## 7. Server — Easy tie-break prefer task

- [x] 7.1 Перед работой: skills `work-with-game`, `server-work-with-test`; `design.md` D8; delta `specs/game/ai/spec.md` SC-AI-16 / SC-AI-04; `src/game/botEasy.ts` `pickCenterApproachMove`
- [x] 7.2 В `pickCenterApproachMove` среди equal-best center reductions предпочитать still-present task (`isTask` ∧ ¬removed); иначе uniform; mocha SC-AI-16; `npm test` в `happy-tourist-server`

## 8. Client — preload static Game images

- [x] 8.1 Перед работой: skills `work-with-game-board`, `client-work-with-structure`, `client-work-with-test`; `design.md` D9; delta `game/board` SC-BOARD-96; `GamePage.vue` imports + `lib/tileSkins.ts`
- [x] 8.2 На mount Game decode tourists 1…4, tile skins, grille, catapult + broken, board icons return/flag/focus/rescue/say (`Image` + `decode`, ошибки глотать); vitest SC-BOARD-96; `npm run lint` && `npm run typecheck` && `npm test` в client

## 9. Server — all-jail skip gated on legal return

- [x] 9.1 Перед работой: skills `work-with-game`, `work-with-messages`, `server-work-with-test`; `design.md` D10; delta `specs/game/move` SC-MOVE-119/124/126/127 и `specs/game/ai` SC-AI-12/17; `MyRoom.ts` `onBecomeCurrent` / all-jail; `touristMove.hasLegalReturn`
- [x] 9.2 В become-current all-jail skip: пропускать ход только если all unfinished trapped **и** `!hasLegalReturn`; при legal return — держать ход, не слать `allJailSkip`, дать bot/human return; land-settle после trapping land по-прежнему advance; mocha SC-MOVE-126/127 (+ обновить SC-MOVE-124 setup без return); интеграция SC-AI-17 (bot stuck+return); обновить blurbs skills `work-with-game` / `work-with-messages` / `server-work-with-test` под D10; `npm test` в `happy-tourist-server`

## 10. Client — clear board-action spent on re-armed turnUntil

- [x] 10.1 Перед работой: skills `colyseus-client` (+ `game-messages.md`), `work-with-pages` / game-page, `client-work-with-test`; `design.md` D11; delta `specs/game/move` SC-MOVE-110/128; `GamePage.vue` `boardActionSpent` / `isMyTurn` / `turnUntil`
- [x] 10.2 Сбрасывать local spent (+ return-mode) при смене синхронизированного `turnUntil` пока local seat current; сохранить clear при `isMyTurn → false` и spent на время того же deadline (SC-MOVE-110); blurb в `colyseus-client/game-messages.md`; vitest SC-MOVE-128; `npm run lint` && `npm run typecheck` && `npm test` в `happy-tourist.github.io`
