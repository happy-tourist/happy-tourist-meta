# Delta: game/board

Отложенный reveal катапульты на время обучающей связки (`game/onboarding`).

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-BOARD-23 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-BOARD-25 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-BOARD-26 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-BOARD-31 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-BOARD-100 | pending — client vitest static hold + server mocha no catapult relocate while `trainingPause` active |

## MODIFIED Requirements

### Requirement: Successful catapult presentation then piece travel

When a piece triggers an unspent catapult that has at least one legal fling destination, every client that displays the board MUST, **after** SC-BOARD-28 arrival: (1) show the intact catapult appear and fully disappear on that cell (about **1500 ms** total presentation sense); (2) while that overlay is visible, keep the piece visually on the catapult cell; (3) **only after** the overlay is fully gone, animate the piece to the fling destination with the same travel sense as an ordinary move (`MOVE_ANIM_MS` order), following authoritative relocate when it arrives for that hop. After a successful consume, the catapult MUST NOT remain visible. Cleared/spent catapults MUST NOT remain visible afterward. The server paced presentation budget for a successful catapult hop MUST match that about **1500 ms** client sense (`game/move`) — production default `CATAPULT_ANIM_MS = 1500` (and the same value restored by `resetTrapPresentationBudgets`).

**Training exception (`game/onboarding`):** When the landing seat’s device still needs the `catapult` game-onboarding bundle, that trainee’s client MUST present the catapult cell in a **static** highlight-ready state and MUST NOT complete the usual catapult break/fling travel until that bundle ends (or is already done / skipped because training complete). The trainee client MUST send `trainingPause` `{ active: true }` as soon as the catapult land/reveal is observed (before the server catapult presentation budget would fire relocate). While that bundle’s training pause is active, the server MUST hold the paced trap pipeline so catapult relocate / fling hops do not apply mid-bundle (`game/move` SC-MOVE-144). After the bundle ends (Готово / skip) and pause clears — or if `catapult` was already done — the existing server pipeline and client overlay/fling MUST run to the authoritative destination. When training is already complete, catapult presentation MUST behave as the non-training path above (no extra wait).

#### Scenario [SC-BOARD-23]: Successful catapult vanishes before travel

- **GIVEN** phase is `playing` and a piece triggers an unspent catapult that has at least one legal fling destination
- **AND** the landing seat does not need a pending `catapult` training bundle (training complete or bundle already done)
- **WHEN** that catapult is revealed and consumed
- **THEN** every client shows the intact catapult appear-then-vanish on that cell lasting about 1500 ms only after arrival on that cell completed
- **AND** the catapult artwork is gone afterward
- **AND** the piece travel to the fling destination starts only after that vanish completes

#### Scenario [SC-BOARD-25]: Piece stays on catapult cell during overlay

- **GIVEN** a successful catapult reveal is presenting on a cell
- **WHEN** the overlay is still visible
- **THEN** every client shows that piece on the catapult cell (not yet at the fling destination)

#### Scenario [SC-BOARD-26]: Catapult chain is sequential

- **GIVEN** a fling lands a piece onto another cell that still holds an unspent catapult
- **WHEN** that next catapult resolves for presentation
- **THEN** clients complete the prior catapult vanish and prior fling travel, then arrival onto the next catapult cell, before starting the next catapult overlay
- **AND** there is no product cap on chain length beyond one-shot consume per catapult

#### Scenario [SC-BOARD-31]: Every hop animates including final fling to center

- **GIVEN** a multi-hop catapult chain whose last fling destination is a center cell (finish)
- **WHEN** clients present that pipeline
- **THEN** each hop shows land → overlay → travel (or finish travel on the last hop after its vanish)
- **AND** the piece MUST NOT disappear from an intermediate catapult cell without travel
- **AND** finish travel to center starts only after the last successful catapult vanish

#### Scenario [SC-BOARD-100]: Fling after catapult bundle Готово

- **GIVEN** bundle `catapult` is not done for the landing human
- **AND** that human’s tourist lands on a catapult
- **AND** a training pause is active for the catapult bundle
- **WHEN** wall-clock presentation budget that would fling elapses during the pause
- **THEN** the client fling travel animation has not completed yet
- **AND** the server has not yet applied the catapult relocate
- **AND** after the bundle completes and pause ends, the catapult fling presentation proceeds to the authoritative destination
