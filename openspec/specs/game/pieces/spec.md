# game/pieces Specification

## Purpose

Рассадка в room `tourist`: ёмкость `maxSeats` (2|3|4); новые seats только в фазе `waiting` (в `countdown`/`playing` joiner — spectator). У каждого seated уникальный вид туриста; **четыре одинаковые** фигурки создаются при переходе в `playing` (по одной на сторонах N/E/S/W на свободных стартовых клетках) — до этого на доске фишек нет. Личная полоса из четырёх слотов 1:1 с полевыми появляется после materialize (finished-слоты — `game/finish`). Фазы старта — `game/start`; таймеры хода — `game/move`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-PIECE-01 | covered (variable pcs, no sides) |
| SC-PIECE-02 | covered (kinds unique; pcs count) |
| SC-PIECE-03 | covered (map starts) |
| SC-PIECE-04 | covered |
| SC-PIECE-05 | covered (server mocha — full table seat without pieces until playing) |
| SC-PIECE-06 | covered-by-reuse (server mocha — spectator) |
| SC-PIECE-07 | covered (server mocha — leave in waiting reopens) |
| SC-PIECE-08 | covered (server mocha — leave in playing does NOT reopen) |
| SC-PIECE-09 | covered (N-slot strip) |
| SC-PIECE-10 | covered-by-reuse (client UX — spectator no strip) |
| SC-PIECE-11 | covered (server mocha — unexpected hold before start) |
| SC-PIECE-12 | covered (server mocha — unexpected hold after start) |
| SC-PIECE-13 | covered (server mocha — reconnect within grace) |
| SC-PIECE-14 | covered (server mocha — grace timeout in playing does not reopen) |
| SC-PIECE-15 | covered (server mocha — zero seated disposes room) |
| SC-PIECE-16 | covered (server mocha — sync offline + deadline) |
| SC-PIECE-17 | covered (client hasOwnPieces gate — no board pieces before playing) |
| SC-PIECE-18 | covered |
| SC-PIECE-19 | covered (server mocha — playing join is spectator) |
| SC-PIECE-20 | covered-by-reuse (server mocha — dispose) |
| SC-PIECE-21 | covered (server mocha — finished occupancy; no reopen after leave in playing) |
| SC-PIECE-22 | covered (client — localStorage token restores seat after browsing session end) |
| SC-PIECE-23 | covered (client — missing/invalid token = fresh joinById; seat only if waiting + capacity) |
| SC-PIECE-24 | covered (server mocha — trapped sync) |
| SC-PIECE-25 | covered (revised — floor+random all-jail) |
| SC-PIECE-26 | covered (server mocha — occupancy while trapped) |
| SC-PIECE-27 | covered (client UX — trapped piece still on board) |
| SC-PIECE-28 | covered (server mocha — leave clears holding) |
| SC-PIECE-31 | covered (client UX — grille on strip slots when trapped) |
| SC-PIECE-32 | covered (client UX — strip row vs 2×2 by width) |
| SC-PIECE-50 | covered (revised — min-distance floor + random) |
| SC-PIECE-51 | covered (touristsPerPlayer count) |
| SC-PIECE-52 | covered (client UX — strip slot count) |
| SC-PIECE-60 | `test/MyRoom.test.ts` — "SC-PIECE-60: second human cannot join AI room" |
| SC-PIECE-61 | `test/MyRoom.test.ts` — "SC-PIECE-61: creator reconnect restores human seat with bots" |

Related: map capacity — `lobby/rooms`; layout — `game/board`; strip HUD — `game/presence`; phase transition — `game/start`; turn timers — `game/move`; finish occupancy — `game/finish`; trap/rescue/all-jail — `game/move`; grille clear — `game/board`; AI join gate / bots — `game/ai`; AI dispose — `game/leave`.

## Requirements

### Requirement: Four pieces per seated player

While the start phase is `waiting` and fewer seated players exist than maxSeats, when an authenticated client joins, the server SHALL assign that client a unique tourist kind from `1`…`4` not used by any current seat and MUST NOT place pieces yet; pieces for those seats are created when playing begins per the materialize requirement. The number of pieces per seated player MUST equal the room map snapshot’s **touristsPerPlayer** (integer 1…4). All pieces of the same player MUST use that player’s tourist kind. Pieces MUST NOT use board side identities `N`/`E`/`S`/`W`. The assignment MUST be synchronized to all clients in the room. New seats MUST NOT be assigned while the phase is `countdown` or `playing` (see spectators requirement).

