## Traceability

| Scenario ID | Coverage target |
|-------------|-----------------|
| SC-BOARD-43 | modified — correct strip sequence (server mocha + client) |
| SC-BOARD-44 | modified — wrong length/order KEEP (server mocha) |
| SC-BOARD-46 | modified — shared strip + shared shuffled pool (client + server) |
| SC-BOARD-47 | carried — leave mid-peek KEEP (unchanged; parent requirement text) |
| SC-BOARD-49 | modified — reusable append to strip (client) |
| SC-BOARD-51 | removed — fixed empty dashed frames |
| SC-BOARD-53 | modified — submit enabled at ≥1 (client) |
| SC-BOARD-83 | modified — wrong strip sequence KEEP digit (server) |
| SC-BOARD-87 | modified — correct strip grants knowledge (server) |
| SC-BOARD-88 | carried — outcome toast (unchanged; parent requirement text) |
| SC-BOARD-89 | covered (server mocha — open starts empty strip; no N empty frames) |
| SC-BOARD-90 | covered (client + server — append / remove+collapse) |
| SC-BOARD-91 | covered (client — reserved strip height + horizontal scroll) |
| SC-BOARD-92 | covered (server mocha — shared pool order shuffled on open) |
| SC-BOARD-93 | covered (server mocha — reopen reshuffles pool order) |
| SC-BOARD-94 | covered (server mocha — wrong length rejected) |

Related unchanged: difficulty header SC-BOARD-50, pool grid 4×4 SC-BOARD-52, question type SC-BOARD-54, close reason payload SC-BOARD-70, open-on-land SC-BOARD-82…, deck SC-BOARD-48. CMS author slots chrome: `content/packs` (behavior unchanged; cross-ref retarget — see that delta).

## MODIFIED Requirements

### Requirement: Shared peek modal with question and answer slots

While a task modal is open after open-on-land (or reopen on an already-open task cell), every client in the room MUST see the shared modal chrome (difficulty header, question, **answer assembly strip**, answer pool) as specified for peek modal layout. Only the seat whose piece opened the modal MAY edit the strip. A **correct** submit MUST require the strip’s ordered answer-card ids to match the bound task’s defined slot order **exactly** (same length and per-index ids), MUST add **difficulty** knowledge to that piece (not steps), MUST remove the task tile to an empty playable cell, and MUST show toast «Правильно!». Wrong submit (wrong order, wrong length, or otherwise non-matching sequence) MUST KEEP the open bound cell and show toast «Ошибка!». Turn-deadline force-close MUST KEEP the bind and show toast «Не успел!» (`game/move` / `game/presence`). Leave mid-modal and other non-wrong, non-timeout force-closes MUST KEEP the bind without the «Не успел!» toast. The modal MUST NOT reveal the expected answer length via a fixed count of empty answer frames.

#### Scenario [SC-BOARD-43]: Correct ordered slots grant difficulty steps

- **GIVEN** a seated player has an open task modal and the bound task’s correct ordered answer cards are A then B
- **WHEN** that player appends A then B into the strip and submits
- **THEN** the server accepts the answer as correct
- **AND** that piece gains difficulty knowledge points (not steps) and the task tile is removed
- **AND** every client in the room sees a top-center toast «Правильно!»

#### Scenario [SC-BOARD-44]: Wrong order keeps the same bound task

- **GIVEN** the same setup as SC-BOARD-43 except the strip order is incorrect
- **WHEN** that player submits the peek answer
- **THEN** the server rejects the answer as incorrect
- **AND** the task tile and bind remain (KEEP) with the open knowledge digit visible
- **AND** every client in the room sees a top-center toast «Ошибка!»

#### Scenario [SC-BOARD-88]: Outcome uses top-center toast

- **GIVEN** a task modal resolves as correct, wrong, or turn-timeout
- **WHEN** clients receive peek-close
- **THEN** each client shows a conspicuous top-center toast for that outcome
- **AND** the toast is not limited to the quiet header match-status line alone

#### Scenario [SC-BOARD-46]: Everyone sees the peek modal and placements

- **GIVEN** a seated player opens a task modal by landing on a task cell
- **WHEN** that player appends answer cards into the strip
- **THEN** every other client in the room sees the same modal chrome, strip sequence, and answer-pool order
- **AND** those other clients cannot edit the strip

#### Scenario [SC-BOARD-47]: Leave mid-peek keeps bind

- **GIVEN** a seated player has an open task modal on task cell C
- **WHEN** that player’s piece leaves C or the modal is force-resolved as incorrect without a wrong-submit flash path
- **THEN** the bind and open knowledge digit remain on C (KEEP)
- **AND** the task tile is not removed

