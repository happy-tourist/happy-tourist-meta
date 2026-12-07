## Context

См. `proposal.md` — Why. Сейчас `tourist` умеет соло (`maxSeats=1`) и multi с людьми; seats ключуются `client.sessionId`; listing через Colyseus Lobby + metadata; ход/peek авторитетны в `MyRoom` (`resolveOpenPeek`, `touristMove.ts`). Отдельных ботов нет в people-режиме. Effective-AI seats / Easy v1 controller уже в sibling server (`botEasy.ts`); эта ревизия меняет **политику хода и peek-сбор**, не каркас seats.

## Goals / Non-Goals

**Goals:**

- Create: opponent mode people|AI; AI → synthetic bot seats; unlist; no extra human join/spectator
- Easy bot controller на сервере: delays + always-correct peek **с видимым place-by-place** + политика «провести всех туристов к центру»
- Presence: bot label «AI»; leave human → dispose

**Non-Goals:**

- loadtest/отдельный бот-процесс; Hard AI; смешение людей и AI за одним столом; разные имена ботов
- Новый peek chrome для человека (остаётся non-owner; видит synced `peekPlacements`)

## Decisions

### D1 — Bot seats внутри комнаты (не отдельный Client)

**Выбор:** synthetic seat keys (`bot:1`…) + room-private `BotController`; **без** JWT/`Client` для ботов.

**Apply path (обязательно):** сегодня `handleMove` / `handleRescue` / `handleReturnFromFinish` / peek resolve завязаны на `client.sessionId`. При apply — вынести авторитетные мутации в **sessionId-scoped** internal helpers (`applyMove(sessionId, …)` и аналоги); human `onMessage` только парсит payload и вызывает helper; `BotController` вызывает **те же** helpers по ключу `bot:N`. Не эмулировать fake `Client`. Ключи `bot:N` участвуют в `turnOrder` / `currentTurnSessionId` как строки (как human sessionId). `this.clients.get(botKey)` для private `knowledge` — no-op (норма: боту WS не нужен; room-private `knowledge` map всё равно ведётся для эвристик).

**Spawn:** `spawnBotSeats()` выдаёт каждому боту уникальный `touristId` из того же пула `1…4`, что и `onJoin` человека (`pickUniform` по свободным id); `connected: true`, `isBot: true`, `ready` не требуется; pieces — как у людей, deferred до `enterPlaying`.

**Альтернатива:** `@colyseus/loadtest` / sidecar клиенты — отвергнуто (auth, ops, spawn на create).

### D2 — Create option `opponentMode: 'people' | 'ai'`

**Client:** В create modal — двухкнопочный opponent-mode radio **сразу после** блока maxSeats (секция видна вместе с maxSeats, т.е. после выбора карты; врезка: `LobbyPage` `q-card-section` после `lobby-create-max-seats`). Иконки Quasar Material (уже в бандле `material-icons`): `person` (люди) и `smart_toy` (AI). i18n: `lobby.opponentMode` (заголовок секции), `lobby.opponentPeople`, `lobby.opponentAi` (копия опций; product sense «Люди» / «AI»). Default при открытии модалки / `resetCreateForm`: `'people'`. Confirm всегда шлёт выбранный `opponentMode` в `createGame({ …, opponentMode })` — **клиент не coerce** при `maxSeats===1` (сервер сам). При `maxSeats===1` radio остаётся доступным.

**Server:** `onCreate` парсит `opponentMode` (`'ai'` только если явно передано; иначе `'people'`). **Effective AI** = `opponentMode === 'ai'` **и** `maxSeats ≥ 2`. При `maxSeats === 1` coerce → effective people/solo: без ботов, без `setPrivate`, без AI join-deny. После seat создателя в effective AI — `spawnBotSeats()` → `maybeStartCountdown()`.

### D3 — Unlist AI rooms

**Выбор:** `setPrivate(true)` на effective AI (Colyseus 0.18 `Room.setPrivate` есть). Metadata listing path для effective AI не нужен. Solo / people — listing как сейчас.

### D4 — Schema: `Seat.isBot`

Синхронизировать `isBot: boolean` на Seat (`true` у bot seats, `false` у человека). Client: зеркало `isBot` в `GameSeat`; на Game presence для seats с `isBot` — короткая текстовая подпись **под** аватаром туристика (тот же слот top-row / bottom HUD), i18n `game.presenceAi` → литерал `AI` (en-US каталог; RU copy тот же токен); chrome подписи — muted caption (`text-caption` / `.text-muted` аналог, без отдельного Visual Spec). Все боты — одна подпись, без суффиксов. Human seats **без** новой name-caption (как сейчас: только avatar + chrome). Отдельный synced `displayName` в этом change **не** добавляем. Open-on-land peek бота — **существующий** shared peek modal (`game/board`): все клиенты видят chrome и synced `peekPlacements`; правит только peek owner (`isPeekOwner`); человек в AI-комнате остаётся non-owner и **не** получает новый peek UI / auto-submit — сервер заполняет placements по одной и закрывает сессию после delayed submit.

### D5 — Join gate

В effective AI: новый `onJoin` другого клиента → throw / hard deny без seat и без spectator (не silent spectator path full people-стола). Reconnect создателя — существующий `onReconnect`.