#### Scenario [SC-PIECE-01]: First join receives four pieces on all sides

- **GIVEN** a tourist room in phase `waiting` that has no seated players, free seat capacity, and map touristsPerPlayer=2
- **WHEN** an authenticated client joins the room
- **THEN** the client is assigned exactly one tourist kind from `1`…`4`
- **AND** the client has a seat with no pieces yet in synced state
- **AND** when the phase later becomes `playing`, that seat has exactly two pieces on distinct free start cells of the map snapshot
- **AND** every client in the room observes those pieces after materialize
- **AND** those pieces MUST NOT carry side identities N/E/S/W

#### Scenario [SC-PIECE-02]: Tourist kinds stay unique among players

- **GIVEN** a tourist room in phase `waiting` that already has one or more seated players and still has free seat capacity
- **WHEN** another authenticated client joins and receives a seat
- **THEN** the new tourist kind is not equal to any currently seated player’s kind
- **AND** when pieces exist for that seat, all of the new player’s pieces use that same new kind

#### Scenario [SC-PIECE-03]: Start cells lie on the assigned side and stay free

- **GIVEN** a tourist room that is materializing pieces at playing start for seated players
- **WHEN** seats are assigned pieces on map start cells
- **THEN** each piece’s row and column match a start cell of the map snapshot
- **AND** no two pieces in the room share the same row and column

#### Scenario [SC-PIECE-04]: Second player uses remaining cells on each side

- **GIVEN** a tourist room that entered `playing` with two seated players who received seats during `waiting`
- **WHEN** pieces are materialized for both seats
- **THEN** none of the second player’s cells equal any cell occupied by the first player

### Requirement: Materialize pieces when playing begins

When the start phase transitions from `countdown` to `playing`, the server SHALL place exactly `touristsPerPlayer` pieces for every seated player that does not yet have pieces, choosing free **start** cells from the map snapshot. Placement MUST follow the **min-distance floor + uniform random** rule in the added spawn requirement (not a deterministic maximize-only greedy). Opponent pieces MAY occupy any remaining free starts; own-piece separation under that floor is the primary rule. Unused free start cells of the map MAY remain empty. No two pieces in the room MAY share the same cell. Every client MUST observe those pieces in synced state as phase becomes `playing`.

#### Scenario [SC-PIECE-18]: Waiting seats receive pieces at playing

- **GIVEN** a tourist room that completed countdown with two or more seated players who had tourist kinds but no pieces during `waiting`/`countdown`
- **WHEN** the synchronized phase becomes `playing`
- **THEN** each of those seats has exactly touristsPerPlayer pieces on free map start cells
- **AND** no two pieces in the room share the same cell
- **AND** every client observes those pieces

### Requirement: Spectators and hard stop after four seated players

The room MUST allow clients beyond maxSeats connections. The room’s maxSeats MUST be one of 2, 3, or 4 as set at create. While the phase is `waiting` and the number of seated players is strictly less than maxSeats, joining authenticated clients MUST receive a seat and a tourist kind (pieces wait until playing begins). When seated count equals maxSeats, or when the phase is `countdown` or `playing`, joining clients MUST NOT receive a seat, kind, or pieces (spectators / guests). Filling the last free seat while phase is `waiting` triggers start countdown per `game/start` (this requirement does not itself define countdown). The legacy meaning of `started` as a permanent seating lock after exactly four seats MUST NOT apply; seating lock for newcomers is the non-`waiting` phase.

#### Scenario [SC-PIECE-05]: Fourth seated player starts the room

- **GIVEN** a tourist room in phase `waiting` whose maxSeats equals 4 and that has three seated players
- **WHEN** a fourth authenticated client joins and receives a seat
- **THEN** seated count equals maxSeats
- **AND** that seat has a tourist kind and no pieces yet
- **AND** subsequent joining clients receive no seat and no pieces
- **AND** start countdown begins per `game/start`

#### Scenario [SC-PIECE-06]: Fifth connection is a spectator

- **GIVEN** a tourist room that already has seated count equal to maxSeats
- **WHEN** another authenticated client joins
- **THEN** that client receives no tourist kind and no pieces
- **AND** existing seats and pieces remain unchanged

#### Scenario [SC-PIECE-19]: Mid-game join takes a free seat

