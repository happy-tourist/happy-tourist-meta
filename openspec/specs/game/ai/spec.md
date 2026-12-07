# game/ai Specification

## Purpose

Режим партии против AI в room `tourist`: один человек и synthetic bot seats до `maxSeats`, Easy-соперники со стремлением провести всех туристов к центру, human-like задержками и видимым пошаговым сбором верного ответа в peek; без отдельных клиентских процессов ботов.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-AI-01 | `test/MyRoom.test.ts` — "SC-AI-01: four-seat AI room seats one human and three bots" |
| SC-AI-02 | `test/MyRoom.test.ts` — "SC-AI-02 / SC-AI-10: maxSeats 1 coerces away from effective AI" |
| SC-AI-03 | `test/MyRoom.test.ts` — "SC-AI-03: bot rescues then moves after separate move-delays" |
| SC-AI-04 | modified — center approach; ties prefer task among equal reductions; `test/MyRoom.test.ts` — "SC-AI-04: bot submits a legal board action well before turn deadline"; `test/botEasy.test.ts` — "SC-AI-04: pickBestBoardAction prefers center approach over idle side wander" |
| SC-AI-05 | modified — bot appends growing strip then submits (`test/MyRoom.test.ts`) |
| SC-AI-06 | `test/MyRoom.test.ts` — "SC-AI-06: bot waits a move-delay before board action" |
| SC-AI-07 | modified — full peek pacing vs empty-start strip (`test/botEasy.test.ts`) |
| SC-AI-08 | `test/MyRoom.test.ts` — "SC-AI-08: bot seats stay connected without reconnect grace" |
| SC-AI-09 | `test/MyRoom.test.ts` — "SC-AI-09: omitted opponentMode is people (no bots)" |
| SC-AI-10 | `test/MyRoom.test.ts` — "SC-AI-02 / SC-AI-10: maxSeats 1 coerces away from effective AI" |
| SC-AI-11 | `test/botEasy.test.ts` — "SC-AI-11: return forbidden while a free unfinished piece can move" |
| SC-AI-12 | modified — stuck return only reachable if turn is kept; `test/botEasy.test.ts` — "SC-AI-12: when stuck, return prefers task cell" |
| SC-AI-13 | `test/botEasy.test.ts` — "SC-AI-13: among free pieces, board pick is random over piece ids" |
| SC-AI-14 | `test/botEasy.test.ts` — "SC-AI-14: when stuck without task return, prefer nearer-to-task cell" |
| SC-AI-15 | covered (server mocha — bot does not pre-seed N empty frames) |
| SC-AI-16 | covered (server mocha — botEasy equal-best prefer task) |
| SC-AI-17 | covered (server mocha — bot stuck+return keeps turn and returns) |

Related: create / listing — `lobby/rooms`; fill seats / countdown — `game/start`; presence label — `game/presence`; seating / join gate — `game/pieces`; dispose on human leave — `game/leave`; turn / peek rules for humans unchanged — `game/move` / `game/board`; cut / knowledge rules unchanged — `game/finish`; human strip rules — `game/board` SC-BOARD-89…94.

## Requirements

### Requirement: Create option opponentMode selects AI vs people

Create options for room `tourist` MUST accept `opponentMode` with values `'people' | 'ai'`. When the option is omitted or any other value, the server MUST treat the room as `'people'` (backward compatible with today’s create). **Effective AI mode** MUST mean `opponentMode === 'ai'` **and** `maxSeats` ≥ 2. When `maxSeats` equals 1, the server MUST coerce to effective people/solo: no bot seats, no AI unlist/private gate, no AI-only join deny — even if the client sent `opponentMode: 'ai'`.

#### Scenario [SC-AI-09]: Omitted opponentMode is people

- **GIVEN** an authenticated client creates a tourist room without opponentMode and with maxSeats ≥ 2
- **WHEN** the room is created
- **THEN** the room is effective people mode
- **AND** no bot seats are spawned

#### Scenario [SC-AI-10]: MaxSeats one coerces away from effective AI

- **GIVEN** an authenticated client creates a tourist room with maxSeats 1 and opponentMode `ai`
- **WHEN** the creator is seated
- **THEN** the room is effective people/solo (no bots)
- **AND** AI unlist / AI join-deny gates do not apply beyond normal solo seating

### Requirement: AI opponent mode fills remaining seats with bots

When a `tourist` room is in **effective AI mode**, the server MUST seat the creating authenticated human client and MUST fill every remaining seat up to `maxSeats` with **bot seats** that count toward occupancy the same as human seats. Each bot seat MUST sync `isBot: true` (human seats `isBot: false`). Bot seats MUST NOT be backed by separate Colyseus client connections. Synthetic seat map keys MAY use a stable `bot:N` form; they MUST participate in turn order like human sessionIds. Each bot seat MUST receive a unique `touristId` from the same `1…4` pool used for human seats (no duplicate kinds at the table). Board/peek mutations for bots MUST go through the same sessionId-scoped authoritative helpers as human message handlers (no fake `Client`).

#### Scenario [SC-AI-01]: Four-seat AI room seats one human and three bots

- **GIVEN** an authenticated client creates a tourist room with opponentMode `ai` and maxSeats 4
- **WHEN** the creator is seated
- **THEN** the room has exactly four seats
- **AND** exactly one seat is the human creator with isBot false
- **AND** the other three seats are bot seats with isBot true and without separate client connections

#### Scenario [SC-AI-02]: Single-seat create ignores AI mode for bots

- **GIVEN** an authenticated client creates a tourist room with maxSeats 1 and opponentMode `ai`
- **WHEN** the creator is seated
- **THEN** the room has exactly one human seat
- **AND** no bot seats exist
- **AND** unlist / AI join-deny gates do not apply (same coerce as SC-AI-10)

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

### Requirement: Bot peek starts from an empty strip

When a bot becomes the peek owner of a newly opened or reopened shared task modal, synced strip placements MUST start empty (length 0), matching human open rules in `game/board`. The bot controller MUST reach the correct final sequence solely by successive correct appends (plus the delayed submit), not by writing into pre-allocated empty indices equal to the task slot count.

#### Scenario [SC-AI-15]: Bot open does not pre-seed empty strip frames

- **GIVEN** a bot seat opens a shared task modal for a task with three correct answer cards
- **WHEN** the peek session is initialized for that bot
- **THEN** synced strip placements length is 0 before the first bot append
- **AND** after three paced appends the strip length is 3 in correct order before submit

### Requirement: Bots stay connected; bots alone do not keep the room

Bot seats MUST remain treated as connected for gameplay (no reconnect grace for bots). For dispose rules in effective AI mode (`game/leave` SC-LEAVE-20…22): after the sole human has permanently left, remaining bot seats MUST NOT keep the room alive — the server MUST dispose immediately even though bot seats are still present in state until dispose.

#### Scenario [SC-AI-08]: Bot seat does not enter reconnect grace

- **GIVEN** an effective-AI tourist room in phase `playing` with bot seats
- **WHEN** gameplay continues without a human disconnect path for those bots
- **THEN** bot seats remain eligible connected seats for turns
- **AND** bots do not arm human reconnect-grace timers
