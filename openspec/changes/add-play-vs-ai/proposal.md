## Why

Игроки хотят начать партию сразу, без ожидания живых соперников в лобби. Нужен режим «против AI»: один человек и остальные места за столом заполняются компьютерными соперниками. После первой поставки Easy-бот выглядел бесцельным (одна фишка в центр и обратно; ответ в окне задания не собирался на виду) — политика хода и peek должны ощущаться как стремление провести **всех** туристов к центру и как человеческий разбор задания.

## What Changes

- В окне создания игры — выбор соперников: живые люди или AI (радио с иконками); create option `opponentMode: 'people'|'ai'` (omit → people); при `maxSeats=1` сервер coerce в effective people/solo (без ботов / unlist / AI join-deny).
- В **effective AI** (`ai` ∧ `maxSeats≥2`) сервер сразу заполняет свободные места ботами (`Seat.isBot`); партия стартует как полный стол; `setPrivate` — комната не в live-листинг; чужой join — hard deny (не spectator).
- Боты: free rescue когда легален; ход — к центру свободными туристами (каждый ход случайный свободный); return только когда ходить больше некем (все незавершённые в тюрьме), с предпочтением клетки задания; задания всегда верно, карточки в peek **по одной** с human-like задержками, затем delayed submit; в presence все боты — «AI».
- Уход единственного человека из effective-AI комнаты (любая фаза) сразу dispose — боты комнату не держат.

## Scope

**Пакеты:** client (Lobby create UX, Game presence/имена; peek UI уже показывает synced placements — без нового chrome) и server (room `tourist`, seats, start, bot turn/peek orchestration, lobby metadata visibility).

**Capability ID:**

- `game/ai` (новый) — режим против AI, bot seats, политика Easy (центр / multi-piece / return-gate), задержки, place-by-place always-correct peek
- `lobby/rooms` — create opponent-mode; AI-комнаты не в listing
- `game/start` — заполнение ботами → full table → countdown
- `game/presence` — отображение имени «AI» для bot seats
- `game/leave` — dispose AI-комнаты при уходе человека
- `game/pieces` — bot seats в ёмкости maxSeats; без human/spectator join в AI-режиме

**Контракт:** room name `tourist`; create `opponentMode`; synced `Seat.isBot` + existing peek placements session; JWT `onAuth` для человека без изменений; боты — synthetic seats (не отдельные клиенты); HTTP/БД под ботов нет.

## Out of scope

- Отдельные процессы / `@colyseus/loadtest` как прод-боты
- Несколько уровней сложности (Hard) и полный оптимальный solver
- Смешанный стол «люди + AI» в одной комнате
- Разные отображаемые имена у ботов («AI 2»…)
- Изменение правил знаний / cut / turn economy для людей
- Новый HTTP API / БД под ботов
- Отдельный peek UI / auto-submit controls для человека в AI-комнате (человек остаётся non-owner; видит synced placements)

## Capabilities

### New Capabilities

- `game/ai`: создание и жизненный цикл партии против AI; synthetic bot seats; Easy-политика «всех к центру»; human-like задержки; place-by-place корректное авто-решение заданий ботом

### Modified Capabilities

- `lobby/rooms`: radio люди/AI; create `opponentMode`; maxSeats=1 coerce people; effective-AI unlist (`setPrivate`)
- `game/start`: после seat человека в effective AI боты добивают maxSeats → countdown; ready не нужен
- `game/presence`: `isBot` → подпись «AI»
- `game/leave`: уход человека из effective AI (любая фаза) → немедленный dispose
- `game/pieces`: bot seats + `isBot`; hard deny чужой join/spectator в effective AI

## Impact

- Client: Lobby create radio после maxSeats (`person`/`smart_toy`, default people) + i18n; `createGame({ opponentMode })`; Game presence caption «AI» под аватаром bot seats (`isBot`); peek non-owner уже зеркалит placements
- Server: room `tourist` create/join/listing/seating/start/leave + bot controller (center-race heuristics, gated return, incremental peek placements)
- Без новых npm-зависимостей и без внешних AI-сервисов

## References

- Explore-решения (серверные seats, unlist, no spectators, dispose on leave, имя «AI»; политика центра / random free piece / return-only-when-stuck / peek place-by-place)
- `docs/projects-map.md`; sibling `AGENTS.md` (client / server)
- Main specs: `openspec/specs/lobby/rooms`, `game/start`, `game/move`, `game/presence`, `game/leave`, `game/pieces`, `game/finish` (cut / knowledge — поведение людей без изменения правил)
