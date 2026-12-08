# Delta: lobby/onboarding

Обучающий контур лобби: приветственная развилка и пошаговые подсказки create / список доступных игр; локальный прогресс на устройстве; theme-aware Driver popover и русские подписи chrome тура. Create/join/listing контракт — `lobby/rooms` (без изменений этим change).

## Purpose

Помочь новому игроку на экране Lobby понять, как начать: приветствие с выбором «объяснить правила» / «уже умею», затем короткие подсказки по созданию игры и области доступных партий, с локальным «пройдено» и повтором обучения. Popover тура читаем в light и dark теме; кнопки Далее / Назад / Готово на русском.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-ONBOARD-01 | client vitest `LobbyOnboarding.test.ts` — welcome modal when incomplete |
| SC-ONBOARD-02 | client vitest `LobbyOnboarding.test.ts` — explain starts create then rooms hints |
| SC-ONBOARD-03 | client vitest `LobbyOnboarding.test.ts` — already know marks complete, no tour |
| SC-ONBOARD-04 | client vitest `LobbyOnboarding.test.ts` — tour dismiss marks complete |
| SC-ONBOARD-05 | client vitest `LobbyOnboarding.test.ts` — completed skips auto welcome |
| SC-ONBOARD-06 | client vitest `LobbyOnboarding.test.ts` — repeat resets and shows welcome |
| SC-ONBOARD-07 | client vitest `LobbyOnboarding.test.ts` — rooms hint target when empty list |
| SC-ONBOARD-08 | client vitest `LobbyOnboarding.test.ts` — guest and registered same gate |
| SC-ONBOARD-09 | client vitest `lobbyOnboarding.test.ts` — completion survives Lobby revisit |
| SC-ONBOARD-10 | client vitest — welcome body includes journey sentence |
| SC-ONBOARD-11 | client vitest / i18n assert — Driver chrome RU labels wired (Далее / Назад / Готово) |
| SC-ONBOARD-12 | client style/contract — dark theme popover override present under `body.body--dark` |

## ADDED Requirements

### Requirement: Welcome fork on Lobby when onboarding incomplete

When an authenticated user (guest or registered) enters the Lobby screen and lobby onboarding is not marked complete for this device, the system MUST show a persistent welcome dialog that cannot be dismissed except by its two actions. The dialog MUST present welcome copy welcoming the player to Happy Tourist / «Счастливый турист» and exactly two actions: **Explain rules** («Объяснить правила») and **Already know how** («Уже умею играть»). The welcome body MUST start with the journey sentence «В нашем путешествии ты узнаешь много нового!» (immediately after the welcome title) and MUST also include a short lobby-start introduction.

#### Scenario [SC-ONBOARD-01]: Welcome modal when onboarding incomplete

- **GIVEN** the device has lobby onboarding marked incomplete
- **AND** the user is authenticated (guest or registered) and navigates to Lobby
- **WHEN** the Lobby screen is shown
- **THEN** a persistent welcome dialog is visible with Explain rules and Already know how
- **AND** the dialog cannot be dismissed without choosing one of those two actions

#### Scenario [SC-ONBOARD-10]: Welcome body includes the journey sentence

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user reads the welcome body copy
- **THEN** the body starts with «В нашем путешествии ты узнаешь много нового!»
- **AND** the body still introduces starting a party in the lobby

#### Scenario [SC-ONBOARD-08]: Guest and registered share the same gate

- **GIVEN** lobby onboarding is incomplete on the device
- **WHEN** a guest user enters Lobby
- **THEN** the same welcome dialog appears as for a registered user with incomplete onboarding

### Requirement: Explain rules starts lobby hint tour

Choosing **Explain rules** MUST close the welcome dialog and immediately start a guided lobby hint sequence in the same Lobby visit. The sequence MUST highlight, in order: (1) the create-game control with copy that the player may create a game to begin; (2) the available-games region — the Lobby heading for available games together with the listing area in loading, empty, or grid state (including when the list is empty) — with copy that the player may join an existing game. Advancing between those hints MUST use the tour’s continue/previous/done controls with Russian labels **Далее**, **Назад**, and **Готово** (not English library defaults Next / Previous / Done).

#### Scenario [SC-ONBOARD-02]: Explain starts create then rooms hints

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user chooses Explain rules
- **THEN** the welcome dialog closes
- **AND** a create-game hint is shown highlighting the create-game control
- **AND** after the user continues, an available-games hint is shown highlighting the available-games region

#### Scenario [SC-ONBOARD-11]: Tour chrome buttons use Russian labels

- **GIVEN** lobby onboarding i18n and Driver plugin config are loaded
- **WHEN** the lobby hint tour chrome is configured
- **THEN** next / previous / done button texts are «Далее», «Назад», and «Готово» respectively (via `lobby.onboarding.*` keys or equivalent wired into Driver config)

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

Choosing **Already know how** MUST close the welcome dialog, MUST mark lobby onboarding complete for this device, and MUST NOT start the hint tour.

#### Scenario [SC-ONBOARD-03]: Already know marks complete without tour

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user chooses Already know how
- **THEN** the welcome dialog closes
- **AND** no create-game or available-games hint tour starts
- **AND** lobby onboarding is marked complete on the device

### Requirement: Any tour dismiss completes onboarding

If the hint tour was started, any dismissal of the tour (finish last step, close/skip control, or equivalent tour abort) MUST mark lobby onboarding complete for this device.

#### Scenario [SC-ONBOARD-04]: Tour dismiss marks complete

- **GIVEN** the lobby hint tour is active after Explain rules
- **WHEN** the user dismisses the tour by any supported close/finish action
- **THEN** lobby onboarding is marked complete on the device

### Requirement: Completed onboarding skips auto welcome

While lobby onboarding is marked complete for this device, entering Lobby MUST NOT auto-open the welcome dialog and MUST NOT auto-start the hint tour.

#### Scenario [SC-ONBOARD-05]: Completed skips auto welcome

- **GIVEN** lobby onboarding is marked complete on the device
- **WHEN** the user navigates to Lobby
- **THEN** the welcome dialog does not open automatically
- **AND** the hint tour does not start automatically

### Requirement: Repeat training resets and reopens welcome

The Lobby screen MUST always offer a **Repeat training** («Повторить обучение») action next to the Lobby greeting (visible whether onboarding is incomplete or complete). Activating it MUST clear the device completion flag and MUST open the welcome dialog again (same persistent fork as first visit).

#### Scenario [SC-ONBOARD-06]: Repeat resets and shows welcome

- **GIVEN** the user is on Lobby with onboarding previously marked complete
- **WHEN** the user activates Repeat training
- **THEN** lobby onboarding is marked incomplete on the device
- **AND** the welcome dialog opens with Explain rules and Already know how

### Requirement: Onboarding progress is device-local

Lobby onboarding completion MUST persist on the current device across Lobby revisits in the same browser profile. This change MUST NOT require a server round-trip to store or restore that flag.

#### Scenario [SC-ONBOARD-09]: Completion survives Lobby revisit

- **GIVEN** the user marked lobby onboarding complete on this device
- **WHEN** the user leaves Lobby and later returns in the same browser profile
- **THEN** the welcome dialog does not open automatically
