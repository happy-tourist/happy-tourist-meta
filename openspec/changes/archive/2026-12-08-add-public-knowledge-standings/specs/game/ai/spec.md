# Delta: game/ai

Easy center-race: при равном сокращении Chebyshev к центру предпочитать still-present task (ортогональ и диагональ). Return-when-stuck требует, чтобы all-jail **не** забирал ход при легальном return (`game/move` SC-MOVE-126). Остальное AI (create, delays, peek pacing) — main `game/ai`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-AI-03 | covered-by-reuse — rescue then board action (unchanged body) |
| SC-AI-04 | modified — center approach; ties prefer task among equal reductions |
| SC-AI-12 | modified — stuck return only reachable if turn is kept |
| SC-AI-13 | covered-by-reuse — random free piece pick (unchanged body) |
| SC-AI-16 | covered (server mocha — botEasy equal-best prefer task) |
| SC-AI-17 | covered (server mocha — bot stuck+return keeps turn and returns) |

## ADDED Requirements

### Requirement: Easy center-approach ties prefer still-present task cells

When the Easy bot chooses a legal neighbor move that reduces Chebyshev distance to the nearest center cell, and **two or more** legal neighbors share that **same best** reduced distance (orthogonal or diagonal — the ordinary 8-neighbor move set), the bot MUST prefer a destination that is a **still-present task cell** (`isTask` and not removed) over a non-task cell among those ties. If several still-present task cells share the best distance, the bot MAY break ties arbitrarily among those task cells. If no still-present task cell is among the equal-best reductions, ties MAY break arbitrarily among the equal-best cells (unchanged). This preference MUST NOT override choosing a stronger (strictly smaller) center distance when one exists. Knowledge-farming MUST NOT become the primary Easy policy.

#### Scenario [SC-AI-16]: Equal center reduction prefers still-present task

- **GIVEN** a bot seat’s free unfinished piece has at least two legal neighbor moves that reduce Chebyshev distance to the nearest center by the same best amount
- **AND** at least one of those equal-best destinations is a still-present task cell and at least one is not
- **WHEN** the Easy center-approach picker selects a move for that piece
- **THEN** the chosen destination is a still-present task cell among those equal-best options
- **AND** the bot does not pick a non-task equal-best cell while a task equal-best cell remains available

### Requirement: Easy bot keeps turn to return when stuck behind grille

When it becomes a bot seat’s turn and every unfinished bot piece remains trapped after grille ticks, but at least one finished bot piece has a legal return cell, the room MUST keep that bot as current turn (no all-jail skip — `game/move`) and the Easy controller MUST perform `returnFromFinish` as its board action after a move-delay sample (same stuck-return picker as main `SC-AI-12`).

#### Scenario [SC-AI-17]: Bot become-current with legal return performs return

- **GIVEN** a bot seat is fully unfinished-trapped with remainingTurns > 1 after ticks, has a finished piece with a legal return cell, another eligible seat exists, and it becomes the bot’s turn
- **WHEN** the Easy bot controller runs for that turn
- **THEN** the bot remains current turn long enough to act (no all-jail skip away from the bot solely because unfinished pieces are trapped)
- **AND** the bot submits a legal `returnFromFinish` after a move-delay sample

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

### Requirement: Easy bot returns from finish only when stuck

The bot MUST NOT return a finished piece to the board while any own unfinished free piece still has a legal board move available. Return-from-finish MUST be allowed only when the seat has no legal move among unfinished pieces (typically all unfinished are trapped) and at least one finished piece has a legal return cell. The room MUST NOT all-jail-skip that seat away while such a legal return exists (`game/move` / `SC-MOVE-126`). When returning, the bot MUST prefer a legal still-present task cell; if none, a legal cell with minimal Chebyshev distance to the nearest remaining task cell; ties MAY break arbitrarily among equal best cells.

#### Scenario [SC-AI-11]: Return forbidden while a free unfinished piece can move

- **GIVEN** a bot seat has at least one free unfinished piece with a legal move and also has a finished piece with a legal return cell
- **WHEN** the Easy picker chooses a board action
- **THEN** the chosen action is a move of a free unfinished piece
- **AND** the action is not return-from-finish

#### Scenario [SC-AI-12]: When stuck, return prefers task cell

- **GIVEN** a bot seat’s unfinished pieces are all trapped with no legal unfinished move, and a finished piece has legal return cells including at least one still-present task cell, and the bot holds the current turn
- **WHEN** the Easy picker chooses a board action
- **THEN** the bot chooses return-from-finish onto a still-present task cell

#### Scenario [SC-AI-14]: When stuck without task return, prefer nearer-to-task cell

- **GIVEN** a bot seat’s unfinished pieces are all trapped with no legal unfinished move, no legal return lands on a still-present task cell, and legal ring cells exist at different Chebyshev distances to the nearest remaining task
- **WHEN** the Easy picker chooses return-from-finish
- **THEN** it selects a legal cell among those with minimal distance to that nearest task
