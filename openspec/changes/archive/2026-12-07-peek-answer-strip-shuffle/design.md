## Context

См. `proposal.md` — Why. Сейчас `syncPeekSessionFromOpen` сидирует `peekPlacements` длиной `task.slots.length` пустыми строками; клиент `GamePage` рисует N dashed-рамок; `peekPlace` пишет по `slotIndex`; пул = `state.answerCards` в порядке pack `position`; бот заполняет индексы 0…N−1. Спеки: `specs/game/board`, `specs/game/ai`. Чеклист apply — `tasks.md`.

## Goals / Non-Goals

**Goals:**

- Пустая стартовая лента + append / remove+collapse на сервере и в shared UI
- Per-open/reopen shuffle порядка пула, один на всех клиентов
- Submit ≥1; match exact sequence; бот append-by-append с того же helper path

**Non-Goals:**

- CMS compose / list tiles (`PackTaskComposeDialog`, author slots)
- Смена сетки пула 4×4; drag-reorder; clear-all; потолок длины ленты
- Новые npm-зависимости / внешние сервисы

## Decisions

### D1 — Стартовые placements: длина 0

**Выбор:** в `syncPeekSessionFromOpen` только `peekPlacements.clear()` без цикла N пустых. После open schema `peekPlacements` — **плотная** лента только filled ids (`""` mid-gap retired; length = число карточек в ленте). Match (`placementsMatchTask`) без изменений по смыслу: сравнение length + per-index с **упорядоченными** author-order `task.slots` (exact sequence; **не** сортировать ids перед сравнением).

**Альтернатива:** держать N скрытых слотов — отвергнуто (утечка длины / противоречит UX).

### D2 — Семантика `peekPlace`: append и splice-remove

**Выбор:** расширить существующее сообщение `peekPlace` (без нового message name):

| Intent | Payload | Server |
|--------|---------|--------|
| Append | `{ answerCardId: string }` **без** `slotIndex`, или `slotIndex === peekPlacements.length` | `push` известного id |
| Remove | `{ slotIndex: number, answerCardId: null \| "" }` | `splice(slotIndex, 1)` — правые сдвигаются |

Лента всегда плотная (без mid-gap `""`). **No-op** (без мутации schema / без обязательного UX-сигнала): неизвестный `answerCardId` на append; remove при `slotIndex` вне `[0, length)` (т.е. не `0…length-1`); append при `slotIndex` задан и `!== length`; overwrite mid — `0 ≤ slotIndex < length` **и** non-empty `answerCardId` (не remove); empty/`null` `answerCardId` без `slotIndex` или при `slotIndex === length` — не append и не leave-empty mid → no-op.

**Канон sync:** сервер мутирует schema `peekPlacements`; клиенты читают sync array как source of truth. Broadcast `peekPlace` — UX-сигнал: после успешного append/remove слать `sessionId` + **фактический** `slotIndex` (для append без клиентского индекса — индекс нового хвоста `length - 1` сразу после `push`) + `answerCardId` (для remove — `""`); либо snapshot `placements`. Schema остаётся истиной при late join / resync.

**Альтернатива:** отдельные `peekAppend` / `peekRemove` — лишний surface; отвергнуто для этого change.

### D3 — Общий порядок пула: session array, не мутация pack order вслепую

**Выбор:** добавить synced `peekPoolOrder: t.array("string")` (ids карточек) в `MyRoomState` рядом с `peekPlacements`. На каждый open/reopen **внутри** `syncPeekSessionFromOpen` (до `broadcastPeekOpen`): очистить и заполнить `peekPoolOrder` копией ids из synced `answerCards` (каждое `.id` ровно один раз), переставленных Fisher–Yates через существующий `shuffleArray` + `trapRng` (тот же RNG override для mocha / `setTrapRngForTests`). Клиент рендерит пул, итерируя `peekPoolOrder` и резолвя карточки из `answerCards` по id. `answerCards` остаются стабильным каталогом комнаты (pack position). На `clearPeekSession` — `peekPoolOrder.clear()` вместе с `peekPlacements`. Payload `peekOpen` MAY по-прежнему слать `placements: []`; порядок пула для mid-session join / reconnect — из schema, не обязан дублироваться в event.

**Альтернатива A:** shuffle in-place `answerCards` — проще schema, но смешивает каталог и session UX / late semantics.  
**Альтернатива B:** только в `peekOpen` payload без schema — хуже для mid-session join. Отвергнуты в пользу D3.

### D4 — Client UX ленты

**Точки:** `GamePage.vue` peek dialog; store `game.ts` (openPeek / placements / pool order mirror); стили peek strip (горизонтальный overflow-x, reserved min-height без dashed empty frames); i18n без новых обязательных строк, если хватает существующих.

**Store mirror**

