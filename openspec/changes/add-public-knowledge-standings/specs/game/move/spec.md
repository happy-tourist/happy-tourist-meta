# Delta: game/move

Публичная синхронизация carried/delivered и race-to-score timestamp для таблицы мест. Экономика начисления (difficulty → piece → transfer на finish) без изменений — см. main `game/move` / `game/finish`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-MOVE-116 | modified — correct grant is public on piece |
| SC-MOVE-130 | pending — public carried + delivered sync |
| SC-MOVE-131 | pending — deliveredAt updates on bank |
| SC-MOVE-132 | pending — equal delivered → earlier deliveredAt ranks higher |
| SC-MOVE-133 | pending — later bank overtakes finished seat |
| SC-MOVE-134 | pending — all-zero delivered uses join/Map order |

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

## MODIFIED Requirements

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
