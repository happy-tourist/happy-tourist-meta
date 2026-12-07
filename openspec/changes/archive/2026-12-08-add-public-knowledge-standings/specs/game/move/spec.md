# Delta: game/move

Публичная синхронизация carried/delivered и race-to-score timestamp для таблицы мест. All-jail auto-skip: только когда у seat нет board action (все unfinished trapped **и** нет легального return-from-finish). Client: local board-action spent также сбрасывается при re-arm `turnUntil` на том же seat (мгновенный skip-back). Экономика начисления (difficulty → piece → transfer на finish) без изменений — см. main `game/move` / `game/finish`. Return-when-stuck UX бота — `game/ai`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-MOVE-110 | modified — spent stays for same turnUntil; clear paths documented |
| SC-MOVE-114 | covered-by-reuse — push rejected (unchanged body in MODIFIED block) |
| SC-MOVE-116 | modified — correct grant is public on piece |
| SC-MOVE-119 | modified — all-jail skip requires no legal return |
| SC-MOVE-124 | modified — become-current skip gated on no legal return |
| SC-MOVE-126 | covered (server mocha — stuck + legal return keeps turn) |
| SC-MOVE-127 | covered (server mocha — stuck + no legal return skips + toast) |
| SC-MOVE-128 | covered (client vitest — re-armed turnUntil clears local spent) |
| SC-MOVE-130 | covered (server mocha + client vitest — public carried + delivered sync) |
| SC-MOVE-131 | covered (server mocha — deliveredAt updates on bank) |
| SC-MOVE-132 | covered (server mocha + client vitest — equal delivered → earlier deliveredAt) |
| SC-MOVE-133 | covered (server mocha + client vitest — later bank overtakes finished seat) |
| SC-MOVE-134 | covered (server mocha + client vitest — all-zero delivered uses join/Map order) |

## ADDED Requirements

### Requirement: Public knowledge sync for all seats

While phase is `playing`, every connected client in the room (seated and spectator) MUST observe each unfinished piece’s **carried knowledge** and each seat’s **delivered knowledge** via synchronized public room state (not an owner-only private score channel). Correct task solve MUST increase that piece’s public carried knowledge by the task difficulty. When a piece finishes and transfers knowledge (`game/finish`), public carried for that piece MUST become 0 and the seat’s public delivered MUST increase by the transferred amount. Wrong answers MUST NOT change public knowledge. The private room message `knowledge` MAY still carry `outcome` (`finish` \| `cut`) and optional owner write-through scores, but **schema fields are authoritative** for score visibility; other seats MUST NOT need that private payload to see scores.

#### Scenario [SC-MOVE-130]: Opponents see carried and delivered updates

- **GIVEN** two seated players A and B in phase `playing`, and A’s unfinished piece has public carried 0 and A’s delivered 0
- **WHEN** A correctly solves a difficulty-2 task with that piece, then finishes that piece onto a center cell
- **THEN** every connected client (including B and any spectator) observes that piece’s carried become 2 after the solve
- **AND** after the finish observes that piece’s carried 0 and A’s delivered 2

### Requirement: Race-to-score timestamp for standings ties

Whenever a seat’s public **delivered** knowledge increases to a new positive value, the server MUST set that seat’s synchronized **`deliveredAt`** to server Unix ms (`Date.now()`) for the new total. Standings among seated players MUST be computed from public schema (client helper / shared pure function — **no** separate ranked schema array): order by **delivered descending**; when two seats share the same delivered value and both have `deliveredAt > 0`, the seat whose `deliveredAt` is **earlier** MUST rank higher. Seats still with delivered 0 MUST rank below any positive delivered; among all-zero delivered, **earlier seats Map insertion order** (room join order; same sequence as server room-private `turnOrder`) MUST break ties — no extra join-order schema field. Standings MUST include every currently seated player (human or bot; finished, cut, or still eligible). Carried knowledge MUST NOT change standings order.

#### Scenario [SC-MOVE-131]: Delivered-at advances when knowledge is banked

