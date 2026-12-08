# Delta: lobby/onboarding

Связка Lobby ↔ Game обучения: Complete / Already know / Repeat затрагивают game-каталог; в режиме обучения вместо Repeat — «Завершить обучение». Гейт people — `lobby/rooms`. Игровые связки — `game/onboarding`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-ONBOARD-03 | modified — Already know also marks game catalog done |
| SC-ONBOARD-06 | modified — Repeat clears lobby **and** game progress |
| SC-ONBOARD-22 | pending — client vitest Already know marks game catalog done |
| SC-ONBOARD-23 | pending — client vitest Complete training marks lobby+game done |
| SC-ONBOARD-24 | pending — client vitest Complete replaces Repeat while training active |
| SC-ONBOARD-25 | pending — client vitest Repeat clears lobby and game progress |

## MODIFIED Requirements

### Requirement: Already know how completes without tour

Choosing **Already know how** MUST close the welcome dialog, MUST mark **all** lobby training hints done for this device (full lobby onboarding complete), MUST mark **all** game training bundles done on this device (full exit from training mode / people gate — `game/onboarding`), and MUST NOT start the hint sequence. Create-modal training hints MUST also be treated as done so opening create later does not start create hints.

#### Scenario [SC-ONBOARD-03]: Already know marks complete without tour

- **GIVEN** the welcome dialog is open on Lobby
- **WHEN** the user chooses Already know how
- **THEN** the welcome dialog closes
- **AND** no lobby or create-modal hint sequence starts
- **AND** lobby onboarding is marked fully complete on the device (all hints done)

#### Scenario [SC-ONBOARD-22]: Already know clears game training gate

- **GIVEN** lobby welcome is open and game training is incomplete
- **WHEN** the user chooses Already know how
- **THEN** lobby onboarding is fully complete on the device
- **AND** all game onboarding bundles are marked done on the device

### Requirement: Repeat training resets and reopens welcome

While **game** training is incomplete on the device (`game/onboarding`), the Lobby screen MUST show **Complete training** («Завершить обучение», i18n `lobby.onboarding.complete`, `data-test-id="lobby-onboarding-complete"`) next to the Lobby greeting **instead of** **Repeat training** (`lobby.onboarding.repeat` / `lobby-onboarding-repeat`). Activating Complete training MUST mark all lobby hints done and all game bundles done (same end state as Already know for training catalogs) and MUST NOT require running tours.

When game training is complete on the device, the Lobby screen MUST offer **Repeat training** («Повторить обучение») next to the Lobby greeting (visible whether lobby onboarding is incomplete or complete). Activating Repeat training MUST clear **all** lobby per-hint progress **and** all game bundle progress on the device and MUST open the welcome dialog again (same persistent fork as first visit).

#### Scenario [SC-ONBOARD-06]: Repeat resets and shows welcome

- **GIVEN** the user is on Lobby with game training complete and onboarding previously marked complete or partially progressed
- **WHEN** the user activates Repeat training
- **THEN** all lobby training hint progress is cleared on the device
- **AND** the welcome dialog opens with Explain rules and Already know how

#### Scenario [SC-ONBOARD-23]: Complete finishes lobby and game

- **GIVEN** game training is incomplete
- **AND** the user is on Lobby
- **WHEN** the user activates Complete training
- **THEN** all lobby hints are marked done
- **AND** all game bundles are marked done

#### Scenario [SC-ONBOARD-24]: Complete replaces Repeat during training

- **GIVEN** game training is incomplete
- **WHEN** Lobby chrome for training actions is shown
- **THEN** Complete training is visible
- **AND** Repeat training is not shown as the primary training reset/finish control

#### Scenario [SC-ONBOARD-25]: Repeat clears both catalogs

- **GIVEN** lobby and/or game training progress exists on the device
- **AND** game training is complete (Repeat is shown)
- **WHEN** the user activates Repeat training
- **THEN** lobby doneHints are cleared
- **AND** game bundle progress is cleared
- **AND** the welcome dialog opens