### D6 — Dispose

Effective AI: keep-alive только пока есть ≥1 human seated (connected или в grace), **в любой фазе**. Permanent human leave / grace expiry → `disconnect()`/dispose даже если bots > 0 (override «dispose only when seats.size===0»). Боты не в grace и сами комнату не держат.

### D7 — Easy policy + delays (ревизия: center-race + visible peek)

Модуль `src/game/botEasy.ts` (pure scoring / piece pick / return pick) + orchestration в room (таймеры — `this.clock.setTimeout`, аналог trap pipeline / turn deadline; отмена в `onDispose` / human-gone dispose):

**Turn flow**

1. На `onBecomeCurrent` для bot seat — schedule bot act (не ждать human message).
2. Пока legal own rescue → **отдельный** move-delay sample → rescue via sessionId helper.
3. Затем board action (ещё один независимый move-delay) по политике ниже.

**Board policy (цель: провести всех туристов к центру)**

1. **Свободные** unfinished pieces = not `finished` и not `trapped`.
2. Если есть ≥1 свободная фишка: **каждый ход** выбрать среди них **равномерно случайно** одну; среди её легальных соседних ходов — шаг, **уменьшающий** Chebyshev до ближайшей center-клетки (tie → любой из лучших). Не ценить farm заданий и не ценить return, пока есть свободные.
3. **Return-from-finish** разрешён **только** когда нет легального move ни у одной unfinished (типично: все unfinished `trapped`) **и** есть ≥1 finished piece с легальной ring-клеткой. Иначе return запрещён (анти пинг-понг «в центр и обратно»).
4. Цель return: предпочесть легальную **task**-клетку (ещё не removed); иначе легальную клетку с **минимальной** Chebyshev-дистанцией до ближайшей remaining task; tie → любой из лучших.
5. Bots не кооперируют как команда; Hard / полный search не требуется. Cut/knowledge farming **не** ведущие эвристики в этой ревизии (пустое прибытие в центр допустимо).

**Peek flow (видимый сбор ответа)**

1. Open peek для bot session → **не** сразу dump всех placements + submit.
2. Для каждого слота в правильном порядке: независимый sample из `MOVE_DELAY_MS` → append одну correct placement в synced `peekPlacements` (тот же state, что видит non-owner).
3. После последней карточки → ещё один delay sample из `MOVE_DELAY_MS` (human-like «смотрит и жмёт») → `resolveOpenPeek(true)` / `applyPeekSubmit` correct-path.
4. Always-correct; incorrect Easy policy запрещён.

Delay array (random pick per wait — board actions, each peek place, final peek submit):

```text
MOVE_DELAY_MS = [600, 900, 1100, 1400]
```

Полная bot-peek последовательность (N place-delays + submit-delay) длиннее одного board-move wait. Отдельный `ANSWER_DELAY_MS` в этой ревизии **не** обязателен для pacing (можно оставить константу unused / удалить при apply, если тесты больше не ссылаются).

Один уровень Easy; усложнение — later.

### D8 — Точки врезки (файлы)

**Server** (`../happy-tourist-server/`):

- `src/rooms/schema/MyRoomState.ts` — `Seat.isBot`
- `src/rooms/MyRoom.ts` — create option, private, spawn bots, join deny, dispose-on-human-gone, schedule bot acts on turn / peek (incremental placements)
- `src/game/botEasy.ts` — pure heuristics (center-race, random free piece, gated return + task-prefer)
- `test/MyRoom.test.ts` (+ unit `botEasy`) — SC-AI / SC-START-20 / SC-PIECE-60 / SC-LEAVE-20…

**Client** (`../happy-tourist.github.io/`):

- Lobby create UI + i18n (opponent mode radio)
- `stores/game` — `createGame` передаёт `opponentMode`; mirror `isBot`
- Game presence — label AI для bot seats
- Peek: existing non-owner mirror of `peekPlacements` (без нового UI); Vitest только если gap vs SC-AI-05 observability
- Vitest: LobbyCreateWire + presence/AI label

Чеклист реализации — `tasks.md`.

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| Easy «слабый» vs «неотличимо от человека» | Зафиксирован Easy center-race; later Hard; SC описывают legal/correct/center progress, не perfect play |
| Random piece каждый ход выглядит дёргано | Продуктовый выбор (D8 A explore); без sticky focus |
| Return на task далеко от jail | Продуктовый выбор (очки); rescue остаётся отдельным шагом когда легален |
| Synthetic sessionId ломает код, ждущий `Client` | Все bot-действия только через sessionId-internal helpers; тесты на turn/peek |
| Private room + joinById всё ещё возможен | Явный deny в onJoin для чужих |
| Incremental peek медленнее партии | Delays из MOVE set; cancel timers on dispose |

## Migration Plan

Обратная совместимость: отсутствие `opponentMode` = `people`. Старые клиенты без radio создают human-комнаты. Откат: не передавать mode / feature-flag не требуется. Ревизия heuristics — server-only для уже созданных AI-комнат после деплоя.

## Open Questions

Нет (explore закрыл: цель = всех к центру; random free piece per turn; return only when stuck; return prefer task else nearer-to-task; peek place-by-place + delayed submit на MOVE delays; тот же change).
