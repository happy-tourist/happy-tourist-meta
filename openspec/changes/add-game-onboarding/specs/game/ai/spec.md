# Delta: game/ai

Боты не продолжают ход/peek во время обучающей паузы (`game/move` / `game/onboarding`).

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-AI-03 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-AI-04 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-AI-13 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-AI-20 | pending — server mocha bots idle during training pause |

## ADDED Requirements

### Requirement: Bots idle during training pause

While a training pause is active in an effective AI tourist room, the server MUST NOT schedule or execute bot moves, bot rescues, bot returns, or bot peek place/submit steps. In-flight bot delay timers MUST be cancelled or generation-gated on pause start so a timer armed before the pause MUST NOT fire a bot action during the pause. When the pause clears, bot turn logic MUST resume for the current bot seat if it is still that seat’s turn (re-schedule under existing AI rules).

#### Scenario [SC-AI-20]: No bot action during training pause

- **GIVEN** an effective AI room with a training pause active
- **AND** it would otherwise be a bot seat’s turn or mid-peek
- **WHEN** the pause remains active
- **THEN** no bot board or peek action is applied
- **AND** after pause end, bot play may continue under existing AI rules

## MODIFIED Requirements

### Requirement: Easy bot advances all tourists toward center

While phase is `playing` and it is a bot seat’s turn **and no training pause is active**, the server MUST drive that seat’s board play under one **Easy** difficulty whose goal is to finish **all** of that seat’s tourists on center cells. Before the board action, the bot MUST perform a free own rescue when legal. When at least one own unfinished piece is free (not trapped), the bot MUST choose among those free pieces **uniformly at random** each turn and MUST take a legal move that reduces Chebyshev distance to the nearest center cell when such a move exists. Among legal neighbors that share the **same best** reduced distance, the bot MUST prefer a still-present task cell when one exists among those ties (main equal-best task prefer); otherwise ties MAY break arbitrarily. The bot MUST NOT treat knowledge-farming or cut pressure as the primary Easy policy in this capability. Bots MUST NOT cooperate as a team against the human. Harder difficulties and full optimal search MUST NOT be required. While a training pause is active, bot drive/schedule MUST follow the training-pause idle requirement above (no board/peek actions until pause clears).

#### Scenario [SC-AI-03]: Bot rescues then takes a board action

- **GIVEN** it is a bot seat’s turn, that seat has a trapped own piece with a legal free own rescue, and a legal move exists afterward
- **AND** no training pause is active
- **WHEN** the bot controller acts for that turn
- **THEN** the bot waits a move-delay sample, performs the rescue before spending its board action
- **AND** then waits another move-delay sample and performs one legal move or (only if stuck — see return requirement) return-from-finish

#### Scenario [SC-AI-04]: Bot prefers center progress over idle timeout

- **GIVEN** it is a bot seat’s turn with at least one free unfinished own piece that has a legal neighbor closer to center, and no pending open task modal for that seat
- **AND** no training pause is active
- **WHEN** the bot controller chooses a board action
- **THEN** the bot submits a legal move that reduces distance to center rather than waiting for turn-deadline expiry as its only strategy
- **AND** the choice is not a random no-op away from center when a closer-to-center step exists

#### Scenario [SC-AI-13]: Among free pieces, board pick is random over piece ids

- **GIVEN** a bot seat has two or more free unfinished pieces each with at least one legal move
- **AND** no training pause is active
- **WHEN** the Easy picker selects which piece to move across many independent draws with a deterministic RNG sequence that visits multiple buckets
- **THEN** more than one distinct piece id is selected across those draws
- **AND** no piece id is hard-coded as always preferred while others remain free
