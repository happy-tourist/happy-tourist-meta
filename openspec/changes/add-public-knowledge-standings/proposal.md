## Why

После перехода на knowledge-economy очки знаний остались **приватными**: соперники не видят, сколько туристы несут и сколько уже занесено на аватар. Нет таблицы мест — соревновательный момент партии слабый. Нужна публичная видимость carried/delivered и живой рейтинг по занесённым знаниям (включая обгон ещё играющих).

## What Changes

- **BREAKING:** knowledge (carried на фигурах + delivered на сиденьях) становится **публичным** в room `tourist` (отказ от privacy-модели rewrite).
- На поле у **всех** туристов (свои и чужие) — badge carried знаний **сверху слева**; жёлтый strip-badge у своих остаётся.
- На **всех** аватарах presence — текущий delivered (сколько уже занесли).
- Таблица мест по `delivered` (tie-break: кто раньше набрал это число); кнопка со списком в шапке Game при `maxSeats ≥ 2`.
- Модалка полного финиша / cut показывает ту же таблицу + провизорное или финальное место («пока N-е…» пока кто-то ещё eligible).

## Scope

- **Capability ID:** `game/move`, `game/presence`, `game/finish` (по касанию `game/board` — chrome carried на клетке фигуры vs grille TR; новый scenario id `SC-BOARD-95`, не переиспользовать занятый main `SC-BOARD-90` peek-strip).
- **Server:** room `tourist` — публичная синхронизация carried/delivered (+ `deliveredAt` Unix ms для race-to-score); порядок мест считает client/helper из schema (не отдельный ranked snapshot); private `knowledge` — outcome finish|cut (+ optional owner write-through), schema authoritative для scores.
- **Client:** Game — публичные badges на поле и аватарах, standings в App-шапке и в knowledge-модалке (`maxSeats ≥ 2`); spectator видит то же; solo (`maxSeats === 1`) без кнопки и без таблицы мест даже в finish-модалке.

## Out of scope

- Auth, lobby create/join, packs/maps контент, say, leave.
- Возврат monotonic `finishPlace` 1/2/3 как gate ранга (gate `finishPlace` остаётся boolean-ish).
- Отдельный toast при обгоне после своего финиша.
- Межкомнатный / глобальный рейтинг, persistence очков в БД.
- Новый icon font (`mdi-*`); только уже загруженные material-icons.
- Смена правил начисления knowledge (difficulty 1|2|3) и penultimate cut экономики.

## Capabilities

### New Capabilities

- (нет)

### Modified Capabilities

- `game/move`: публичная синхронизация carried per piece и delivered per seat; timestamp для tie-break race-to-score.
- `game/presence`: carried badge на board TL (+ strip TR у своих); delivered на всех аватарах; кнопка таблицы в шапке; spectator видит scores/таблицу; solo без standings chrome.
- `game/finish`: knowledge-модалка включает таблицу мест и провизорное/финальное место по delivered; cut — по своему delivered.
- `game/board`: разрешить/описать public carried badge на фигуре (угол TL, `SC-BOARD-95`), не конфликтуя с grille counter TR.

## Impact

- Контракт room `tourist`: knowledge больше не owner-only для scores; клиенты читают публичные поля для HUD/таблицы; outcome finish|cut по-прежнему открывает модалку владельца.
- Client + server тесты на публичность, порядок мест, модалку и шапку.
- Сознательный откат части Out of scope / privacy из `rewrite-knowledge-economy`.

## References

- Explore-решения D1–D7 (чат 2026-12-07): public knowledge; ранг = delivered; все seated в таблице; аватары всех; race-to-score; cut по delivered; board badge TL; strip yellow; spectator да; solo прячем; финал без «пока»; без toast обгона.
- Main specs: `openspec/specs/game/move`, `game/presence`, `game/finish`, `game/board`.
- Sibling AGENTS: `../happy-tourist.github.io/AGENTS.md`, `../happy-tourist-server/AGENTS.md`.
- Archive: `openspec/changes/archive/2026-11-22-rewrite-knowledge-economy/` (privacy / no leaderboard — снимается этим change).