- **GIVEN** a tourist room in phase `playing` with maxSeats 4 and two seated players
- **WHEN** another authenticated client joins
- **THEN** that client receives no seat, no tourist kind, and no pieces (spectator)
- **AND** existing seats and pieces remain unchanged

### Requirement: Leave before and after start

A **consented** leave by a seated player (intentional exit from the match UI back to the lobby) SHALL permanently remove that player’s seat and all pieces (if any). The tourist kind and occupied cells MUST return to the available pools whenever a seat is permanently removed, regardless of start phase. After that removal, if the phase is still `waiting` and seated count is again below maxSeats, a subsequent joiner MUST be allowed to receive a seat. If the phase is `countdown` or `playing`, a subsequent joiner MUST NOT receive a seat even when seated count is below maxSeats. An **unexpected** disconnect is governed by the reconnect grace requirement and MUST NOT be treated as an immediate consented leave. Ready marks of remaining seats are not cleared by this leave (see `game/start`). If seated count reaches zero, the room is disposed even if spectators remain (unchanged).

#### Scenario [SC-PIECE-07]: Leave before start frees kind and cells

- **GIVEN** a tourist room in phase `waiting` with at least one seated player
- **WHEN** that seated player performs a consented leave (intentional exit to the lobby)
- **THEN** that player’s seat is removed from synced state
- **AND** a subsequent joiner MAY receive the freed tourist kind and a seat while phase remains `waiting`

#### Scenario [SC-PIECE-08]: Leave after full table reopens seating

- **GIVEN** a tourist room in phase `playing` with maxSeats 4 and four seated players
- **WHEN** one seated player performs a consented leave (intentional exit to the lobby)
- **THEN** that player’s seat and pieces are removed from synced state
- **AND** a subsequent joiner receives no seat and no pieces while phase remains `playing`

#### Scenario [SC-PIECE-20]: Empty seated disposes room

- **GIVEN** a tourist room with exactly one seated player and any number of spectators
- **WHEN** that seated player permanently leaves
- **THEN** the room is disposed
- **AND** spectators do not keep the room alive

### Requirement: Unexpected disconnect grace and reconnect

When a seated player disconnects unexpectedly (for example page reload or network drop), the server MUST keep that seat and all pieces (if any) in synced state for a grace period of exactly **30 seconds** and MUST allow the same client session to reconnect into that seat within the grace. During the grace the seat MUST be marked offline with a synchronized reconnect deadline visible to all clients in the room. The same grace policy applies in any start phase. After grace timeout removes a seat, a subsequent joiner MAY receive a seat only while phase is `waiting` and capacity remains.

#### Scenario [SC-PIECE-11]: Unexpected disconnect before start holds the seat

- **GIVEN** a tourist room in phase `waiting` with at least one seated player who is marked connected
- **WHEN** that seated player disconnects unexpectedly
- **THEN** that player’s seat remains in synced state
- **AND** the seat is marked offline with a reconnect deadline 30 seconds from the disconnect
- **AND** other clients in the room observe the offline mark and deadline

#### Scenario [SC-PIECE-12]: Unexpected disconnect after start holds the seat

- **GIVEN** a tourist room in phase `playing` with seated count equal to maxSeats
- **WHEN** one seated player disconnects unexpectedly
- **THEN** that player’s seat and pieces remain in synced state
- **AND** the seat is marked offline with a reconnect deadline 30 seconds from the disconnect
- **AND** the room does not free that seat for a new joiner solely because of that disconnect (grace holds the seat)

#### Scenario [SC-PIECE-13]: Reconnect within grace restores the same seat

- **GIVEN** a seated player whose seat is held offline within the 30-second grace
- **WHEN** that client successfully reconnects before the deadline
- **THEN** the client occupies the same seat with the same tourist kind and pieces
- **AND** the seat is marked connected again
- **AND** other clients observe the seat as online

#### Scenario [SC-PIECE-14]: Grace timeout removes the seat

- **GIVEN** a seated player whose seat is held offline within the grace while phase is `playing`
- **WHEN** the 30-second grace expires without a successful reconnect
- **THEN** that player’s seat and pieces are removed from synced state
- **AND** kind and cells return to the available pools
- **AND** a subsequent joiner receives no seat while phase remains `playing`

### Requirement: Dispose when no seated players remain

After any permanent seat removal (consented leave or grace timeout), if the room has **zero** seated players left, the server SHALL close the room even if spectator clients are still connected. If at least one seated player remains, seated count is below maxSeats, and phase is `waiting`, a subsequent joiner MAY receive a seat. If phase is `countdown` or `playing`, a subsequent joiner MUST NOT receive a seat solely because capacity reopened.

