## Traceability

| Scenario ID | Coverage target |
|-------------|-----------------|
| SC-AI-05 | modified — bot appends growing strip then submits (server mocha) |
| SC-AI-07 | modified — full peek pacing vs empty-start strip (server mocha) |
| SC-AI-15 | covered (server mocha — bot does not pre-seed N empty frames) |

Related: Easy delays SC-AI-06; human strip rules `game/board` SC-BOARD-89…94.

## MODIFIED Requirements

### Requirement: Bot resolves open tasks correctly with visible place-by-place pacing

When an open-on-land task modal belongs to a bot seat, the server MUST resolve that task as **correct**. The bot MUST grow synced peek strip placements **one append at a time** in the bound task’s correct order, waiting a human-like delay sampled from the configured move-delay set before each append so non-owner clients can observe the assembly. After the last append, the bot MUST wait another independent sample from the same move-delay set, then submit via the same internal correct-path as human peek submit / correct resolve. The bot MUST NOT submit an incorrect answer as Easy policy. The bot MUST NOT rely on a pre-sized empty strip equal to the expected answer length. Human task rules and messages remain as in `game/board` / `game/move`.

#### Scenario [SC-AI-05]: Bot places peek answers one-by-one then submits correctly

- **GIVEN** a bot seat’s piece has opened a shared task modal for a bound task with at least two correct answer cards on its turn
- **WHEN** the bot peek controller runs
- **THEN** synced strip placements grow one correct card at a time with a move-delay wait before each append
- **AND** after the final append the bot waits another move-delay sample before correct submit
- **AND** the task resolves as correct for that bot seat with knowledge / cell outcomes on the existing correct-path

### Requirement: Bot move timing uses human-like delays

Before a bot performs a rescue, move, or return-from-finish on its turn, the server MUST wait a human-like delay sampled from a configured move-delay set. When a turn needs both a rescue and a subsequent board action, **each** of those actions MUST wait its own independent sample from the move-delay set. Delays MUST be chosen from a finite array (random pick), not a single fixed constant for every action. Canonical Easy array (design): `MOVE_DELAY_MS = [600, 900, 1100, 1400]`. The complete bot peek sequence (all append waits plus the final submit wait) MUST take longer than one typical single board-move wait from that same set.

#### Scenario [SC-AI-06]: Bot waits before moving

- **GIVEN** it becomes a bot seat’s turn with a legal board action available and no open task modal for that seat
- **WHEN** the bot is about to act
- **THEN** the action is not applied instantly at turn start
- **AND** the wait is drawn from the move-delay set

#### Scenario [SC-AI-07]: Full bot peek pacing exceeds one move delay

- **GIVEN** the configured Easy move-delay set and a bot peek whose correct strip has at least two cards
- **WHEN** the sum of the minimum append-and-submit waits for that peek is compared to one minimum move-delay sample
- **THEN** the full peek pacing lower bound exceeds one single move-delay sample
- **AND** the move-delay set contains more than one value for random selection

## ADDED Requirements

### Requirement: Bot peek starts from an empty strip

When a bot becomes the peek owner of a newly opened or reopened shared task modal, synced strip placements MUST start empty (length 0), matching human open rules in `game/board`. The bot controller MUST reach the correct final sequence solely by successive correct appends (plus the delayed submit), not by writing into pre-allocated empty indices equal to the task slot count.

#### Scenario [SC-AI-15]: Bot open does not pre-seed empty strip frames

- **GIVEN** a bot seat opens a shared task modal for a task with three correct answer cards
- **WHEN** the peek session is initialized for that bot
- **THEN** synced strip placements length is 0 before the first bot append
- **AND** after three paced appends the strip length is 3 in correct order before submit
