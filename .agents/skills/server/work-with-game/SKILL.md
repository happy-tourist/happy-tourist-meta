---
name: work-with-game
description: >-
  Use when implementing, changing, reviewing, or debugging authoritative
  tourist-room seating (waiting-only), reconnect grace, deferred pieces, turn
  order (skip finishPlace>0), public knowledge schema dual-write + private
  outcome, open-on-land peek, one move|return board action + free rescue,
  exclusive grille/catapult seed 15%/20%, paced trap pipeline /
  pendingTurnAdvance / idle ensure+absorb, remainingTurns grille tick, 60s
  multi turn deadline, trainingPause freeze (park turnUntil + trap hold +
  bots idle — SC-MOVE-140…144 / SC-AI-20), all-jail wait/skip + allJailSkip
  when eligible ≥2 and no legal return (D10), penultimate cut, center finish,
  Easy AI (`opponentMode` / Seat.isBot / src/game/botEasy.ts + room bot timers),
  or one-step rules in happy-tourist-server (`MyRoom`, schema,
  src/game/touristMove.ts / knowledgeStandings.ts). Push/endTurn/solo
  leftover clock/density options/all-jail teleport retired.
---

# Work With Game

Use this skill for **authoritative tourist-room game logic** («Счастливый турист») in `happy-tourist-server`.

Server owns seating, reconnect grace, turn order, **public knowledge** (schema `Piece.knowledge` / `Seat.deliveredKnowledge` / `deliveredAt` dual-written with room Map; private `knowledge` message for `outcome` ± write-through), open-on-land peek resolve, **fixed exclusive** grille/catapult seed **15%/20%**, paced trap pipeline (`MOVE_ANIM_MS` / `CATAPULT_ANIM_MS`; deferred `pendingTurnAdvance`; idle ensure+absorb / re-eval — SC-MOVE-91…93/96), free rescue, returnFromFinish, **60s multi turn deadline**, room-private **`trainingPause`** (park `turnUntil=0` + hold trap presentation + idle bots — SC-MOVE-140…144 / SC-AI-20), all-jail **wait/skip** (no teleport/`allJailWarning`; become-current `broadcast('allJailSkip')` when all unfinished trapped **and** `!hasLegalReturn` **and** eligible ≥2 — keep turn when return is legal; land-settle after trapping move still advances) → advance, penultimate cut, and one-step move validation. **Retired:** steps/peeks `budgets`, push, endTurn, solo leftover wall-clock / permanent `timeExpired`, create density options, ranked finish places, all-jail start teleport.

Pair with client board UX: `happy-tourist-meta/.agents/skills/client/work-with-game-board/SKILL.md`. Messages: `work-with-messages`.

## Overview

| Surface | Path | Role |
| --- | --- | --- |
| Room | `src/rooms/MyRoom.ts` | JWT `onAuth`; async create via `roomContentSnapshot`; seat assign; start/ready/countdown; `turnOrder` + knowledge Map dual-write / `boardActionUsed` / task deck / BoardGeometry / `openPeek` / exclusive traps; paced trap pipeline; Easy AI spawn/schedule; `onMessage('move'|'rescue'|'returnFromFinish'|'peek'|'peekPlace'|'peekSubmit'|'push'|'endTurn'|'ready'|'say'|'trainingPause')` (push/peek-open/endTurn reject; trainingPause parks `turnUntil` + holds trap presentation + idles bots — SC-MOVE-140…144 / SC-AI-20); `onDrop`/`onReconnect`/`onLeave` |
| Schema | `src/rooms/schema/MyRoomState.ts` | `phase` + `maxSeats` + seats (`finishPlace` 0\|1 gate; `deliveredKnowledge`/`deliveredAt`; `timeExpired` always false; `isBot`) + piece `finished`/`trapped`/`remainingTurns`/`knowledge` + turn + `removedTaskKeys` + grilles/catapults + peek session |
| Standings | `src/game/knowledgeStandings.ts` | Pure order: delivered desc → deliveredAt asc → join/Map index |
| Rules | `src/game/touristMove.ts` | Pure one-step move; landable removed holes; `hasLegalMove` / `hasLegalRescue` / `hasLegalReturn`; exclusive seed helpers `exclusiveGrilleCount` / `exclusiveCatapultCount` / `pickExclusiveTrapKeys` (15% grille / 20% catapult); catapult fling helpers. Push validators retired from product paths. |
| Easy AI | `src/game/botEasy.ts` | Pure delay sample + rescue pick + center-race move/return pick (`MOVE_DELAY_MS` only; `ANSWER_DELAY_MS` retired); room schedules via `clock.setTimeout` and applies through sessionId helpers |
| Registration | `src/app.config.ts` | Room name `tourist` |