#### Scenario [SC-PIECE-15]: Last seated removal closes the room with spectators present

- **GIVEN** a tourist room with exactly one seated player and at least one spectator
- **WHEN** that seated player permanently leaves (consented leave or grace timeout)
- **THEN** the room is closed
- **AND** remaining spectator clients are disconnected from that room

#### Scenario [SC-PIECE-16]: Seat connectivity is synchronized

- **GIVEN** a tourist room with at least one seated player
- **WHEN** that seat’s connected or offline-with-deadline status changes
- **THEN** every client in the room observes the updated connectivity fields for that seat in synced state

### Requirement: Client persists tourist reconnection credential

After a seated player successfully enters a tourist room, the client MUST persist that room’s Colyseus reconnection token and room id in **`localStorage`** (not session-only storage) so that returning to the Game screen after a full browser or tab restart within the server grace can restore the same seat. The client MUST clear that credential on a consented leave. A second browser tab sharing the same storage MAY use the token to reconnect and take over the seat. The lobby listing MUST NOT use this tourist credential store.

#### Scenario [SC-PIECE-22]: Token survives browser restart within grace

- **GIVEN** a seated player whose client has stored a tourist reconnection token for the current room in localStorage
- **WHEN** the browsing session ends (tab or browser closed) and the user reopens the Game for that room before the 30-second grace expires
- **THEN** the client reconnects using the stored token
- **AND** the player occupies the same seat with the same tourist kind and pieces
- **AND** the seat is marked connected again

#### Scenario [SC-PIECE-23]: Missing or invalid token is a fresh join

- **GIVEN** the user opens the Game for a tourist room without a valid stored reconnection token for that room (or reconnect with the stored token fails)
- **WHEN** the client joins that room
- **THEN** the join is treated as a fresh joinById (not a seat reclaim by user id)
- **AND** if phase is `waiting` and seated count is below maxSeats, the joiner MAY receive a new seat (tourist kind; pieces deferred until playing)
- **AND** if phase is `countdown` or `playing`, or seated count equals maxSeats, the joiner receives no seat (spectator only)
- **AND** any offline grace seat held for another session remains until reconnect or timeout independently

### Requirement: Board pieces and personal four-slot strip

All clients in the room SHALL see all current unfinished pieces on the Game board at their synced cells, using the tourist image for each piece’s kind. While a seated player has no pieces yet (phase `waiting` or `countdown`), no pieces for that seat MUST appear on the board. Finished pieces MUST NOT be rendered on the board (see `game/finish`). A seated client SHALL see a personal strip of exactly `touristsPerPlayer` slots once their pieces exist, corresponding one-to-one to that client’s pieces (same kind image). That strip MUST appear inside the bottom Game HUD panel (`game/presence`) beside the seated user’s own presence/budgets cluster and MUST NOT use a separate caption label such as «Мои туристы».

The strip MUST present interactive slots (not a compact status-only chip and not a picker menu). Each slot MUST reflect status: finish indicator when finished (`game/finish`); grille presentation when the piece is trapped. Until pieces exist, the seated client MUST NOT be shown the strip. The strip MUST remain visible for finished seats. The chrome MUST NOT show other players’ tourists. A spectator MUST NOT be shown that personal strip.

Activating an unfinished non-trapped slot MUST select that piece for move UX while applicable (`game/move`). Finished and trapped pieces MUST NOT be used for move selection (finished return flow is `game/finish`). Board piece click MUST still select without opening any menu. The Game UI MUST NOT use a picker menu opened from a compact chip.

On narrow viewports the strip MAY wrap or shrink slots so the own avatar cluster plus strip fit without relying on horizontal scrolling as the primary UX.

#### Scenario [SC-PIECE-09]: Seated client sees own four-slot strip

- **GIVEN** the user is on the Game screen as a seated player with touristsPerPlayer=3 pieces of one kind
- **WHEN** the game UI is shown
- **THEN** the bottom HUD panel shows three personal tourist slots after the user’s own presence/budgets cluster
- **AND** no compact chip-only chrome and no tourist picker menu are required to select a piece
- **AND** no separate «Мои туристы» caption labels that strip
- **AND** the strip does not display other players’ tourist kinds

#### Scenario [SC-PIECE-10]: Spectator sees pieces but no strip

