## Why

После перехода на knowledge-economy очки знаний остались **приватными**: соперники не видят, сколько туристы несут и сколько уже занесено на аватар. Нет таблицы мест — соревновательный момент партии слабый. Нужна публичная видимость carried/delivered и живой рейтинг по занесённым знаниям (включая обгон ещё играющих).

Доработка после apply публичных standings (чат 2026-12-07): выровнять продуктовую формулировку «очков знаний», поставить кнопку таблицы рядом со статусом, научить Easy-бота при равном шаге к центру предпочитать клетку с заданием, и заранее декодировать статические картинки партии (катапульта при первом показе не успевала прогрузиться).

Доработка all-jail (чат 2026-12-07 explore): авто-skip хода срабатывает, когда у seat все unfinished в решётке, **даже если** ещё есть легальный `returnFromFinish`. Из-за этого Easy-бот (и человек) теряют ход вместо возврата с финиша. Правило продукта: skip **только** когда играть уже некем — все unfinished за решёткой **и** вернуть некого/некуда. Отдельно: после хода человека сервер в одном тике скипaет jailed-бота обратно → клиент не видит уход хода → локальный `boardActionSpent` залипает и нельзя выбрать туриста на «втором» ходу.

## What Changes

- **BREAKING:** knowledge (carried на фигурах + delivered на сиденьях) становится **публичным** в room `tourist` (отказ от privacy-модели rewrite).
- На поле у **всех** туристов (свои и чужие) — badge carried знаний **сверху слева**; жёлтый strip-badge у своих остаётся.
- На **всех** аватарах presence — текущий delivered (сколько уже занесли).
- Таблица мест по `delivered` (tie-break: кто раньше набрал это число); кнопка со списком в шапке Game при `maxSeats ≥ 2`.
- Модалка полного финиша / cut показывает ту же таблицу + провизорное или финальное место («пока N-е…» пока кто-то ещё eligible).
- **Polish:** во всех knowledge/standings копиях — «очков знаний» (не голое «знаний»).
- **Polish:** иконка таблицы — по центру шапки **справа от** match-status (одна центрированная группа status+list).
- **Polish:** Easy bot при равном сокращении Chebyshev к центру предпочитает still-present task (ортогональ и диагональ).
- **Polish:** на входе в Game заранее decode статических картинок партии (tourists, tiles, traps, board icons).
- **Fix:** all-jail auto-skip / `allJailSkip` — только если у текущего seat нет board action: все unfinished trapped **и** нет легального return-from-finish; иначе ход удерживается (бот успевает return).
- **Fix:** локальный board-action spent на Game сбрасывается не только при уходе `currentTurn`, но и когда при своём ходе перевооружается `turnUntil` (новый become-current после мгновенного all-jail skip обратно) — снова можно выбрать туриста / ходить.

## Scope

- **Capability ID:** `game/move`, `game/presence`, `game/finish`, `game/board` (chrome carried TL vs grille TR; preload art), `game/ai` (Easy center-race tie-break; return-when-stuck требует удержания хода).
- **Server:** room `tourist` — публичная синхронизация carried/delivered (+ `deliveredAt` Unix ms); порядок мест считает client/helper из schema; private `knowledge` — outcome finish|cut (+ optional owner write-through); Easy `botEasy` tie-break на task при равном шаге к центру; all-jail become-current / skip учитывает легальный return.
- **Client:** Game — публичные badges, standings в App-шапке (status+list) и в knowledge-модалке (`maxSeats ≥ 2`); i18n «очков знаний»; preload статических game assets на mount Game; spectator видит то же; solo без кнопки/таблицы мест; toast `allJailSkip` только когда сервер реально скипнул; clear local board-action spent on re-armed `turnUntil` while still current.

## Out of scope

- Auth, lobby create/join, packs/maps контент, say, leave.
- Возврат monotonic `finishPlace` 1/2/3 как gate ранга (gate `finishPlace` остаётся boolean-ish).
- Отдельный toast при обгоне после своего финиша.
- Межкомнатный / глобальный рейтинг, persistence очков в БД.
- Новый icon font (`mdi-*`); только уже загруженные material-icons.
- Смена правил начисления knowledge (difficulty 1|2|3) и penultimate cut экономики.
- Preload brand/lobby/content SVG, pack-фонов, мёртвых board icons (`peek`/`push`/`end-turn`), динамических медиа пака (их нет в peek UI).
- Hard AI / смена цели Easy с center-race на knowledge-farming.
- Смена one-board-action экономики: после посадки на решётку своим ходом ход по-прежнему уходит (действие уже потрачено); правка только про **последующие** become-current / skip.
- Возврат retired all-jail teleport / `allJailWarning` modal.

## Capabilities

### New Capabilities

- (нет)

### Modified Capabilities

- `game/move`: публичная синхронизация carried per piece и delivered per seat; timestamp для tie-break race-to-score; all-jail skip только когда нет легального return (`SC-MOVE-126`/`127`); client spent clear on re-armed `turnUntil` (`SC-MOVE-128`).
- `game/presence`: carried badge на board TL (+ strip TR у своих); delivered на всех аватарах; кнопка таблицы в шапке **справа от status**; spectator видит scores/таблицу; solo без standings chrome.
- `game/finish`: knowledge-модалка включает таблицу мест и провизорное/финальное место по delivered; copy — «очков знаний»; cut — по своему delivered.
- `game/board`: public carried badge TL (`SC-BOARD-95`); preload статических game images до первого trap reveal (`SC-BOARD-96`).
- `game/ai`: Easy center-race — при равном сокращении дистанции к центру предпочитать still-present task cell (`SC-AI-16`); return-when-stuck получает ход при legal return (`SC-AI-17`).

## Impact

- Контракт room `tourist`: knowledge больше не owner-only для scores; клиенты читают публичные поля для HUD/таблицы; outcome finish|cut по-прежнему открывает модалку владельца.
- All-jail: условие skip ужесточается (учесть return); wire `allJailSkip` без новых сообщений.
- Client: spent-flag recovery after same-seat re-grant without observing turn leave.
- Client + server тесты на публичность, порядок мест, модалку, шапку, copy, bot tie-break, preload, all-jail+return, spent/`turnUntil`.
- Сознательный откат части Out of scope / privacy из `rewrite-knowledge-economy`.

## References

- Explore-решения D1–D7 (чат 2026-12-07): public knowledge; ранг = delivered; все seated в таблице; аватары всех; race-to-score; cut по delivered; board badge TL; strip yellow; spectator да; solo прячем; финал без «пока»; без toast обгона.
- Explore polish (чат 2026-12-07 follow-up): «очков знаний» везде; status+list центрированная пара; bot prefer task на равном шаге (8-dir); preload tourists/tiles/traps/board icons.
- Explore all-jail (чат 2026-12-07): skip только если все unfinished в решётке **и** нет легального return; иначе ход держать (бот/человек могут вернуть с финиша); мгновенный skip обратно залипает client spent → clear по новому `turnUntil`.
- Main specs: `openspec/specs/game/move`, `game/presence`, `game/finish`, `game/board`, `game/ai`.
- Sibling AGENTS: `../happy-tourist.github.io/AGENTS.md`, `../happy-tourist-server/AGENTS.md`.
- Archive: `openspec/changes/archive/2026-11-22-rewrite-knowledge-economy/` (privacy / no leaderboard — снимается этим change).