### Requirement: Wrong answer leaves open knowledge digit

When a task modal closes without a correct submit (wrong strip sequence or dismiss without correct), the server MUST keep the tile present and bound, and every client MUST show the flipped/open task skin with the knowledge value digit (**difficulty** 1|2|3). Another free unfinished piece (any seat) that later lands on that open cell MUST reopen the same bound task modal. A **correct** submit MUST grant that piece **difficulty** knowledge points, remove the task tile leaving an empty playable cell (same presentation family as today’s removed task hole), and show a top-center toast «Правильно!» per `game/presence`. Wrong submit MUST show toast «Ошибка!» and MUST NOT grant knowledge.

#### Scenario [SC-BOARD-83]: Wrong keeps open cell with knowledge digit

- **GIVEN** a seated player has an open task modal and submits an incorrect strip sequence
- **WHEN** the modal closes as incorrect
- **THEN** the cell remains present with the bound task
- **AND** every client sees the open skin with digit equal to the task difficulty
- **AND** no knowledge is granted

#### Scenario [SC-BOARD-87]: Correct grants knowledge and clears cell

- **GIVEN** a seated player submits the correct strip sequence for a bound task of difficulty 2
- **WHEN** the server accepts the answer
- **THEN** that piece’s knowledge increases by 2
- **AND** the task tile is removed leaving an empty playable cell
- **AND** every client sees the «Правильно!» top-center toast

### Requirement: Peek answer chips stay reusable without used-state chrome

While a shared peek modal is open, the peeker MUST be allowed to append the same pack answer card into the strip any number of times (including repeating it consecutively). After a card is appended, its pool mini-card MUST remain selectable for further appends. The client MUST NOT disable that pool card solely because it already appears in the strip, and MUST NOT present a distinct «already used» highlight or consumed-vs-resting state that marks the card as spent (including MUST NOT apply the strip filled-card primary border to the pool card). Removing a strip entry (peeker) remains allowed. Spectators still MUST NOT edit the strip. Correct submit still requires the strip order to match the bound task’s defined slot order exactly (including when that definition repeats the same answer card).

#### Scenario [SC-BOARD-49]: Same answer card may fill multiple peek slots

- **GIVEN** a seated peeker has an open peek and at least one answer-pool card
- **WHEN** that peeker appends the same answer card into the strip more than once
- **THEN** each of those strip entries shows that card as a filled mini-card with the strip filled primary-border treatment
- **AND** the answer-pool card for that answer remains available for further appends
- **AND** the pool card is not shown in a distinct already-used disabled or highlighted consumed state solely because it appears in the strip
- **AND** other clients still see the strip in realtime and cannot edit it

### Requirement: Peek submit is full-width primary in pack-action height rhythm

For the peeker, the peek modal MUST show a full-width primary submit control with the existing answer label. The control MUST be enabled only when the strip contains **at least one** answer card. The control’s height MUST follow the pack task-set card action button rhythm (about 28–36 CSS px, canon action height 30) and MAY be proportionally larger than the pack-card action, but MUST remain clearly related to that height. Spectators MUST NOT see an enabled submit control.

#### Scenario [SC-BOARD-53]: Peeker sees full-width primary submit

- **GIVEN** a seated peeker has an open peek with an empty strip
- **WHEN** the modal is shown
- **THEN** the full-width primary submit control is present but not enabled
- **WHEN** the peeker appends at least one answer card into the strip
- **THEN** that submit control becomes enabled
- **AND** its height is in the pack action-button height band (about 28–36 CSS px)
- **WHEN** a non-peeker client views the same open peek
- **THEN** that client does not get an enabled submit control and sees the spectator hint instead

## REMOVED Requirements

### Requirement: Peek slots empty dashed and filled as answer mini-cards

**Reason:** Fixed empty dashed frames leaked the expected answer length; replaced by the growing horizontal answer strip (SC-BOARD-89…91).

**Migration:** Game peek UI MUST stop rendering a pre-sized row of empty dashed slots equal to the task slot count. Filled answer chrome lives only as entries in the assembly strip. Pack/CMS compose and list tiles **keep** fixed author slots (behavior unchanged) but MUST NOT keep citing retired SC-BOARD-51 as the peek-empty contract — retarget documentary cross-refs in `content/packs` (compose empty dashed = authoring chrome; filled comparable to strip entries under SC-BOARD-89).

#### Scenario [SC-BOARD-51]: Empty slots are blank dashed; filled slots have primary border

- **GIVEN** (removed) prior peek modal with two empty dashed frames
- **WHEN** this change is applied
- **THEN** those fixed empty frames MUST NOT appear in the game shared peek modal

## ADDED Requirements

