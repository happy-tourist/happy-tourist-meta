# lobby/onboarding Specification

## Purpose

Помочь новому игроку на экране Lobby понять, как начать: приветствие с выбором «объяснить правила» / «уже умею», затем короткие подсказки по созданию игры и области доступных партий, с локальным «пройдено» и повтором обучения. Popover тура читаем в light и dark теме; кнопки Далее / Назад / Готово на русском.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-ONBOARD-01 | client vitest `LobbyOnboarding.test.ts` — welcome only when doneHints empty |
| SC-ONBOARD-02 | client vitest `LobbyOnboarding.test.ts` — Explain starts createBtn then rooms |
| SC-ONBOARD-03 | client vitest `LobbyOnboarding.test.ts` — Already know marks all hints done, no tour |
| SC-ONBOARD-04 | client vitest `LobbyOnboarding.test.ts` — popover close = current hint done, not full complete |
| SC-ONBOARD-05 | client vitest `LobbyOnboarding.test.ts` — all hints done skips auto welcome/tour |
| SC-ONBOARD-06 | client vitest `LobbyOnboarding.test.ts` — Repeat clears hint progress and reopens welcome |
| SC-ONBOARD-07 | client vitest `LobbyOnboarding.test.ts` — rooms hint when list empty |
| SC-ONBOARD-08 | client vitest `LobbyOnboarding.test.ts` — guest = registered empty-progress gate |
| SC-ONBOARD-09 | client vitest `lobbyOnboarding.test.ts` — per-hint progress survives Lobby revisit |
| SC-ONBOARD-10 | client vitest — welcome body journey sentence |
| SC-ONBOARD-11 | client vitest / i18n — Driver chrome RU keys; catalog-last Готово rule |
| SC-ONBOARD-12 | client style/contract — dark theme popover override under `body.body--dark` |
| SC-ONBOARD-13 | client vitest — create modal opens map then pack intros |
| SC-ONBOARD-14 | client vitest — after map/pack intros unlock; branch by first selection |
| SC-ONBOARD-15 | client vitest — seats then opponent after map select + delay |
| SC-ONBOARD-16 | client vitest — taskSets after pack select + delay |
| SC-ONBOARD-17 | client vitest — resume remaining hints; skip done |
| SC-ONBOARD-18 | client vitest — Готово only on last remaining hint completes all |
| SC-ONBOARD-19 | client vitest — create confirm stays gated until map+pack+taskSets |
| SC-ONBOARD-20 | client vitest — create-form copy keys for map/pack/seats/opponent/taskSets |
| SC-ONBOARD-21 | client vitest — partial progress skips welcome; resumes next applicable hint |

## Requirements

### Requirement: Welcome fork on Lobby when onboarding incomplete

When an authenticated user (guest or registered) enters the Lobby screen and lobby onboarding has **no** per-hint progress yet on this device (`doneHints` empty / equivalent first incomplete), the system MUST show a persistent welcome dialog that cannot be dismissed except by its two actions. The dialog MUST present welcome copy welcoming the player to Happy Tourist / «Счастливый турист» and exactly two actions: **Explain rules** («Объяснить правила») and **Already know how** («Уже умею играть»). The welcome body MUST start with the journey sentence «В нашем путешествии ты узнаешь много нового!» (immediately after the welcome title) and MUST also include a short lobby-start introduction. If some hints are already done but onboarding is not fully complete, the system MUST NOT auto-open welcome; it MUST resume the next applicable remaining hint for the current UI context instead (see resume requirement and SC-ONBOARD-21).

#### Scenario [SC-ONBOARD-01]: Welcome modal when onboarding incomplete

- **GIVEN** the device has lobby onboarding with empty hint progress (`doneHints` empty)
- **AND** the user is authenticated (guest or registered) and navigates to Lobby
- **WHEN** the Lobby screen is shown
- **THEN** a persistent welcome dialog is visible with Explain rules and Already know how
- **AND** the dialog cannot be dismissed without choosing one of those two actions

#### Scenario [SC-ONBOARD-21]: Partial progress skips welcome and resumes

- **GIVEN** the device has one or more lobby training hints already done but not all catalog hints done
- **WHEN** the user navigates to Lobby
- **THEN** the welcome dialog does not open automatically
- **AND** if a surface hint among create-game / available-games remains not done, the next remaining surface hint starts automatically (no Explain click required)
- **AND** if only create-modal hints remain, no surface tour starts until the create-game dialog opens