- **GIVEN** seat A has public delivered 4 and `deliveredAt` T0 > 0
- **WHEN** A finishes a piece that banks 2 knowledge so delivered becomes 6
- **THEN** every connected client observes A’s public delivered 6
- **AND** A’s public `deliveredAt` is a new server timestamp strictly after T0

#### Scenario [SC-MOVE-132]: Equal delivered prefers earlier deliveredAt

- **GIVEN** seat A has delivered 4 and seat B has delivered 4, and A’s `deliveredAt` is earlier than B’s
- **WHEN** any client computes standings from public state
- **THEN** A ranks above B
- **AND** carried amounts on unfinished pieces do not reorder them

#### Scenario [SC-MOVE-133]: Later bank can overtake a finished seat

- **GIVEN** seat A is fully finished with delivered 10, and seat B is still eligible with delivered 8
- **WHEN** B finishes a piece that banks 3 knowledge so B’s delivered becomes 11
- **THEN** standings place B above A
- **AND** every connected client can observe the new order from public state

#### Scenario [SC-MOVE-134]: All-zero delivered uses join order

- **GIVEN** seats A then B joined in that order, both still have public delivered 0
- **WHEN** any client computes standings from public state
- **THEN** A ranks above B
- **AND** neither seat has a positive `deliveredAt`

### Requirement: All-jail skip only when no board action remains

When a seated player’s unfinished pieces are all trapped, the server MUST still apply grille remainingTurns ticks on become-current and MUST NOT teleport those pieces. Auto-skip of the current turn (`allJailSkip` toast when `countEligible() ≥ 2`, then advance) MUST run only when that seat **also** has **no** legal `returnFromFinish` (no finished own piece with at least one legal free ring cell). If all unfinished are trapped **and** a legal return exists, the server MUST **keep** the current turn on that seat, MUST NOT broadcast `allJailSkip`, and MUST allow that seat to spend its board action on return (human or bot). After a trapping land that already spent this turn’s board action, the turn MUST still advance on land-settle even if finished pieces exist (one board action per turn). When fewer than two eligible seats remain, `allJailSkip` MUST NOT fire (`SC-MOVE-125` unchanged).

#### Scenario [SC-MOVE-126]: Stuck with legal return keeps the turn

- **GIVEN** seat A has every unfinished piece trapped with remainingTurns > 1 after become-current ticks, seat A has at least one finished piece with a legal return ring cell, seat B remains eligible, and it becomes A’s turn
- **WHEN** the server evaluates all-jail skip for A
- **THEN** A remains the current turn
- **AND** no `allJailSkip` signal is broadcast
- **AND** A may legally submit `returnFromFinish` during this turn

#### Scenario [SC-MOVE-127]: Stuck without legal return still skips

- **GIVEN** seat A has every unfinished piece trapped with remainingTurns > 1 after become-current ticks, A has no legal return (no finished piece or no free legal ring cell), and seat B remains eligible
- **WHEN** it becomes A’s turn and the server evaluates all-jail skip
- **THEN** the current turn advances to an eligible seat other than A
- **AND** every connected client receives the `allJailSkip` signal
- **AND** A’s pieces remain trapped (no teleport)

### Requirement: Local board-action spent clears on re-armed turn deadline

After the client sets its local board-action spent flag from a successful own `move` or `returnFromFinish` send, it MUST clear that flag when synchronized `currentTurnSessionId` leaves the local seat (**existing**). It MUST **also** clear that flag when synchronized `turnUntil` changes to a **new** armed deadline value while the local seat **remains** current (become-current re-grant after an all-jail skip chain that never left the seat on the observed wire). Countdown presentation MUST NOT clear spent by merely ticking within the same armed `turnUntil`. After such a clear, own unfinished free piece select / move / return / rescue affordances MUST work again for the new turn grant.

#### Scenario [SC-MOVE-128]: Same-seat skip-back clears spent via turnUntil

