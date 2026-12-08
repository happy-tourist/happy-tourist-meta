## Why

После старта партии новый игрок не получает пошаговых подсказок по полю, ходу, заданию, ловушкам и финишу — обучение обрывается на Lobby. Нужна единая линия обучения на Game с паузой партии на время подсказки и ограничением «пока не обучен — только solo / с компьютером», без people-multi хаоса.

## What Changes

- Добавить игровой онбординг: контекстные связки подсказок на Game (intro после countdown, ходы, задание, ответ, correct/wrong, тюрьма, спасение, катапульта, финиш) с Driver Далее/Назад/Готово; тексты подсказок — по продуктовому канону из постановки (без вольной переписки).
- Пока активна связка у ученика — партия замирает (дедлайн хода и AI-боты не тикают); подсказки видит только ученик.
- Пока game-обучение на устройстве не полное: create/join **people** блокируются одним окном («В режиме обучения вы можете играть только с компьютером.» / «Понятно»); **solo** и **AI** разрешены.
- «Уже умею» и новая кнопка «Завершить обучение» (вместо «Повторить», пока режим обучения активен) завершают **lobby + game** прогресс; «Повторить обучение» в лобби сбрасывает оба каталога.
- Катапульта в связке: сначала статичный спотлайт клетки, после выхода из связки — появление и бросок.

## Scope

- **Capability ID:** `game/onboarding` (новый); модификации `lobby/onboarding`, `lobby/rooms`, `game/move`, `game/ai`, `game/board` (презентация катапульты при обучении)
- **Пакеты:** client (Lobby/Game UX, device-local прогресс, Driver) + server (room `tourist`: пауза дедлайна хода и AI на время активной игровой подсказки)
- Экраны: Lobby (гейт people, Complete/Repeat) и Game (связки, freeze UX)
- Guest и registered — тот же device-local gate
- Контракт room: сообщение `trainingPause` `{ active: boolean }` от клиента ученика; room-wide «training paused» на server (дедлайн / AI / trap pipeline; без обязательного synced schema field)

## Out of scope

- People-multi обучение за одним столом / статус «один из игроков проходит обучение» для человеческих соперников
- Отдельный welcome на Game (welcome остаётся только в Lobby)
- Синхронизация прогресса обучения между устройствами / аккаунтами
- Смена copy тостов peek («Правильно!» / «Ошибка!» / «Не успел!») — подсказки ссылаются на область тоста своими текстами
- Новые npm-зависимости тура (остаёмся на текущем Driver-стеке)
- Переписывание правил хода / заданий / ловушек вне паузы обучения и отложенного reveal катапульты

## Capabilities

### New Capabilities

- `game/onboarding`: каталог игровых связок, триггеры, progress/Complete/Already-know связь с lobby, freeze UX у ученика, тексты подсказок

### Modified Capabilities

- `lobby/onboarding`: MODIFIED Already know / Repeat — «Уже умею» / «Завершить обучение» / «Повторить» затрагивают и game-каталог; при неполном game вместо always-Repeat — Complete
- `lobby/rooms`: при неполном game-обучении create/join people блокируются модалкой; solo и AI (create) разрешены
- `game/move`: `trainingPause` — дедлайн не тикает; board/peek silent-reject; paced trap pipeline на hold до снятия паузы
- `game/ai`: ADDED idle на паузе + MODIFIED Easy bot drive — боты не ходят/peek, пока стол в обучающей паузе (cancel/generation-gate таймеров)
- `game/board`: MODIFIED catapult presentation — при первой катапультной связке static client + server не relocate, пока pause/bundle активны

## Impact

- Client: Lobby гейт и кнопки обучения; Game Driver-связки и i18n; store прогресса game-onboarding; Colyseus сообщения паузы
- Server: room `tourist` — `trainingPause` handler / freeze дедлайна + hold trap pipeline / idle AI scheduler
- Связь с существующим `lobby/onboarding` и Driver boot

## References

- Explore-решения (чат): AI/solo-only гейт; freeze на своём столе; все связки; Complete везде; тексты не переписывать
- Main: `openspec/specs/lobby/onboarding/spec.md`, `game/move`, `game/ai`, `game/board`, `lobby/rooms`
- Client / server AGENTS.md — Lobby, Game, tourist room
- Skills: `.agents/skills/client/work-with-lobby/`, `work-with-game-board`, `.agents/skills/server/work-with-game`, `work-with-messages`
