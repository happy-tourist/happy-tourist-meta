# Delta: game/ai

Easy center-race: при равном сокращении Chebyshev к центру предпочитать still-present task (ортогональ и диагональ). Остальное AI (create, delays, peek pacing, return-when-stuck) — main `game/ai`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-AI-03 | covered-by-reuse — rescue then board action (unchanged body) |
| SC-AI-04 | modified — center approach; ties prefer task among equal reductions |
| SC-AI-13 | covered-by-reuse — random free piece pick (unchanged body) |
| SC-AI-16 | covered (server mocha — botEasy equal-best prefer task) |

## ADDED Requirements

### Requirement: Easy center-approach ties prefer still-present task cells

When the Easy bot chooses a legal neighbor move that reduces Chebyshev distance to the nearest center cell, and **two or more** legal neighbors share that **same best** reduced distance (orthogonal or diagonal — the ordinary 8-neighbor move set), the bot MUST prefer a destination that is a **still-present task cell** (`isTask` and not removed) over a non-task cell among those ties. If several still-present task cells share the best distance, the bot MAY break ties arbitrarily among those task cells. If no still-present task cell is among the equal-best reductions, ties MAY break arbitrarily among the equal-best cells (unchanged). This preference MUST NOT override choosing a stronger (strictly smaller) center distance when one exists. Knowledge-farming MUST NOT become the primary Easy policy.

#### Scenario [SC-AI-16]: Equal center reduction prefers still-present task

- **GIVEN** a bot seat’s free unfinished piece has at least two legal neighbor moves that reduce Chebyshev distance to the nearest center by the same best amount
- **AND** at least one of those equal-best destinations is a still-present task cell and at least one is not
- **WHEN** the Easy center-approach picker selects a move for that piece
- **THEN** the chosen destination is a still-present task cell among those equal-best options
- **AND** the bot does not pick a non-task equal-best cell while a task equal-best cell remains available

## MODIFIED Requirements

### Requirement: Easy bot advances all tourists toward center

While phase is `playing` and it is a bot seat’s turn, the server MUST drive that seat’s board play under one **Easy** difficulty whose goal is to finish **all** of that seat’s tourists on center cells. Before the board action, the bot MUST perform a free own rescue when legal. When at least one own unfinished piece is free (not trapped), the bot MUST choose among those free pieces **uniformly at random** each turn and MUST take a legal move that reduces Chebyshev distance to the nearest center cell when such a move exists. Among legal neighbors that share the **same best** reduced distance, the bot MUST prefer a still-present task cell when one exists among those ties (see ADDED requirement); otherwise ties MAY break arbitrarily. The bot MUST NOT treat knowledge-farming or cut pressure as the primary Easy policy in this capability. Bots MUST NOT cooperate as a team against the human. Harder difficulties and full optimal search MUST NOT be required.

#### Scenario [SC-AI-03]: Bot rescues then takes a board action

- **GIVEN** it is a bot seat’s turn, that seat has a trapped own piece with a legal free own rescue, and a legal move exists afterward
- **WHEN** the bot controller acts for that turn
- **THEN** the bot waits a move-delay sample, performs the rescue before spending its board action
- **AND** then waits another move-delay sample and performs one legal move or (only if stuck — see return requirement) return-from-finish

#### Scenario [SC-AI-04]: Bot prefers center progress over idle timeout

- **GIVEN** it is a bot seat’s turn with at least one free unfinished own piece that has a legal neighbor closer to center, and no pending open task modal for that seat
- **WHEN** the bot controller chooses a board action
- **THEN** the bot submits a legal move that reduces distance to center rather than waiting for turn-deadline expiry as its only strategy
- **AND** the choice is not a random no-op away from center when a closer-to-center step exists

#### Scenario [SC-AI-13]: Among free pieces, board pick is random over piece ids

- **GIVEN** a bot seat has two or more free unfinished pieces each with at least one legal move
- **WHEN** the Easy picker selects which piece to move across many independent draws with a deterministic RNG sequence that visits multiple buckets
- **THEN** more than one distinct piece id is selected across those draws
- **AND** no piece id is hard-coded as always preferred while others remain free