#### Scenario [SC-ONBOARD-10]: Welcome body includes the journey sentence

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user reads the welcome body copy
- **THEN** the body starts with «В нашем путешествии ты узнаешь много нового!»
- **AND** the body still introduces starting a party in the lobby

#### Scenario [SC-ONBOARD-08]: Guest and registered share the same gate

- **GIVEN** lobby onboarding has empty hint progress on the device
- **WHEN** a guest user enters Lobby
- **THEN** the same welcome dialog appears as for a registered user with empty hint progress

### Requirement: Explain rules starts lobby hint tour

Choosing **Explain rules** MUST close the welcome dialog and immediately start the guided lobby hint sequence in the same Lobby visit for any hints not yet marked done. While surface Lobby hints remain, the sequence MUST highlight, in order among remaining: (1) the create-game control with copy that the player may create a game to begin; (2) the available-games region — the Lobby heading for available games together with the listing area in loading, empty, or grid state (including when the list is empty) — with copy that the player may join an existing game. Advancing MUST use the tour’s continue/previous/done controls with Russian labels **Далее**, **Назад**, and **Готово** (not English library defaults). **Готово** MUST appear only when the currently shown hint is the last not-yet-done hint in the full training catalog; otherwise the primary advance control MUST be **Далее**. Create-modal hints MUST NOT start until the create-game dialog is open (see create-modal requirements).

#### Scenario [SC-ONBOARD-02]: Explain starts create then rooms hints

- **GIVEN** the welcome dialog is open on Lobby
- **AND** create-game and available-games hints are not yet done
- **WHEN** the user chooses Explain rules
- **THEN** the welcome dialog closes
- **AND** a create-game hint is shown highlighting the create-game control
- **AND** after the user advances with Далее (or equivalent popover close that marks the current hint done), an available-games hint is shown highlighting the available-games region

#### Scenario [SC-ONBOARD-11]: Tour chrome buttons use Russian labels

- **GIVEN** lobby onboarding i18n and Driver plugin config are loaded
- **WHEN** the lobby hint tour chrome is configured
- **THEN** i18n (or Driver config) maps next / previous / done keys to «Далее», «Назад», and «Готово»
- **AND** the primary advance control shown on a step is «Готово» only when that step is the last remaining not-done catalog hint; otherwise it shows «Далее» even if the step is last in the current Driver segment (see catalog Готово rule above)

#### Scenario [SC-ONBOARD-07]: Rooms hint works when the list is empty

- **GIVEN** the user chose Explain rules and reached the available-games hint
- **AND** Lobby currently shows no open rooms (empty state)
- **WHEN** the available-games hint is displayed
- **THEN** the available-games region is still highlighted (empty state included)

### Requirement: Driver tour popover follows Quasar theme

While the lobby hint tour popover is shown, its surface MUST follow the active Quasar UI theme: under Quasar Dark (`body.body--dark`) the popover MUST NOT keep the stock light Driver.js card appearance (white background with dark body text). Light theme MAY keep stock or lightly branded light popover styles. Theme switches that update `body.body--dark` MUST apply via CSS without requiring a separate tour restart solely for colors.

#### Scenario [SC-ONBOARD-12]: Dark theme uses non-stock light popover styles

- **GIVEN** Quasar Dark is active (`body.body--dark`)
- **WHEN** the lobby Driver tour popover styles are applied
- **THEN** dark-theme overrides exist for the Driver popover surface (background / text / footer buttons / arrow as needed)
- **AND** those overrides are scoped under `body.body--dark` (or equivalent Quasar Dark host)

### Requirement: Already know how completes without tour

Choosing **Already know how** MUST close the welcome dialog, MUST mark **all** lobby training hints done for this device (full onboarding complete), and MUST NOT start the hint sequence. Create-modal training hints MUST also be treated as done so opening create later does not start create hints.

#### Scenario [SC-ONBOARD-03]: Already know marks complete without tour

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user chooses Already know how
- **THEN** the welcome dialog closes
- **AND** no lobby or create-modal hint sequence starts
- **AND** lobby onboarding is marked fully complete on the device (all hints done)

### Requirement: Completed onboarding skips auto welcome

While lobby onboarding is marked **fully** complete for this device (all training hints done, or Already know), entering Lobby MUST NOT auto-open the welcome dialog and MUST NOT auto-start any lobby or create hint sequence.

#### Scenario [SC-ONBOARD-05]: Completed skips auto welcome

