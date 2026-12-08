# Delta: game/move

Обучающая пауза стола: дедлайн хода не тикает, board actions не принимаются. Триггер паузы — `game/onboarding`. AI scheduler — `game/ai`.

## Traceability

| Scenario ID | Coverage |
|-------------|----------|
| SC-MOVE-140 | pending — server mocha `trainingPause` freezes turnUntil |
| SC-MOVE-141 | pending — server mocha board actions rejected during training pause |
| SC-MOVE-142 | pending — server mocha pause clears on end / definitive leave; trap pipeline resumes |
| SC-MOVE-143 | pending — server mocha task-modal deadline still ticks when not in training pause |
| SC-MOVE-144 | pending — server mocha trap pipeline does not relocate during training pause |
| SC-MOVE-111 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-MOVE-112 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-MOVE-123 | covered-by-reuse (unchanged — retained in MODIFIED block) |
| SC-MOVE-120 | covered-by-reuse (unchanged — retained in MODIFIED block) |

## ADDED Requirements

### Requirement: Training pause freezes turn deadline and board actions

Room `tourist` MUST accept message **`trainingPause`** with payload `{ active: boolean }` (`true` = start, `false` = end) from a seated **non-bot** human. Start MUST set a single room owner `sessionId` (idempotent if that seat already owns the pause; start from another seat while owned MUST be ignored/rejected). While a training pause is active for the room: the synchronized turn deadline MUST NOT consume time (remaining budget preserved privately; synced `turnUntil` MUST be parked at `0` for the pause duration so it cannot elapse on wall clock without a schema pause field, then restored on clear — the trainee client MUST still show a **frozen** outer turn ring from remembered remaining / budget while parked, see `game/onboarding` moves bundle / design D3); the paced **trap pipeline** MUST NOT complete presentation effects (catapult relocate / fling hop, grille settle → pipeline idle/turn advance) — remaining presentation budget preserved and resumed when the pause clears (grille mark-at-reveal / `piece.trapped` already applied before the settle wait MUST NOT be undone); the server MUST silent-reject `move` / `returnFromFinish` / `rescue` / `peekPlace` / `peekSubmit` (and equivalent board actions) from any seat. `say` and `ready` MUST remain allowed. Task-modal open alone MUST NOT imply training pause: without an active training pause, the existing rule that the deadline keeps ticking while a task modal is open MUST remain. Training pause MUST clear when the owning seat sends `trainingPause` `{ active: false }`, or on definitive seat loss (`onLeave` / seat remove — not while reconnect grace still holds the seat after `onDrop`). After clear: resume turn deadline from preserved remaining budget (if still applicable), resume held trap pipeline, and allow AI scheduling per `game/ai`.

#### Scenario [SC-MOVE-140]: Deadline frozen during training pause

- **GIVEN** a tourist room in phase `playing` with an armed turn deadline
- **AND** the human seat sends `trainingPause` `{ active: true }`
- **WHEN** wall-clock time passes during the pause
- **THEN** synced `turnUntil` is `0` for the pause duration (remaining budget kept privately)
- **AND** turn timeout does not fire solely due to that elapsed wall time
- **AND** after pause end the deadline resumes from the preserved remaining budget (if still applicable)

#### Scenario [SC-MOVE-141]: Board actions rejected during pause

- **GIVEN** a training pause is active
- **WHEN** any seat sends move, returnFromFinish, rescue, peekPlace, or peekSubmit
- **THEN** the server rejects the action
- **AND** board/piece state for that action is unchanged

#### Scenario [SC-MOVE-142]: Pause ends on end signal or seat loss

- **GIVEN** a training pause is active owned by seat A
- **WHEN** seat A sends `trainingPause` `{ active: false }`, or seat A is definitively removed (`onLeave` / seat remove after reconnect grace expires)
- **THEN** the training pause is cleared
- **AND** the turn deadline resumes consuming time from the preserved remaining budget (if still applicable)
- **AND** any held trap pipeline presentation resumes from its preserved remaining budget