Constants: `RECONNECT_GRACE_SECONDS = 30`, `COUNTDOWN_SECONDS = 5`. Multi turn deadline: `TURN_BUDGET_SECONDS = 60` when ≥2 eligible (`turnUntil` / `turnBudgetSeconds`; mocha `setTurnBudgetsForTests` / `resetTurnBudgets`). Solo leftover wall-clock (`SOLO_BUDGET_SECONDS`) retired — never arms permanent `timeExpired`. Trap presentation: `MOVE_ANIM_MS`, `CATAPULT_ANIM_MS=1500`, broken **1200**, `GRILLE_ANIM_MS=1000` — `setTrapPresentationBudgetsForTests` / `resetTrapPresentationBudgets`.

## Seating / start

- Create options: `{ mapId, packId, taskSetIds, maxSeats?: 1…map.players, opponentMode?: 'people'|'ai' }` (`maxSeats` omit → **`min(2, map.players)`**; invalid → reject; omit/`≠ai` → people). Density keys if present are **ignored**.
- **Effective AI** = `opponentMode === 'ai'` ∧ `maxSeats ≥ 2`. Else coerce people/solo (no bots / no `setPrivate` / no AI join-deny) even if client sent `ai` at maxSeats=1.
- Effective AI: `setPrivate(true)` (unlist); after host `onJoin` → `spawnBotSeats()` (`bot:N` keys, unique `touristId` 1…4, `isBot: true`, `connected: true`) → full table countdown. Extra human `onJoin` → throw `ai_room_join_denied` (no spectator). Host reconnect unchanged.
- New human seat only while `phase === 'waiting'` and under `maxSeats` (people tables). Pieces deferred until `enterPlaying` / `materializePiecesForAllSeats` (bots too).
- Full table (incl. `maxSeats=1` solo / AI filled) → countdown → `enterPlaying`: materialize, seed knowledge zeros + exclusive traps, become-current first eligible → arm 60s multi deadline when ≥2 eligible.
- Effective AI dispose: keep-alive while ≥1 human seated (any phase); permanent human leave / grace expiry → `disconnect()` even if bots remain; clear bot timers on dispose/leave.

## Easy AI (D7)

- Become-current bot → schedule controller (not human messages): legal own rescue → move-delay → rescue helper; then move-delay → `botEasy` center-race pick → move|return helper (same sessionId-scoped paths as humans). Stuck all-unfinished-trapped **with** legal return: become-current keeps the bot turn (no `allJailSkip`) and the controller returns (SC-AI-17 / D10).
- Board policy: uniform random among free unfinished pieces with a legal move → step that reduces Chebyshev to nearest center; among **equal-best** center reductions prefer still-present task (`isTask` ∧ ¬removed — SC-AI-16 / D8), else uniform; return **only** when no unfinished legal move remains; return prefers still-present task cell, else nearer-to-task (SC-AI-04/11…14/16). Knowledge-farm / cut pressure are **not** Easy drivers.
- Open peek for bot session → successive **append** of correct cards from empty dense strip (each after a `MOVE_DELAY_MS` sample via `applyPeekPlace({ answerCardId })` — no mid-overwrite / no direct schema write fallback; SC-AI-15) → another `MOVE_DELAY_MS` → `applyPeekSubmit` correct-path; humans remain non-owner of shared modal (SC-AI-05/07). Open also seeds shuffled `peekPoolOrder`. Clear leftover bot timers when (re)arming peek pacing.
- Delays: `MOVE_DELAY_MS = [600,900,1100,1400]` (random pick per rescue / board action / peek place / peek submit). Cancel timers on dispose / human-gone / **training pause start** (`clearBotTimers`); do not schedule while `isTrainingPaused` (SC-AI-20).

## Turn machine (D3)

- Room-private `turnOrder`; synced `currentTurnSessionId` = eligible (`finishPlace === 0`).
- Per-seat-turn `boardActionUsed` (reset on become-current).
- **Rescue** while `!boardActionUsed` — free; does not set flag; grille clear → empty cell (`removedTaskKeys`); `remainingTurns=0`.
- **One** of `move` | `returnFromFinish` sets `boardActionUsed`, runs paced land pipeline; on idle: if Q&A cell → **open-on-land** shared peek (hold turn); else `advanceTurn`.
- Wrong peek → KEEP digit; piece stays; turn advances. Correct → +difficulty knowledge on piece + empty cell → advance.
- **60s** multi deadline keeps ticking while modal open **unless** a room-private **`trainingPause`** is active (SC-MOVE-143 vs SC-MOVE-140): pause parks synced `turnUntil=0`, preserves remaining ms (+ `turnBudgetSeconds`), bumps `turnTimerGeneration`; on clear re-arm remaining (0 → immediate timeout) when turn ownership unchanged. Non-current leave MUST NOT re-arm a fresh deadline for the current seat.
- **`trainingPause` `{ active }`** (playing + seated non-bot owner; idempotent; other seats rejected while owned): hold in-flight trap presentation (`activeTrapPresentation` → `heldTrapPresentation` remaining ms; keep `pipelineLand` / grille mark-at-reveal — SC-MOVE-144); silent-reject board/peek; `say`/`ready` allowed; clear on `active:false` or definitive `onLeave` of owner (not `onDrop` grace); owner leave mid-held own trap cancels pipeline (no orphan relocate); sync trap resume must not overwrite next-turn deadline.
- All-jail: pieces stay trapped with `remainingTurns`; **no** teleport / **no** `allJailWarning`; land-settle after trapping move still advances (board action spent). Become-current: if still all-trapped **and** `!hasLegalReturn` → `broadcast('allJailSkip')` when `countEligible() ≥ 2` then **`advanceTurn`**; if trapped but legal return → keep turn, arm deadline, `scheduleBotController` (no skip). No toast when eligible < 2.
- `push` / client `peek` open / `endTurn` → reject. No auto-end from peeks/steps; no leftover solo wall-clock.