- **GIVEN** lobby onboarding is fully complete on the device (all hints done)
- **WHEN** the user navigates to Lobby
- **THEN** the welcome dialog does not open automatically
- **AND** the hint sequence does not start automatically

### Requirement: Repeat training resets and reopens welcome

The Lobby screen MUST always offer a **Repeat training** («Повторить обучение») action next to the Lobby greeting (visible whether onboarding is incomplete or complete). Activating it MUST clear **all** per-hint progress on the device and MUST open the welcome dialog again (same persistent fork as first visit).

#### Scenario [SC-ONBOARD-06]: Repeat resets and shows welcome

- **GIVEN** the user is on Lobby with onboarding previously marked complete or partially progressed
- **WHEN** the user activates Repeat training
- **THEN** all lobby training hint progress is cleared on the device
- **AND** the welcome dialog opens with Explain rules and Already know how

### Requirement: Onboarding progress is device-local

Lobby onboarding progress MUST persist on the current device across Lobby revisits in the same browser profile as a record of which hints are done (not only a single boolean). Full completion MUST be derivable from that progress (all catalog hints done) or from Already know. This change MUST NOT require a server round-trip to store or restore progress. Legacy device values that only stored a boolean completed flag MUST be treated as fully complete (all hints done) so returning players are not retrained.

#### Scenario [SC-ONBOARD-09]: Completion survives Lobby revisit

- **GIVEN** the user has marked one or more lobby training hints done on this device (or full completion)
- **WHEN** the user leaves Lobby and later returns in the same browser profile
- **THEN** already-done hints are not shown again automatically
- **AND** if hint progress is still empty, welcome auto-open applies; if progress is partial, welcome stays closed and resume rules for remaining hints apply (SC-ONBOARD-21)
- **AND** if all hints were done, the welcome dialog does not open automatically

### Requirement: Popover close advances current hint

While a hint popover is shown, dismissing that popover via its close control (or equivalent popover dismiss that ends the current step without Назад) MUST mark **only the current** hint done — the same progress effect as **Далее**. Dismissing a mid-chain popover MUST NOT mark the entire training complete unless that hint was the last remaining one. Leaving Lobby or closing the create dialog (abort of the active segment without using Далее / popover close / Готово) MUST preserve already-done hints, MUST NOT mark the currently shown hint done, and MUST NOT force full completion; the same remaining hint MUST resume when the player returns to Lobby / re-opens create as applicable.

#### Scenario [SC-ONBOARD-04]: Tour dismiss marks current hint done

- **GIVEN** a lobby hint popover is active after Explain rules and at least one later hint is still not done
- **WHEN** the user dismisses the current popover via close (same effect as Далее)
- **THEN** the current hint is marked done on the device
- **AND** lobby onboarding is NOT marked fully complete solely because of that dismiss

### Requirement: Create-modal intro hints after dialog open

When the create-game dialog opens and create-modal training is not fully done for this device, the system MUST start (or resume) create-form hints immediately. Among remaining create intros, the system MUST show in order: (1) the map select with copy from `lobby.onboarding.mapHint`; (2) the card-pack select with copy from `lobby.onboarding.packHint`. These intros MUST NOT require a selection to advance: **Далее** (or popover close with the same effect) marks the current intro done. While an intro popover is shown, clicks outside the hint chrome MUST NOT perform other Lobby/create actions. The create form MUST become interactive for selecting map and pack **only after all remaining map→pack intros have been advanced** (sequential steps; no interactive gap between map and pack intros). If map and/or pack intros were already done, skip them and unlock (or continue to selection-triggered hints) accordingly.

#### Scenario [SC-ONBOARD-13]: Create modal opens map then pack intros

- **GIVEN** create-game and available-games hints are already done (or the player reached create with those done)
- **AND** map and pack intros are not yet done
- **WHEN** the user opens the create-game dialog
- **THEN** a map hint is shown highlighting the map select
- **AND** after Далее (or equivalent popover close), a pack hint is shown highlighting the pack select
- **AND** map/pack selection stays blocked until both intros are advanced

#### Scenario [SC-ONBOARD-20]: Create-form onboarding copy present

- **GIVEN** lobby onboarding i18n is loaded
- **WHEN** create-form hint copy is resolved
- **THEN** keys `lobby.onboarding.mapHint`, `packHint`, `seatsHint`, `opponentHint`, and `taskSetsHint` resolve to the RU product strings from design D5 (map / pack / seats / opponent people-vs-AI listing visibility / task-sets)

### Requirement: Selection-triggered create hints after unlock