- **GIVEN** it is the local seated player’s turn, they successfully sent a move so local board-action spent is set, then the server advances through another eligible seat that is immediately all-jail-skipped so the observed `currentTurnSessionId` never leaves the local seat, and synchronized `turnUntil` is re-armed to a new deadline
- **WHEN** the client applies that `turnUntil` change while still current
- **THEN** the local board-action spent flag is cleared
- **AND** the player can again select an own unfinished free tourist and submit a board action

## MODIFIED Requirements

### Requirement: One board move or return per turn

While phase is `playing` and it is a non-finished seated player’s turn, that seat MAY perform unlimited **own** rescues of adjacent trapped own pieces, then MUST perform at most **one** board action that relocates a piece: a legal **move** or a legal **return-from-finish**. The server MUST reject a second move or return in the same turn. There is no end-turn message. There is no steps or peeks budget. Push intents MUST be rejected. After the client successfully **sends** an own `move` or `returnFromFinish` this turn (`sendMove` / `sendReturnFromFinish` returned true — optimistic mirror of server `boardActionUsed`; no public schema field and no per-move ack), it MUST locally disable further move/return/rescue send affordances until either (a) the synchronized current seat is no longer that player, or (b) synchronized `turnUntil` is re-armed to a new deadline while that player remains current (same-seat re-grant / `SC-MOVE-128`). Shared-modal `peekPlace` / `peekSubmit` remain allowed while the land-opened task modal is open. The client MAY clear the local spent flag early if, after board-pipeline settle, the piece never left its origin and no land modal opened (silent reject recovery).

#### Scenario [SC-MOVE-110]: Second move in same turn rejected

- **GIVEN** it is a seated player’s turn and that seat has already completed one successful move this turn whose open-on-land pipeline has settled without ending the turn yet solely due to an open task modal (client local board-action spent is set from the successful send) and synchronized `turnUntil` has **not** been re-armed
- **WHEN** that player attempts another move before the turn advances
- **THEN** the server rejects the second move
- **AND** piece positions from the first move remain
- **AND** the acting client’s move/return/rescue affordances stay disabled for the rest of that turn (peekPlace/peekSubmit for the open modal still allowed)

#### Scenario [SC-MOVE-114]: Push is rejected

- **GIVEN** it is a seated player’s turn with an own free piece adjacent to another free unfinished piece
- **WHEN** that player submits a push intent
- **THEN** the server rejects the push
- **AND** piece positions are unchanged

### Requirement: Knowledge points on pieces

Each unfinished piece SHALL carry a non-negative **knowledge** integer that is **public** to every client in the room. Correct task solve MUST add the task **difficulty** (1|2|3) to that piece’s knowledge and update public sync. Knowledge MUST NOT increase on wrong answers. When a piece finishes (`game/finish`), its knowledge MUST transfer to the seat’s **public delivered** knowledge total and the piece’s carried knowledge becomes 0. On full finish / penultimate cut the server MUST still provide `outcome` (`finish` \| `cut`) to the owning client for modal copy (`game/finish`). Private steps/peeks `budgets` messages MUST NOT be used for turn economy. Owner-only private payloads MUST NOT be the sole source of score visibility for other seats or spectators.

#### Scenario [SC-MOVE-116]: Correct answer adds difficulty knowledge to the piece

- **GIVEN** an own free piece with knowledge 0 opens a task of difficulty 3 and submits the correct order
- **WHEN** the server accepts the answer
- **THEN** that piece’s knowledge is 3 on public sync for every connected client
- **AND** the seat’s delivered knowledge is unchanged until that piece finishes

#### Scenario [SC-MOVE-122]: Another seat may solve an open task by landing

- **GIVEN** task cell C is open with bound difficulty 2 after a wrong answer by seat A, A’s piece has since left C so C is unoccupied, and it is seat B’s turn
- **WHEN** seat B’s free piece legally lands on C and submits the correct order
- **THEN** the shared task modal opens with B as the only seat that may edit slots
- **AND** B’s piece knowledge increases by 2 on public sync
- **AND** cell C becomes an empty playable cell