## Public knowledge + private outcome (D1)

Room Map `knowledge: Map<sessionId, { delivered, pieces: Map<pieceId, number>, outcome?: 'finish'|'cut' }>` **dual-written** to schema:
`Piece.knowledge` (uint8 carried), `Seat.deliveredKnowledge` (uint16), `Seat.deliveredAt` (Unix ms via `nowMs` / `Date.now` when delivered **increases**; `0` on seed). Schema is authoritative for score visibility; standings = pure `orderKnowledgeStandings` (no ranked schema array).

- `client.send('knowledge', { delivered, pieces: Record, outcome? })` to owner — **outcome** for modal + optional write-through; other seats/spectators read schema.
- Correct solve → piece carried `+= difficulty` (Map + schema); re-send owner.
- Piece finish (center) → `delivered += carried`; piece carried `= 0`; bump `deliveredAt` if delivered grew; re-send; full seat finish → `finishPlace=1` + `outcome:'finish'`.
- Penultimate cut (`maxSeats≥2`, one other eligible): last seat `finishPlace=1`, burn unfinished carried to 0 **without** adding to delivered (deliveredAt unchanged), finish those pieces; `outcome:'cut'`; re-send (D8). `maxSeats===1` skips cut.
- Mocha: `setKnowledgeForTests` / seed helpers dual-write; `setNowMsForTests` for SC-MOVE-131.

## Traps (D1 / D5 / D6)

- Exclusive partition at seed: `grilleCount = min(round(n*0.15), n)`; `catapultCount = min(round(n*0.20), n - grilleCount)`; rest = Q&A. Never overlap; traps never bind Q&A.
- Land grille → trap + `remainingTurns=3` + `holdingGrilleKeys`. Become-current: if `remainingTurns===1` auto-free + empty cell; else decrement.
- Catapult consume / grille clear → empty via `removedTaskKeys` (no underlying task).
- Paced pipeline unchanged (one hop + presentation budgets; pending turn absorb / idle re-eval).

## Finish / timeExpired

- `finishPlace`: `0` active; `1` after full finish or cut — **no** monotonic places / place UX.
- `timeExpired`: schema retained; multi 60s turn clock **never** sets leftover lock (solo leftover wall-clock retired).

## Do / Don't

| Do | Don't |
|----|--------|
| Seed exclusive 15%/20%; dual-write public knowledge (+ private `outcome?`); open-on-land after pipeline idle | Revive density create options, steps/peeks budgets, push, endTurn, solo leftover `timeExpired` |
| Tick `remainingTurns` on become-current; all-jail **wait/skip** + `allJailSkip` when trapped **and** `!hasLegalReturn` **and** eligible ≥2 (no teleport/`allJailWarning`) | Ranked finish places / place UX; private-only scores (schema must mirror); client peek-open as land substitute; all-jail start teleport; blind skip while return is legal |
| Arm 60s multi `turnUntil` when ≥2 eligible; timeout → `peekClose.reason:'timeout'` + advance; **`trainingPause`** parks deadline + holds trap + idles bots (clear on end / definitive leave) | Assert leftover ∞ / permanent leftover lock / density seed counts 22/35% / 12% grille; invent synced schema `trainingPaused`; clear pause on `onDrop` grace |
| Effective AI via sessionId helpers + `botEasy`; sync `isBot`; private + join-deny + dispose on last human; bots idle while paused (SC-AI-20) | Fake `Client` for bots; mix humans+AI at one table; keep AI room alive on bots alone; schedule bots during training pause |
| Mocha: knowledge helpers / `boardActionUsed` / trap presentation + turn-budget overrides + `botEasy` / AI room / `trainingPause` helpers | — |

## Related

- Messages contract: `work-with-messages`
- Schema fields: `work-with-schema`
- Client HUD: `../client/work-with-game-board/` (+ `knowledge.md` / `peek.md` / `focus.md`)