- **GIVEN** the user is on the Game screen as a spectator while at least one seat exists
- **WHEN** the Game presence layout is shown
- **THEN** seated players’ unfinished pieces are visible on the board at their cells
- **AND** no personal tourist strip is shown for that user

#### Scenario [SC-PIECE-17]: No board pieces before playing

- **GIVEN** a tourist room in phase `waiting` or `countdown` with one or more seated players who have tourist kinds
- **WHEN** any client views the Game board
- **THEN** no tourist pieces for those seats are shown on the board
- **AND** when phase becomes `playing` and pieces are materialized, those pieces appear at their synced cells

#### Scenario [SC-PIECE-32]: Narrow width uses 2×2 strip

- **GIVEN** the seated user views Game at about 320 CSS pixels content width (or narrower about 300) with touristsPerPlayer=4
- **WHEN** the bottom HUD with own avatar and personal strip is shown
- **THEN** the tourist slots are laid out so the own avatar cluster plus strip fit without relying on horizontal scrolling as the primary UX
- **AND** when four slots are present they MAY use a 2×2 grid with slots smaller than the own avatar image

### Requirement: Trap grille mirrored on personal tourist chrome

When a seated user’s piece is trapped, the matching strip slot MUST show a grille presentation over that tourist (same asset family as the board grille). When the piece is freed, that grille presentation MUST clear. The chrome grille MUST use the same about **1000 ms** drop/rise timing as board revealed grilles (`game/board`).

#### Scenario [SC-PIECE-31]: Trapped side shows grille on strip slot

- **GIVEN** the user’s piece for side N is trapped and unfinished
- **WHEN** the user views the personal tourist strip
- **THEN** the N strip slot shows a grille over that tourist
- **AND** when that piece is no longer trapped, that grille presentation is cleared

### Requirement: Finished seats occupy capacity until leave

A seat that has finished all four pieces (`game/finish`) MUST continue to occupy one slot under `maxSeats` until that seat is permanently removed by consented leave or reconnect grace timeout. While phase is `countdown` or `playing`, a joining client MUST NOT receive a seat even when seated count is strictly less than maxSeats after counting finished seats.

#### Scenario [SC-PIECE-21]: Finished seats counted in occupancy

- **GIVEN** a tourist room in phase `playing` with `maxSeats` equal to 3, two finished seats, and one non-finished seat
- **WHEN** another authenticated client joins
- **THEN** that client receives no seat (spectator)
- **AND** after one finished seat permanently leaves, a subsequent joiner still receives no seat while phase remains `playing`

### Requirement: Trapped flag is synchronized on pieces

When a piece becomes trapped or freed, the server SHALL synchronize that trapped state to all clients in the room. Finished pieces MUST NOT be trapped. A trapped piece MUST remain unfinished and MUST keep its row and column until freed, returned-from elsewhere, or all-jail reset.

#### Scenario [SC-PIECE-24]: Clients observe trapped state

- **GIVEN** phase is `playing` and a piece just became trapped after landing on a grille
- **WHEN** synced state updates
- **THEN** every client observes that piece as trapped at its landing cell

#### Scenario [SC-PIECE-27]: Trapped tourist remains visible on the board

- **GIVEN** a piece is trapped
- **WHEN** clients render the board
- **THEN** that piece remains visible on its cell under/with the revealed grille presentation
- **AND** the piece is not treated as finished or off-board

### Requirement: Trapped pieces still occupy their cell

For move validation occupancy, a trapped unfinished piece MUST block its cell the same way as a free unfinished piece. Other pieces MUST NOT legally land on that cell while it remains occupied.

#### Scenario [SC-PIECE-26]: Occupancy blocks landing on trapped cell

- **GIVEN** a trapped unfinished piece occupies a cell and another unfinished piece is adjacent with steps available on its seat’s turn
- **WHEN** that other piece attempts to move onto the trapped piece’s cell
- **THEN** the server rejects the move

### Requirement: All-jail places one piece per side on free starts

On all-jail reset for a seat, each of that seat’s pieces MUST be placed on a free start cell of the map snapshot using the **same min-distance floor + uniform random** rule as materialize. Pieces MUST be free (not trapped) after placement. Side identities MUST NOT be used.

#### Scenario [SC-PIECE-25]: Reset uses each side’s free start cells

- **GIVEN** a seated player triggers all-jail reset with touristsPerPlayer=2
- **WHEN** the server places the pieces
- **THEN** both pieces occupy distinct free map start cells
- **AND** none share a cell with another unfinished piece
- **AND** none remain trapped
- **AND** placement follows the same floor+random rule as materialize

