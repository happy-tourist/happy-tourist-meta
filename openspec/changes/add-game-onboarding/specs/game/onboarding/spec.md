# Delta: game/onboarding

Игровые обучающие связки на Game поверх существующего поля/хода/заданий/ловушек. Гейт people и кнопки Complete/Repeat — `lobby/onboarding` + `lobby/rooms`. Пауза дедлайна/AI — `game/move` / `game/ai`. Отложенный reveal катапульты — `game/board`.

## Purpose

Провести игрока по правилам партии на поле связками подсказок (Driver: Далее / Назад / Готово), с device-local прогрессом и паузой стола на время активной связки у ученика. Тексты подсказок — продуктовый канон ниже (без вольной переписки).

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-GAMEON-01 | pending — client vitest game onboarding store / catalog |
| SC-GAMEON-02 | pending — client vitest intro bundle after countdown |
| SC-GAMEON-03 | pending — client vitest moves bundle when legal cells shown |
| SC-GAMEON-04 | pending — client vitest task bundle on land |
| SC-GAMEON-05 | pending — client vitest answer bundle after card placed |
| SC-GAMEON-06 | pending — client vitest correct outcome bundle |
| SC-GAMEON-07 | pending — client vitest wrong outcome bundle |
| SC-GAMEON-08 | pending — client vitest jail bundle |
| SC-GAMEON-09 | pending — client vitest rescue bundle |
| SC-GAMEON-10 | pending — client vitest catapult static-then-reveal |
| SC-GAMEON-11 | pending — client vitest finish bundle; standings step skipped in solo |
| SC-GAMEON-12 | pending — client vitest Back disabled on first step of bundle |
| SC-GAMEON-13 | pending — client vitest Готово marks whole bundle done |
| SC-GAMEON-14 | pending — client vitest only trainee sees Driver; copy keys present |
| SC-GAMEON-15 | pending — client+server — training pause start/end around active bundle |

## ADDED Requirements

### Requirement: Device-local game training catalog

The system MUST maintain a device-local ordered catalog of game training **bundles** (each bundle is one multi-step hint sequence). Progress MUST persist under localStorage key **`ht-game-onboarding`** as JSON `{ doneBundles: string[] }` (which bundle ids are done on this device; no server sync of progress). Full game training complete MUST mean every catalog bundle is done. Legacy absence of storage MUST mean incomplete (empty done set).

Catalog bundle ids (order for “all done” / Complete): `intro`, `moves`, `task`, `answer`, `correct`, `wrong`, `jail`, `rescue`, `catapult`, `finish`.

Hint step bodies MUST use i18n keys under `game.onboarding.*` with strings **verbatim** from the canon copy in this delta. Tour chrome Далее/Назад/Готово MAY reuse `lobby.onboarding.next|prev|done`.

#### Scenario [SC-GAMEON-01]: Empty progress is incomplete

- **GIVEN** the device has no game-onboarding progress stored
- **WHEN** the client evaluates game training completeness
- **THEN** game training is incomplete
- **AND** none of the catalog bundles are marked done

### Requirement: Event-triggered bundles with Back and Done

Each bundle MUST be offered at most once per device when its trigger first applies and the bundle is not yet done. Within a bundle, steps MUST use Russian tour chrome **Далее**, **Назад**, and **Готово**. **Назад** MUST be disabled on the first step of the current bundle. **Готово** MUST appear on the last step of the bundle and MUST mark that entire bundle done. Closing/dismissing mid-bundle without Готово MUST NOT mark the bundle done (resume same bundle on next applicable trigger). Hints MUST be shown only to the seated human trainee on that device — not as a shared overlay for other human clients (N/A when alone vs AI/solo).

#### Scenario [SC-GAMEON-12]: Back disabled on first step

- **GIVEN** an active game training bundle is showing its first step
- **WHEN** the tour chrome is rendered
- **THEN** Назад is disabled or unavailable
- **AND** Далее (or Готово if single-step) remains available

#### Scenario [SC-GAMEON-13]: Готово completes the bundle

- **GIVEN** the trainee is on the last step of an incomplete bundle
- **WHEN** the trainee chooses Готово
- **THEN** that bundle id is marked done on the device
- **AND** the tour for that bundle ends

#### Scenario [SC-GAMEON-14]: Only the trainee sees the hint popover

- **GIVEN** game training is incomplete on the trainee’s device
- **AND** a bundle is active for that trainee
- **WHEN** the hint UI is shown
- **THEN** the Driver (or equivalent) popover/highlight is presented on the trainee’s Game client
- **AND** product hint copy for the active step resolves from game-onboarding i18n (canon strings below)

### Requirement: Training pause while a bundle is active