### Requirement: All four own pieces trapped resets to starts

When a seated player’s unfinished pieces are all trapped (none free unfinished remaining; count equals that seat’s unfinished pieces, not always four), the server MUST **NOT** teleport those pieces to start cells, MUST **NOT** clear their holding grilles solely because all are trapped, and MUST **NOT** show the retired start-reset all-jail warning modal. Pieces MUST remain trapped with their public `remainingTurns` and continue the grille tick/auto-free rules on become-current.

Whenever that seat cannot perform a board action — all unfinished pieces trapped **and** no legal `returnFromFinish` — including (a) after the trapping land’s grille presentation settles (board action already spent) and (b) after become-current grille ticks if the seat is still fully trapped with no legal return — **and** at least one **other** eligible seat remains (`countEligible() ≥ 2`), the server MUST **advance** the current turn to the next eligible seat and MUST broadcast a room-wide skip signal so **every** connected client shows a top-center Notify toast with product Russian sense «Все туристы в решётке — ход пропущен». The server MUST **NOT** keep the turn for further board actions while the seat has no board action and another eligible seat exists. If become-current leaves the seat fully trapped **but** a legal return exists, the seat MUST keep the turn and MUST NOT toast (see ADDED all-jail skip requirement / `SC-MOVE-126`).

When fewer than two eligible seats remain (solo waiting on ticks, or the party has ended / only finished seats remain), the server MUST **NOT** fire the all-jail skip toast. End-of-game outcome uses the knowledge modal (`game/finish`) only — no all-jail toast. If become-current ticks free at least one unfinished piece, the seat keeps the turn and MUST NOT toast.

#### Scenario [SC-MOVE-60]: Fourth trap triggers immediate start reset

- **GIVEN** a seated player has three pieces already trapped and one free unfinished piece that lands on an exclusive grille as a legal move
- **WHEN** that land traps the last free unfinished piece
- **THEN** all of that seat’s unfinished pieces remain trapped on their grille cells (no start teleport)
- **AND** their `remainingTurns` stay positive
- **AND** other seats’ grilles are unchanged

#### Scenario [SC-MOVE-61]: Same turn continues after all-jail reset

- **GIVEN** the same setup as SC-MOVE-60 with two eligible opponents remaining
- **WHEN** the all-jail land presentation settles
- **THEN** that seat does **not** remain the current turn
- **AND** the current turn advances to the next eligible seat
- **AND** that seat’s pieces are still trapped awaiting remainingTurns ticks

#### Scenario [SC-MOVE-63]: All-jail warning modal is only for the affected seat

- **GIVEN** seat A becomes fully trapped while seat B and a spectator are connected
- **WHEN** clients update
- **THEN** no client shows the retired start-reset all-jail warning modal
- **AND** seat B and the spectator likewise do not see that modal

#### Scenario [SC-MOVE-119]: All-jail waits and advances turn

- **GIVEN** seat A has two eligible opponents remaining and A’s last free unfinished piece lands on a grille so all of A’s unfinished pieces are trapped
- **WHEN** the trap presentation settles
- **THEN** A’s pieces remain trapped with remainingTurns
- **AND** the current turn is no longer A

#### Scenario [SC-MOVE-124]: Become-current still all-jailed skips with room toast

- **GIVEN** seat A is fully trapped with remainingTurns > 1 on every unfinished piece after ticks, A has **no** legal return-from-finish, and at least one other eligible seat exists
- **WHEN** A becomes current and grille ticks leave A still fully trapped with no legal return
- **THEN** the current turn advances away from A
- **AND** every connected client shows the all-jail skip toast
- **AND** A’s pieces remain trapped (no teleport)

#### Scenario [SC-MOVE-125]: No all-jail toast when the party is over

- **GIVEN** trapping or become-current would leave fewer than two eligible seats (party ended / cut / solo-only wait)
- **WHEN** the all-jail condition is evaluated
- **THEN** the all-jail skip toast is not shown
- **AND** end-of-game seats use the knowledge modal path instead of an all-jail toast