- `openPeek.placements` — плотная лента ids (length 0 при open; без mid-gap `""`; comment OpenPeek: dense filled ids only).
- `openPeek.poolOrder: string[]` — зеркало schema `peekPoolOrder` на ту же сессию; при `openPeek = null` / `clearPeek` очищается вместе с placements.
- Пул в UI: итерировать `openPeek.poolOrder`, резолвить карточку из top-level `answerCards` по id. Если `peekActive` и `poolOrder` ещё пуст (гонка до sync) — **не** фолбэчить на pack/`answerCards` order (иначе короткий flash авторского порядка); показать пустой pool до прихода order.
- Канон denseness: `_mirrorRoomState` читает schema `peekPlacements` / `peekPoolOrder` как source of truth (late join / resync). Не восстанавливать mid-gap `""` при зеркалировании.

**Place / submit wire (клиент → сервер)**

- Append (клик pool chip, owner): `room.send('peekPlace', { answerCardId })` **без** `slotIndex` (канон FE; сервер push по D2). Не искать «first empty»; не слать mid-overwrite.
- Remove (клик strip entry, owner): `room.send('peekPlace', { slotIndex, answerCardId: '' })`.
- Store helper: `sendPeekPlace` — append-путь без обязательного `slotIndex` (payload omit или только `answerCardId`); remove-путь с `slotIndex` + empty id. Убрать `firstEmptyPeekSlot` / отказ при length 0.
- `canSubmitPeek` → peeker и `placements.length >= 1` (после D1/D2 дыр нет; проверка «все non-empty» избыточна, но безвредна).

**Receive path (`peekPlace` broadcast / UX)**

- Текущий `_onPeekPlaceMessage` (pad `while length ≤ slotIndex` + assign) **несовместим** с плотной лентой: после remove оставит mid-gap `""`, после append без клиентского pad — ок только если schema уже truth.
- Канон FE: при broadcast либо (A) применить densе-семантику D2 — append → `push` / ensure length и set хвост; remove (`answerCardId` empty) → `splice(slotIndex, 1)`; **не** pad пустыми; либо (B) игнорировать мутацию placements в handler и полагаться на ближайший `onStateChange` schema mirror. Default: **A**, если handler остаётся для мгновенного UX; иначе B + schema.
- Не использовать legacy pad+overwrite mid как модель после этого change.

**Strip chrome**

- Убрать N empty dashed frames (`SC-BOARD-51` retired).
- Пустая лента: зарезервировать **min-height ≈ одной** portrait strip-entry / `.peek-slot--portrait` (half-size band ≈ `aspect-ratio 156/206` × `--peek-tile-max-w`), без dashed/slot-count chrome.
- Overflow / row: аналог `PackTaskTile` slots — `display: flex; flex-wrap: nowrap; overflow-x: auto; overflow-y: hidden`; entries `flex-shrink: 0` (иначе wrap текущего `.peek-slots` ломает SC-BOARD-91).
- После успешного append (когда peeker видит новый хвост) — **прокрутить ленту так, чтобы последний entry был видим** (`scrollIntoView` / `scrollLeft`; FE default; spectators могут следовать sync без обязательного scroll-into-view).
- Filled entries: mini-card chrome + thin solid primary border (как нынешний filled slot); empty container — без dashed child frames.

CMS compose **не** трогаем.

### D5 — Bot peek

**Точки:** `MyRoom` bot peek scheduler (`runBotPeekSlot` / schedule). Старт с length 0; каждый шаг — append correct id через `applyPeekPlace` (тот же helper, что human: payload без mid-`slotIndex` overwrite, только append); после last → delay → `applyPeekSubmit`. Убрать запись в pre-seeded indices и fallback direct write/`broadcast` в обход helper — только push-семантика через `applyPeekPlace`.

### D6 — Тесты

- Server mocha: open empty strip; append/remove collapse; match wrong length; pool order shuffled + identical; reopen new order; bot SC-AI-05/15.  
- Client vitest: strip chrome / submit enable / pool order render (где уже есть peek harness).

## Risks / Trade-offs

- [Risk] Клиенты со старой логикой «first empty slot» / N frames → рассинхрон. → Mitigation: один deploy client+server; schema field + place semantics согласованы.  
- [Risk] Reshuffle на reopen даёт другой визуальный порядок при том же задании — ожидаемо по продукту.  
- [Risk] Очень длинная лента → горизонтальный скролл; wrong length всё равно fail — ок.  
- [Trade-off] Точечный `peekPlace` vs snapshot broadcast — schema array остаётся truth; UI упрощается.

## Migration Plan

1. Задеплоить server (пустое open + place splice/append + `peekPoolOrder`) и client одновременно.  
2. Rollback: revert оба siblings; CMS/data миграций нет.  
3. Существующие паки/задания без изменений (эталон по-прежнему ordered slots автора).

## Open Questions

(нет — продуктовые D* закрыты в explore.)

## Notes (meta hygiene)

- `content/packs` SC-PACK-237/238: **не** менять compose на strip; только снять зависимость от retired SC-BOARD-51 и явно развести authoring empty-dashed vs game SC-BOARD-89.
- Skills `peek.md` / `work-with-schema`: обновить после apply (tasks §3) — иначе agents ещё цитируют N empty dashed.