### Requirement: Own pieces use min-distance floor and random among feasible starts

When materializing (or all-jail resetting) multiple pieces for one seat on free map start cells, the server MUST:

1. Let `maxPair` be the maximum Chebyshev distance between any two currently free start cells available for placement.
2. Let `floor` start at `ceil(maxPair / 2)`.
3. Sequentially pick each next own piece cell by taking the free starts whose minimum Chebyshev distance to already chosen **own** cells for this seat is ≥ `floor`, choosing **uniformly at random** among those candidates.
4. If no candidate exists at the current `floor`, decrease `floor` by 1 and retry until a cell can be chosen (down to `floor = 0`, which allows any remaining free start).

The placement MUST NOT be a deterministic maximize-only greedy that always yields the same corner pair when ties exist. Across repeated materializes with the same free-start set and `touristsPerPlayer ≥ 2`, outcomes MAY differ.

#### Scenario [SC-PIECE-50]: Own pieces keep a distance floor then randomize

- **GIVEN** a map snapshot with at least four free start cells whose maxPair Chebyshev distance is 6 and touristsPerPlayer=2 for one seated player at materialize
- **WHEN** the server places that seat’s two pieces
- **THEN** the Chebyshev distance between the two cells is at least `ceil(6 / 2) = 3` when such a pair exists among free starts
- **AND** the chosen pair is not required to be a unique maximum-distance pair
- **AND** a later independent materialize with the same free starts MAY select a different pair that still meets the floor

#### Scenario [SC-PIECE-51]: Piece count follows touristsPerPlayer

- **GIVEN** a room whose map snapshot has touristsPerPlayer=3 and two seated players who waited without pieces
- **WHEN** phase becomes `playing`
- **THEN** each of those seats has exactly three pieces
- **AND** no piece carries a side identity N/E/S/W

#### Scenario [SC-PIECE-52]: Strip slot count follows touristsPerPlayer

- **GIVEN** touristsPerPlayer=1 for the local seated user with pieces materialized
- **WHEN** the bottom HUD strip is shown
- **THEN** exactly one personal tourist slot is shown

### Requirement: Permanent leave clears that seat’s holding grilles

When a seated player is permanently removed (consented leave or reconnect grace timeout), the server SHALL clear every holding grille cell that was holding one of that seat’s trapped unfinished pieces before the seat is deleted. Those grilles MUST become spent (removed from synced holding state, no re-arm this match). Other seats’ holding and all still-hidden grilles MUST NOT be cleared by this leave. Unexpected disconnect during reconnect grace MUST NOT clear holding while the seat and pieces remain.

#### Scenario [SC-PIECE-28]: Leave removes orphan holding grilles

- **GIVEN** phase is `playing` and a seated player has at least one trapped unfinished piece under a revealed holding grille
- **WHEN** that player permanently leaves the room
- **THEN** that player’s seat and pieces are removed per existing leave rules
- **AND** each former holding grille of those trapped cells is cleared from synced holding state
- **AND** other seats’ holding grilles remain if still trapping their pieces

### Requirement: AI opponent rooms reject additional human join and spectators

While a tourist room is in **effective AI mode** (`opponentMode: 'ai'` and `maxSeats` ≥ 2), the server MUST NOT assign a seat to any client other than the creating human (including reconnect of that human within grace). Additional authenticated clients MUST NOT remain as spectators in that room: join attempts by other clients MUST be rejected (throw / hard deny — not the silent spectator path used for full people tables). Bot seats still count toward `maxSeats` occupancy for start and turn rules and MUST sync `isBot: true`. Coerced solo (`maxSeats` 1) keeps today’s people seating/spectator rules.

#### Scenario [SC-PIECE-60]: Second human cannot join AI room as seat or spectator

- **GIVEN** an effective-AI tourist room already seating the creator human and bot seats up to maxSeats
- **WHEN** a different authenticated client attempts to join that room by id
- **THEN** the join is rejected without granting a seat
- **AND** the joiner does not remain as a spectator in the room

#### Scenario [SC-PIECE-61]: Creator reconnect restores human seat

- **GIVEN** an effective-AI tourist room where the creator human seat is offline within reconnect grace
- **WHEN** that same client reconnects within grace
- **THEN** the human seat is restored as today
- **AND** bot seats remain occupied with isBot true
