## 1. Server — peek strip + pool order

- [x] 1.1 Перед работой: skills `server-work-with-schema`, `work-with-messages`, `work-with-game`, `server-work-with-test`; `design.md` D1–D3/D5; delta `specs/game/board` SC-BOARD-89…94 и `specs/game/ai` SC-AI-05/15; текущие `MyRoomState` / `syncPeekSessionFromOpen` / `applyPeekPlace` / bot peek.
- [x] 1.2 Добавить synced `peekPoolOrder: t.array("string")` в `MyRoomState`; в `syncPeekSessionFromOpen` (до `broadcastPeekOpen`) очищать `peekPlacements` (length 0) и заполнять `peekPoolOrder` ids из `answerCards` через `shuffleArray` + `trapRng`; чистить order в `clearPeekSession` — mocha SC-BOARD-89/92/93.
- [x] 1.3 Обновить `applyPeekPlace` по D2: append (нет `slotIndex` или `slotIndex === length` → `push`); remove (`null`/`""` + `splice` в `[0, length)`); mid-overwrite / out-of-range / unknown id / empty без индекса → no-op; после мутации broadcast с фактическим `slotIndex`; match wrong length/order без смены смысла — mocha SC-BOARD-90/94 + SC-BOARD-43/44.
- [x] 1.4 Перевести bot peek на successive append с пустого старта (тот же `applyPeekPlace`, без fallback direct write) + delayed submit — mocha SC-AI-05/07/15.
- [x] 1.5 В `happy-tourist-server`: `npm test` (затронутые peek/bot) и `npm run build` — зелёные.

## 2. Client — peek strip UX + pool order

- [x] 2.1 Перед работой: skills `work-with-pages`, `work-with-rooms` / `colyseus-client`, `work-with-styles`, `client-work-with-test`; `design.md` D4; delta board SC-BOARD-46/49/53/89…91; `GamePage` peek + `stores/game.ts`.
- [x] 2.2 Store/UI wiring (design D4): зеркалить schema `peekPoolOrder` → `openPeek.poolOrder` (+ dense `placements`, без mid-gap `""`); рендер пула только по `poolOrder` (без fallback на pack order); клик pool → `peekPlace` `{ answerCardId }` без `slotIndex`; клик strip → remove `{ slotIndex, answerCardId: '' }`; убрать `firstEmptyPeekSlot`; `canSubmitPeek` при length ≥ 1; обновить `_onPeekPlaceMessage` на dense append/`splice` (или schema-only mirror — D4) — vitest SC-BOARD-49/53/90/92.
- [x] 2.3 UI ленты: убрать N empty dashed frames; empty min-height ≈ одной portrait entry; `.peek-slots` → `flex-wrap: nowrap` + `overflow-x: auto` + entries `flex-shrink: 0` (как PackTaskTile); scroll last entry into view after append; filled mini-card chrome — vitest/DOM SC-BOARD-89/91 (и регресс header/pool grid SC-BOARD-50/52 где задето).
- [x] 2.4 В `happy-tourist.github.io`: `npm test` (peek-related) + `npm run lint` + `npm run typecheck` — зелёные.

## 3. Meta / skills hygiene (после runtime или вместе с check-changes)

- [x] 3.1 При sync / follow-up: main `content/packs` получает delta (compose keep fixed dashed; filled ↔ SC-BOARD-89; без cite SC-BOARD-51) — без смены CMS UX.
- [x] 3.2 Обновить client skill `work-with-game-board/peek.md` (strip + `peekPoolOrder` + submit ≥1; SC-BOARD-51 retired) и server `work-with-schema` (`peekPoolOrder` рядом с `peekPlacements`) — или закрыть через `check-changes` после apply.
