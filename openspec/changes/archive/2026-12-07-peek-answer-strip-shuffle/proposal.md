## Why

Пустые рамки peek-модалки заранее показывают, сколько карточек в правильном ответе, а пул ответов всегда идёт в порядке пака — прохождение заданий предсказуемее, чем нужно. Нужно сделать набор ответа без подсказки длины и с общим перемешанным пулом при каждом открытии.

## What Changes

- В игровой shared peek-модалке убрать фиксированные пустые слоты-рамки под длину ответа.
- Собирать ответ как упорядоченную горизонтальную ленту (append / remove со сдвигом), с запасом высоты и горизонтальным скроллом.
- При каждом open/reopen модалки перемешивать порядок пула ответов одинаково для всех клиентов в комнате.
- Submit разрешать при ≥1 карточке в ленте; правильность по-прежнему exact sequence vs эталон задания.
- **BREAKING** (игровой UX/контракт peek place): больше нет заранее N пустых placements и «заполнить все слоты» — лента растёт с нуля.

## Scope

- Capability ID: `game/board` (shared peek modal, placements, pool order, submit).
- Capability ID: `game/ai` (бот наполняет ленту по одной карточке и сабмитит).
- Capability ID: `content/packs` (только documentary cross-ref: compose/list chrome vs retired SC-BOARD-51 — поведение CMS слотов не меняем).
- Client: страница игры / shared peek UX (набор ленты, скролл, отображение общего порядка пула).
- Server: room `tourist` — инициализация peek-сессии, place/remove семантика ленты, sync порядка пула на open/reopen, match последовательности, бот-peek pacing.
- Контракт: согласованные peek place/submit и sync порядка пула для всех клиентов комнаты.

## Out of scope

- CMS / редактор заданий и карточек ответов: фиксированные слоты автора задания и empty-dashed compose chrome **не** меняем (не переводим compose на growing strip). В scope только правка ссылок/формулировок `content/packs`, чтобы не ссылаться на retired SC-BOARD-51 и не требовать «как пустой game peek».
- Правила знаний, KEEP/remove клетки, toasts исхода, open-on-land, колода заданий.
- Layout сетки пула (4×4 + вертикальный скролл) — без смены на горизонтальный скролл пула.
- Drag-reorder внутри ленты; кнопка «очистить всё»; лимит длины ленты сверх естественной ошибки при неверной длине.

## Capabilities

### New Capabilities

- (нет)

### Modified Capabilities

- `game/board`: лента ответа вместо N пустых рамок; shuffle пула на open/reopen с общим порядком; submit ≥1; reusable append.
- `game/ai`: бот собирает растущую ленту append-by-append под новый UX, без заполнения заранее N пустых слотов.
- `content/packs`: уточнить, что compose/list keep author fixed slots; empty dashed — authoring chrome; filled comparable to strip entries (SC-BOARD-89), не к retired SC-BOARD-51.

## Impact

- Client game peek UI и store sync placements / порядка пула.
- Server tourist room peek session (placements start empty; place append/remove; per-session shuffled pool order).
- Тесты client/server peek + bot peek pacing.
- Docs-only `content/packs` cross-ref (compose vs strip); runtime CMS без правок.
- Main specs `game/board`, `game/ai`, `content/packs` (cross-ref) после sync.
- Skills после apply / check-changes: client `work-with-game-board/peek.md`, server `work-with-schema` (`peekPoolOrder`).

## References

- Explore-решения: горизонтальная лента; shuffle пула всем; ≥1 submit; reshuffle на reopen; CMS фиксирован.
- `openspec/specs/game/board/spec.md` (peek modal SC-BOARD-43…54, 49, 51…).
- `openspec/specs/game/ai/spec.md` (SC-AI-05/06/07).
- Sibling AGENTS: `happy-tourist.github.io/AGENTS.md`, `happy-tourist-server/AGENTS.md`.
- Карта путей: `docs/projects-map.md`.