## MODIFIED Requirements

### Requirement: Turn advances after the board action resolves

After the seat’s one move or return is accepted, the server MUST run open-on-land / trap pipeline for the landing (and fling chain). When the landing opens a **task** modal, the current turn MUST remain until that modal closes (correct, wrong, turn-timeout, or leave force-close). When the landing is a **grille**, after trap presentation the turn MUST advance to the next eligible seat. When the landing is a **catapult**, the fling chain continues under paced presentation; each hop applies open-on-land; when the chain settles (empty/start/finish/grille-after-trap), turn advance follows the same rules as a direct land of that final content (task waits for modal; grille advances after trap; finish follows `game/finish`). When the landing needs no modal (empty/start/already-empty), the turn MUST advance after presentation settles.

While phase is `playing` and at least one other eligible seat exists (or the sole eligible seat is current under one-move economy), the server MUST run a synchronized **turn deadline of 60 seconds** (`turnBudgetSeconds` / `turnUntil`) for the current seat. The deadline MUST keep ticking while a task modal is open **unless** a training pause is active (`game/onboarding` / training-pause requirement). On deadline expiry with an open modal (and no training pause), the server MUST force-close with incorrect + `reason: 'timeout'`, KEEP the bind/open digit, show clients the «Не успел!» toast path (`game/presence`), then advance the turn. On deadline expiry without an open modal, the server MUST advance the turn without permanently marking the seat `timeExpired` for leftover-solo rules. Permanent leftover `timeExpired` / one-minute solo leftover clocks MUST NOT return.

#### Scenario [SC-MOVE-111]: Task modal close advances turn in multiplayer

- **GIVEN** a tourist room with two eligible seats A then B, it is A’s turn, and A’s move opens a task modal
- **WHEN** A closes the modal (correct or incorrect)
- **THEN** the current turn becomes B

#### Scenario [SC-MOVE-112]: Turn deadline is sixty seconds

- **GIVEN** a tourist room in phase `playing` with two or more eligible seats
- **WHEN** a seat becomes current turn
- **THEN** synchronized turn deadline fields are active with a 60-second budget
- **AND** presence clients MAY show a turn countdown ring (`game/presence`)

#### Scenario [SC-MOVE-123]: Turn timeout closes open task modal

- **GIVEN** it is seat A’s turn with an open task modal and the 60-second deadline elapses
- **WHEN** the server applies turn timeout
- **THEN** the modal closes as incorrect with timeout reason
- **AND** the task bind remains KEEP with open knowledge digit
- **AND** the current turn advances to the next eligible seat
- **AND** clients show the «Не успел!» top-center toast

#### Scenario [SC-MOVE-120]: Catapult land opens destination content

- **GIVEN** a legal move lands on a catapult whose fling destination is an unbound Q&A task cell
- **WHEN** the fling relocate completes
- **THEN** that destination opens as open-on-land (bind + shared task modal)
- **AND** the turn waits for modal close (or timeout) before advancing

#### Scenario [SC-MOVE-143]: Task modal still ticks without training pause

- **GIVEN** it is a human seat’s turn with an open task modal
- **AND** no training pause is active
- **WHEN** wall-clock time passes
- **THEN** the turn deadline continues to consume budget as before this change

#### Scenario [SC-MOVE-144]: Trap pipeline held during training pause

- **GIVEN** a paced trap pipeline is active (catapult or grille presentation in progress)
- **AND** the owning human seat starts a training pause before catapult relocate / grille settle completion
- **WHEN** wall-clock time that would have completed the presentation budget elapses during the pause
- **THEN** catapult relocate / grille settle / pipeline turn advance does not apply yet
- **AND** already-applied grille mark-at-reveal (`piece.trapped`) is not undone
- **AND** after pause end, the pipeline may complete from the preserved remaining presentation budget