While a game training bundle popover is active for the human seat in the room, the client MUST send room message **`trainingPause`** `{ active: true }` to room `tourist` via Pinia `game.sendTrainingPause(true)` (no direct `room.send` from GamePage) as soon as the bundle trigger is observed — for trap bundles, on first synced catapult reveal / own grille trap, before server presentation budgets elapse — and MUST send **`trainingPause`** `{ active: false }` via `sendTrainingPause(false)` when the bundle ends (Готово), when the trainee aborts/dismisses mid-bundle without Готово (bundle stays incomplete), or when leaving Game while a pause is still active (`onUnmounted` / consented leave). Interactive bundles (moves / task / answer / rescue) are teach-then-act: peek/board stay rejected until Готово clears the pause. Behavior of the pause itself is defined in `game/move` and `game/ai` (deadline freeze, board-action reject, trap-pipeline hold, bots idle).

#### Scenario [SC-GAMEON-15]: Bundle brackets a training pause

- **GIVEN** the trainee’s Game client is about to show a not-yet-done bundle
- **WHEN** the bundle becomes active
- **THEN** the client sends `trainingPause` `{ active: true }` for this seat via `game.sendTrainingPause`
- **AND** when the bundle ends (Готово), is aborted mid-bundle, or the trainee leaves Game with pause still active, the client sends `trainingPause` `{ active: false }`

### Requirement: Intro bundle after countdown

After room phase leaves `countdown` into `playing`, if bundle `intro` is not done, the system MUST start the intro bundle before treating the board as freely interactive for training purposes. Steps in order with canon copy:

1. Highlight finish (center) cell — «Чтобы выиграть, вам нужно собрать вашими туристами как можно больше очков знаний и перенести их на клетку финиша, чтобы очки знаний попали в общую копилку. Кто соберет больше очков, тот и победил.»
2. Highlight own tourist on the board — «Чтобы начать ходить туристом вы можете кликнуть по своему туристу на поле.»
3. Highlight own tourist in the bottom strip — «Или кликнуть по туристу в нижней панеле»
4. Highlight focus control near own avatar — «Или кликнуть по иконке рядом с вашим аватаром.»

#### Scenario [SC-GAMEON-02]: Intro starts after countdown when not done

- **GIVEN** game training bundle `intro` is not done on the device
- **AND** the user is seated in a tourist room whose phase just became `playing` after countdown
- **WHEN** the Game screen is ready for post-countdown UI
- **THEN** the intro bundle starts on step 1 (finish cell) with the canon finish copy
- **AND** a training pause is active for the room while the bundle runs

### Requirement: Moves bundle when legal cells appear

When the trainee first has legal move targets highlighted for an own piece and bundle `moves` is not done, the system MUST show:

1. Highlight the legal-move region — «Вы можете выбрать любое из выделенных полей для хода туристом.»
2. Highlight the **own** presence outer turn-ring chrome around the avatar (Game HUD `presence-progress--outer` / presence-marker; reserved chrome even when inactive — SC-PRESENCE-11) — «На один ход каждому игроку дается одна минута.» While a training pause parks synced `turnUntil = 0`, the client MUST keep that outer ring **visually frozen** (non-transparent track + remembered remaining / full budget) for the duration of this bundle step so the highlight target stays readable (`game/move` / design D3). Solo / no-deadline rooms still highlight the reserved inactive chrome (no fabricated ticking solo clock).

#### Scenario [SC-GAMEON-03]: Moves bundle on first legal highlights

- **GIVEN** bundle `moves` is not done
- **AND** the trainee’s UI shows legal move cells for an own piece
- **WHEN** that highlight first appears in this training lifetime
- **THEN** the moves bundle starts with the canon move-region copy
- **AND** the timer step targets the own presence outer ring chrome (frozen if pause parked `turnUntil`)

### Requirement: Task modal bundle

When the trainee’s own land opens a task modal and bundle `task` is not done, the system MUST show in order:

1. Highlight the task window — «Вы попали на клетку с заданием и можете заработать очки знаний.»
2. Highlight difficulty — «Количество очков зависит от сложности задания.»
3. Highlight answer slots / answer cards area — «Правильный ответ можено собрать из карточек ответов.»

#### Scenario [SC-GAMEON-04]: Task bundle on first own task modal

- **GIVEN** bundle `task` is not done
- **AND** an own task modal opens for the trainee
- **WHEN** the modal is shown
- **THEN** the task bundle starts with the canon task-window copy

### Requirement: Answer-edit bundle after a card is placed

When the trainee has placed at least one answer card into the question slots and bundle `answer` is not done, the system MUST show in order:

1. Highlight the filled slot area — «Если вы хотите заменить карточку ответа, то просто нажмите на нее.»
2. Highlight the submit/answer control — «После того, как ответ собран нажимайте кнопку ответить.»

#### Scenario [SC-GAMEON-05]: Answer bundle after first placement

- **GIVEN** bundle `answer` is not done
- **AND** the trainee places an answer card into a question slot
- **WHEN** that placement is visible
- **THEN** the answer bundle starts with the canon replace-card copy

### Requirement: Correct outcome bundle

After a correct peek close for the trainee, if bundle `correct` is not done, the system MUST show in order:

1. Highlight the peek-outcome status area in the App Game header (`data-test-id="game-status"` while `peekStatusFlash` shows correct — not a fragile Quasar Notify DOM node) — «Поздравляем вы ответили правильно.»
2. Highlight the emptied cell under the tourist — «После успешного ответа клетка с заданием пропадает с поля. По пусты клеткам ходить можно.»
3. Highlight knowledge on the tourist — «Ваш турист заработал очки знаний, которые теперь можно отнести в общую копилку на клетку финиша.»

#### Scenario [SC-GAMEON-06]: Correct bundle after success

- **GIVEN** bundle `correct` is not done
- **AND** the trainee receives a correct peek outcome
- **WHEN** the outcome UI is shown
- **THEN** the correct bundle starts with the canon toast copy
- **AND** step 1 highlights `game-status` (header flash), not an ephemeral Notify element

### Requirement: Wrong outcome bundle

After an incorrect peek close for the trainee (**button/submit incorrect** — not turn-timeout «Не успел!»), if bundle `wrong` is not done, the system MUST show in order:

1. Highlight the peek-outcome status area in the App Game header (`data-test-id="game-status"` while `peekStatusFlash` shows wrong) — «Вы ответили неправильно.»
2. Highlight the still-present task cell under the tourist — «После неправильного ответа клетка с заданием остается перелвернутой на поле. Вы можете зайти на нее еще раз или оставить ее и идти дальше.»

A peek close with `reason: 'timeout'` (presence «Не успел!» path) MUST NOT start the `wrong` bundle (no separate timeout training bundle in this change).

#### Scenario [SC-GAMEON-07]: Wrong bundle after incorrect

- **GIVEN** bundle `wrong` is not done
- **AND** the trainee receives an incorrect peek outcome (not timeout)
- **WHEN** the outcome UI is shown
- **THEN** the wrong bundle starts with the canon wrong-toast copy
- **AND** step 1 highlights `game-status` (header flash)

### Requirement: Jail bundle

When an own tourist becomes trapped (grille) and bundle `jail` is not done, the system MUST show in order:

1. Highlight the grille cell — «Ваш турист попал в тюрьму. Это одна из ловушек, которая встречается в путешествии.»
2. Highlight the wait/turns badge — «Вы можете подождать три хода и турист освободиться, или освободить его другим туристом, если он будет рядом.»

#### Scenario [SC-GAMEON-08]: Jail bundle on first own trap

- **GIVEN** bundle `jail` is not done
- **AND** an own tourist becomes trapped
- **WHEN** the grille presentation is visible to the trainee
- **THEN** the jail bundle starts with the canon jail copy

### Requirement: Rescue bundle

When an own rescue affordance appears and bundle `rescue` is not done, the system MUST show:

1. Highlight the rescue icon — «Вы можете спасти своего туриста и продолжить ход.»

#### Scenario [SC-GAMEON-09]: Rescue bundle on first affordance

- **GIVEN** bundle `rescue` is not done
- **AND** an own rescue affordance is shown
- **WHEN** it first appears
- **THEN** the rescue bundle starts with the canon rescue copy

### Requirement: Catapult bundle (static first)

When an own tourist lands on a catapult and bundle `catapult` is not done, the system MUST show the catapult cell in a **static** highlighted state (no fling animation yet) with copy: «Ваш турист попал на клетку с катапльтой. Это одна из ловушек, которая встречается в путешествии. Никому неизвестно куда она может вас забросить.» After the bundle completes, the normal catapult reveal/fling MUST proceed (`game/board`).

#### Scenario [SC-GAMEON-10]: Catapult static during bundle

- **GIVEN** bundle `catapult` is not done
- **AND** an own tourist lands on a catapult cell
- **WHEN** the catapult training bundle is active
- **THEN** the highlight uses a static catapult/cell presentation without completing the fling animation
- **AND** after Готово, the catapult presentation/fling is allowed to run

### Requirement: Finish bundle

When an own tourist reaches finish/center and bundle `finish` is not done, the system MUST show in order:

1. Highlight the tourist in the bottom strip — «Ваш турист дошел до финиша.»
2. Highlight knowledge near the avatar — «Все собранные очки знаний туристом перешли в общую копилку.»
3. Highlight the return-from-finish control — «Вы можете вернуть своего туриста на поле, чтобы продолжить зарабатывать очки знаний или спасти туриста, попавшего в тюрьму.»
4. Highlight all own tourists in the bottom strip — «Если вы проведете всех туристов на финиш, для вас игра закончится. Старайтесь заработать как можно больше очков знаний.»
5. Highlight the standings control in the App Game header (`data-test-id="header-standings"`) — «Победит тот, кто заработает больше очков знаний и успеет доставить их в общую копилку. Посмотреть текущую таблицу с результатами можно по этой кнопке.» — this step MUST be **skipped** when `maxSeats === 1` (no standings control).

#### Scenario [SC-GAMEON-11]: Finish bundle skips standings in solo

- **GIVEN** bundle `finish` is not done
- **AND** an own tourist has finished
- **AND** `maxSeats === 1`
- **WHEN** the finish bundle runs
- **THEN** steps 1–4 are offered as applicable
- **AND** the standings step is skipped
