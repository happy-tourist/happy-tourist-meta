# Delta: lobby/rooms

Гейт create/join people при неполном game-обучении. Прогресс/кнопки — `lobby/onboarding`. AI unlist без изменений канона `game/ai`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-LOBBY-60 | pending — client vitest create people blocked while training |
| SC-LOBBY-61 | pending — client vitest join people blocked while training |
| SC-LOBBY-62 | pending — client vitest solo create allowed while training |
| SC-LOBBY-63 | pending — client vitest AI create allowed while training |

## ADDED Requirements

### Requirement: People create/join blocked while game training incomplete

While game training is incomplete on the device (`game/onboarding`), the client MUST NOT create or join a `tourist` room with effective **people** multiplayer intent. Attempting to create with opponent mode people (and `maxSeats` ≥ 2) or to join a listed people room MUST show a persistent informational dialog — **same** window for create and join paths — with canon body **«В режиме обучения вы можете играть только с компьютером.»** and dismiss control **«Понятно»** (i18n `lobby.onboarding.trainingPeopleOnlyBody` / `lobby.onboarding.trainingPeopleOnlyOk`; host `data-test-id="lobby-training-people-only"`) and MUST NOT enter the people room. **Solo** (`maxSeats === 1`) create MUST remain allowed. **AI** create (`opponentMode: 'ai'` with `maxSeats` ≥ 2) MUST remain allowed. Effective AI rooms remain unlistable / non-joinable per `game/ai` (no change).

#### Scenario [SC-LOBBY-60]: Create people blocked in training

- **GIVEN** game training is incomplete on the device
- **AND** the user opens create with opponent mode people and maxSeats ≥ 2
- **WHEN** the user confirms create
- **THEN** the training-only dialog is shown
- **AND** no people tourist room is created for that action

#### Scenario [SC-LOBBY-61]: Join people blocked in training

- **GIVEN** game training is incomplete on the device
- **AND** a people tourist room is visible in the lobby list
- **WHEN** the user attempts to join that room
- **THEN** the same training-only dialog is shown
- **AND** the client does not join that room

#### Scenario [SC-LOBBY-62]: Solo create allowed in training

- **GIVEN** game training is incomplete
- **WHEN** the user creates with maxSeats 1
- **THEN** create proceeds without the people-training block dialog

#### Scenario [SC-LOBBY-63]: AI create allowed in training

- **GIVEN** game training is incomplete
- **WHEN** the user creates with opponentMode ai and maxSeats ≥ 2
- **THEN** create proceeds without the people-training block dialog