### Requirement: Peek answer assembly strip without length frames

When a shared peek session opens (including reopen), synced strip placements MUST start **empty** (length 0). The peeker MUST build the answer by **appending** pack answer cards from the pool to the end of the strip via room message `peekPlace` (append payload without mid-`slotIndex` overwrite; remove payload splices one index and collapses — design D2). Clicking an existing strip entry MUST **remove** that entry and shift all entries to its right one position left (collapse). The client MUST reserve vertical space for the strip even when empty — **min-height about one** portrait strip mini-card (same half-size band as filled entries) — so there is room to assemble answers, and MUST NOT show empty dashed answer frames, slot-count badges, or other chrome that discloses the bound task’s expected answer length. When the strip overflows horizontally, the strip row MUST stay on one line (`flex-wrap: nowrap`) and MUST scroll horizontally (`overflow-x: auto`; strip entries MUST NOT flex-shrink away); after the peeker appends, the client SHOULD bring the newest strip entry into view. Strip entries MUST render as answer mini-cards comparable to the pool (portrait half-size band) with a thin solid primary border on filled entries. Spectators MUST see the same strip state and MUST NOT edit it. Client placement mirrors (schema and/or `peekPlace` broadcast) MUST keep the strip **dense** (no mid-gap empty strings after remove).

#### Scenario [SC-BOARD-89]: Open starts with empty strip and no length frames

- **GIVEN** a seated player lands on a Q&A task whose bound correct answer has two or more cards
- **WHEN** the shared peek modal opens
- **THEN** the strip has zero entries
- **AND** no empty dashed frames equal to the expected answer length are shown
- **AND** vertical space for the strip row remains reserved

#### Scenario [SC-BOARD-90]: Append and remove-with-collapse

- **GIVEN** an open peek whose strip already contains cards A then B then C for the peeker
- **WHEN** the peeker appends D from the pool
- **THEN** the strip becomes A, B, C, D for every client
- **WHEN** the peeker removes the middle entry B
- **THEN** the strip becomes A, C, D for every client
- **AND** non-peekers cannot append or remove

#### Scenario [SC-BOARD-91]: Strip scrolls horizontally when needed

- **GIVEN** an open peek whose strip contains more answer cards than fit in the modal width
- **WHEN** any client views the strip
- **THEN** the overflow is reachable by horizontal scrolling within the strip row
- **AND** after the peeker appends another card beyond the visible width, that newest entry is scrolled into view for the peeker
- **AND** the answer pool layout remains the existing vertical-scroll 4×4 grid (`SC-BOARD-52`)

#### Scenario [SC-BOARD-94]: Wrong strip length is incorrect

- **GIVEN** a seated peeker has an open peek for a task whose correct sequence has exactly two cards
- **WHEN** that peeker submits a strip with one card or with three cards
- **THEN** the server rejects the answer as incorrect
- **AND** the bind is KEEP with toast «Ошибка!»

### Requirement: Shared shuffled answer pool order on peek open

On every shared peek **open** and **reopen**, the server MUST produce a new shuffled display order of the room’s pack answer cards for that peek session and MUST sync that order in room state field **`peekPoolOrder`** (array of answer-card ids) so **every** client in the room renders the pool in the same sequence. The shuffle MUST use the room’s authoritative RNG path (same family as other board shuffles / `shuffleArray` + room RNG). The order list MUST contain each pack answer card id exactly once (length equals the pack answer count). Late joiners mid-peek MUST observe the same current session `peekPoolOrder`. Closing the peek MUST clear that session order; the next open/reopen MUST shuffle again into a fresh `peekPoolOrder`. The pack authoring/`position` order of answers MUST NOT be required as the in-modal pool order; synced `answerCards` remain the stable catalog. While a peek is active, clients MUST render the pool by iterating `peekPoolOrder` (resolving cards from `answerCards` by id) and MUST NOT fall back to pack/`answerCards` iteration order when `peekPoolOrder` is temporarily empty.

#### Scenario [SC-BOARD-92]: Pool order is shuffled and identical for all clients

- **GIVEN** a room pack snapshot with at least three distinct answer cards and a peek about to open
- **WHEN** the shared peek opens
- **THEN** every client sees the answer pool in the same non-authoring-dependent session order produced for that open
- **AND** that order includes each pack answer card once

#### Scenario [SC-BOARD-93]: Reopen reshuffles the pool order

- **GIVEN** a bound open task cell whose previous peek session closed without a correct submit, and a recorded pool order from that previous open
- **WHEN** a free unfinished piece lands again and reopens the same bound task
- **THEN** the server assigns a new shuffled pool order for the new session
- **AND** every client renders the pool using that new session order