After map and pack intros that still apply have been advanced (or were already done), the player MUST be free to select map and/or pack in either order. After the player selects a map, following a **500ms** delay (and once the seats control is mounted), the system MUST show any not-yet-done seat-count hint highlighting the seats control (`lobby.onboarding.seatsHint`), then after that hint is advanced any not-yet-done opponent-mode hint highlighting the opponent area (`lobby.onboarding.opponentHint`) as one opponent hint block. After the player selects a pack, following a **500ms** delay **and** once pack detail has finished loading so the task-sets control is mounted (not merely a loading caption), the system MUST show any not-yet-done task-sets hint highlighting the task-sets area (`lobby.onboarding.taskSetsHint`). If the player selects pack before map, the task-sets hint MAY appear before seats/opponent; both branches MUST eventually be offered because map and pack are both required before starting a game. Catalog membership for completion / **Готово** still uses the full ordered set (createBtn → rooms → map → pack → seats → opponent → taskSets); only **display** order of the selection-triggered subset follows the branch. While more catalog hints remain after the current segment, the primary advance control MUST still read **Далее** (not **Готово**); **Готово** is reserved for the last remaining catalog hint. The create confirm control MUST remain disabled until map, pack, and at least one task set are selected (existing create gate).

#### Scenario [SC-ONBOARD-14]: After intros unlock; branch by first selection

- **GIVEN** the create dialog is open and map and pack intros are done
- **AND** seats, opponent, and task-sets hints are not yet done
- **WHEN** the user selects a pack before a map
- **THEN** after the 500ms delay the task-sets hint is shown before seats/opponent
- **AND** after the user later selects a map, seats then opponent hints are still shown when due

#### Scenario [SC-ONBOARD-15]: Seats then opponent after map select

- **GIVEN** the create dialog is open, map and pack intros that still apply are done (create form unlocked for selection), and seats/opponent hints are not done
- **WHEN** the user selects a map
- **THEN** after a 500ms delay (and once the seats control is mounted) a seats hint is shown
- **AND** after that hint is advanced, an opponent hint is shown as one block covering people vs computer
- **AND** if seats/opponent are not the last remaining catalog hints, the primary advance on those popovers is Далее (not Готово)

#### Scenario [SC-ONBOARD-16]: Task sets after pack select

- **GIVEN** the create dialog is open, map and pack intros that still apply are done (create form unlocked for selection), and the task-sets hint is not done
- **WHEN** the user selects a pack
- **THEN** after a 500ms delay and once pack detail has loaded so the task-sets control is mounted, a task-sets hint is shown highlighting the task-sets area
- **AND** if task-sets is not the last remaining catalog hint, the primary advance on that popover is Далее (not Готово)

#### Scenario [SC-ONBOARD-19]: Create confirm gated until required fields

- **GIVEN** the create dialog is open during or after create hints
- **WHEN** map, pack, or task sets are still missing
- **THEN** the create confirm control is not actionable
- **AND** once map, pack, and at least one task set are selected (and seats in range), create confirm becomes actionable per existing create rules

### Requirement: Resume remaining hints and finish with Готово

The training catalog for this capability is the ordered set: create-game control (`createBtn`), available-games region (`rooms`), create map intro (`map`), create pack intro (`pack`), seats (`seats`), opponent (`opponent`), task-sets (`taskSets`). Already-done hints MUST be skipped. When the player continues (returns to Lobby, re-opens create, or advances), the system MUST show the next applicable not-yet-done hint for the current UI context (surface hints only on Lobby shell; create-modal hints only while create dialog is open). **Назад** MAY return to a previous hint’s copy without clearing done marks. When the player advances the last remaining not-yet-done hint via **Готово** (or via Далее/popover close on that last hint), the system MUST mark lobby onboarding fully complete for the device.

#### Scenario [SC-ONBOARD-17]: Resume remaining hints

- **GIVEN** create-game and available-games hints are done on the device
- **AND** create map intro is not done
- **WHEN** the user opens the create-game dialog
- **THEN** the map intro hint is shown
- **AND** create-game and available-games hints are not shown again

#### Scenario [SC-ONBOARD-18]: Готово on last hint completes training

- **GIVEN** exactly one training hint remains not done and it is currently shown
- **WHEN** the user chooses Готово (or Далее / popover close with the same complete effect on that last hint)
- **THEN** that hint is marked done
- **AND** lobby onboarding is fully complete on the device
- **AND** later Lobby visits do not auto-start the hint sequence
