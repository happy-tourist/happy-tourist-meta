## Why

Первый визит в Lobby сейчас объясняет только кнопку «Создать игру» и список доступных партий. После открытия модалки создания игрок остаётся без подсказок по карте, набору карточек, местам, сопернику и наборам заданий — хотя именно там принимаются решения до старта партии. Нужно продолжить обучение одной цепочкой с прогрессом по отдельным подсказкам (недосмотренное допоказывать).

## What Changes

- Расширить онбординг Lobby: после внешних подсказок (создать / список) при открытии create-модалки показать intro по карте и набору карточек, затем контекстные подсказки мест, соперника и наборов заданий.
- **BREAKING** (client UX / device flag): вместо одного флага «обучение пройдено» вести прогресс по подсказкам (`doneHints`); «Далее» и закрытие popover отмечают текущую; уход с Lobby / закрытие create без advance — текущую не отмечают (resume того же hint); «Готово» только на последней remaining закрывает всё обучение; «Уже умею» пропускает всю цепочку; частичный прогресс — welcome только при пустом прогрессе, иначе auto-resume без welcome (SC-ONBOARD-21).
- Copy подсказок create-формы (карта, pack, места, people/AI, наборы заданий) в i18n онбординга.
- Автотесты client на новый прогресс и create-подсказки; server/контракт комнат не меняется.

## Scope

- **Capability ID:** `lobby/onboarding`
- **Пакет:** client only (Lobby UX / first-visit обучение) — `[fe-only-without-be]` не применяется: подсказки только поверх уже существующего create/list UI (`lobby/rooms`), без новых server-bound полей/API
- Домен Lobby: экран лобби + модалка создания игры (карта, pack, места, режим соперника, наборы заданий) в рамках уже существующего create-flow
- Guest и registered — тот же gate, что сейчас
- Device-local прогресс (без server sync)

## Out of scope

- Подсказки **в игре** (Game) — отдельный change позже
- Изменение контракта create/list/join (`lobby/rooms`), payload create, AI seating, catalog maps/packs
- Server / HTTP / auth / schema / DB — **работ нет** (happy-tourist-server не трогаем)
- Новые npm-зависимости для тура (остаёмся на текущем Driver-стеке)
- Синхронизация прогресса обучения между устройствами / аккаунтами

## Capabilities

### New Capabilities

- (нет)

### Modified Capabilities

- `lobby/onboarding`: прогресс по подсказкам; цепочка createBtn → rooms → (по открытию create) map → pack → ветки seats/opponent и taskSets; семантика Далее / закрытие popover / Готово / Уже умею / Повторить / resume

## Impact

- Client: Lobby onboarding UX и device-local persistence прогресса; i18n `lobby.onboarding.*`; vitest онбординга
- Server / Colyseus / listing metadata: без изменений
- Skills / docs client: topic onboarding после apply (по design)

## References

- Main spec: `openspec/specs/lobby/onboarding/spec.md`
- Related: `openspec/specs/lobby/rooms/spec.md` (create-поля без изменения контракта)
- Client AGENTS.md — Lobby / rooms, first-visit onboarding
- Skill topic: `.agents/skills/client/work-with-lobby/onboarding.md`
