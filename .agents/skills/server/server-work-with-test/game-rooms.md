# Game room coverage (MyRoom / SC-MOVE / SC-AI / SC-FINISH / SC-SAY)

Topic of [`SKILL.md`](SKILL.md). Load when writing or extending `test/MyRoom.test.ts`,
`test/touristMove.test.ts`, `test/botEasy.test.ts`, or `test/knowledgeStandings.test.ts`.

## Turn / move (SC-MOVE) — knowledge economy

Canonical coverage: `test/MyRoom.test.ts` (SC-MOVE-* / SC-LOBBY-41 / SC-BOARD-80/81) + pure `test/touristMove.test.ts`.

**Canon now:** one board action per turn (`move` or `returnFromFinish`); free `rescue` before board action; private `knowledge` (+ `outcome?` on finish/cut); open-on-land peek; exclusive seed **15%/20%** (create density options ignored — SC-LOBBY-40/41); multi **60s** `turnUntil` when ≥2 eligible; leftover/single-player **no** deadline / **no** leftover `timeExpired`; all-jail **wait/skip** (pieces stay trapped; **no** teleport / **no** `allJailWarning`; become-current `allJailSkip` when all unfinished trapped **and** `!hasLegalReturn` **and** eligible ≥2; keep turn when return legal — SC-MOVE-126/127 / SC-AI-17) → advance; **`trainingPause`** `{ active }` (room-private owner; non-bot human): park synced `turnUntil=0` + preserve remaining ms; hold paced trap presentation (keep `pipelineLand` / grille mark-at-reveal; resume remaining ms on clear); silent-reject board/peek; bots idle via `clearBotTimers` + schedule gates (SC-MOVE-140…144 / SC-AI-20); clear on `active:false` / definitive `onLeave` (not `onDrop` grace); owner leave mid-held own trap cancels pipeline (no orphan relocate); sync trap resume must not overwrite next-turn deadline. Mocha helpers: `isTrainingPausedForTests` / `getTrainingPauseOwnerForTests` / `getTrainingPauseRemainingDeadlineMsForTests` / `getHeldTrapRemainingMsForTests` / `setHeldTrapRemainingMsForTests`. **Retired:** steps/peeks budgets, `endTurn` success, `push` success, client peek-open, density seed 12/22/35%, all-jail start teleport.

- First eligible → `currentTurnSessionId`; advance after board action / peek resolve / multi timeout / finish-advance / leave-of-current (skip `finishPlace > 0`); leftover sole eligible stays current without wall-clock.
- Legal one-step `move` `{ pieceId, row, col }` spends the board action (not steps); land → paced traps → open-on-land Q&A or advance. Use `forcePlaying` / `setTurnBudgetsForTests` / `resetTurnBudgets` in isolation tests.
- Occupied / non-playable / out-of-turn / spectator / pre-playing / finished-seat / trapped → no move; `push` / client `peek` open / `endTurn` → reject.
- Grilles: fixed exclusive seed (not density UI); land → trap + `holdingGrilleKeys`; trapped rejects move; free `rescue` / `returnFromFinish`; all-jail keeps trapped + ticks `remainingTurns` (assert **no** `allJailWarning`); permanent leave clears that seat’s holding (SC-PIECE-28; onDrop grace does not). Pure helpers: `exclusiveGrilleCount` / `hasLegalRescue` / `validateReturnFromFinish`.
- Catapults / paced trap pipeline: exclusive **20%** after grilles; land → paced hop + presentation budget (SC-MOVE-78…93); `pendingTurnAdvance` until pipeline idle; helpers `setTrapPresentationBudgetsForTests` / `resetTrapPresentationBudgets` — production `CATAPULT_ANIM_MS = 1500`, broken **1200**. Assert seed counts **7 grille + 10 catapult** of 48 (SC-BOARD-80/81). Training pause mid-pipeline: assert no relocate until clear (SC-MOVE-144 / SC-BOARD-100).
- All-jail: land-settle after trapping move still advances; become-current tick if still all-trapped **and** `!hasLegalReturn` → `allJailSkip` only when `countEligible() ≥ 2` (SC-MOVE-124/127); keep turn + no toast when return legal (SC-MOVE-126); bot stuck+return acts (SC-AI-17); no toast when eligible < 2 (SC-MOVE-125); assert **no** `allJailWarning`.
- Multi timeout while peek open → `peekClose.reason:'timeout'` + advance; non-current leave must **not** re-arm a fresh deadline for the current seat. Task modal alone does **not** freeze the deadline (SC-MOVE-143) — only `trainingPause` parks `turnUntil`.
- Pure module tests cover playable set, Chebyshev, occupancy (ignores finished; trapped still occupy), exclusive seed counts without room I/O.

Server is authoritative; never assert by trusting a client-only board copy.

## Easy AI (SC-AI)

Canonical coverage: pure `test/botEasy.test.ts` + room cases in `test/MyRoom.test.ts` (SC-AI-*).

- Pure pick: center-race approach (equal-best reductions prefer still-present task — SC-AI-16), gated return (no return while a free unfinished piece can move), stuck return prefers task / nearer-to-task (`BotPickContext`; no knowledge/cut scoring) — SC-AI-04/11…14/16.
- Delays: only `MOVE_DELAY_MS`; full peek lower bound (N places + submit) exceeds one move sample — SC-AI-07; `ANSWER_DELAY_MS` retired.
- Room: effective AI private + join-deny + dispose; become-current schedules via sessionId helpers; open peek → successive append into dense `peekPlacements` (+ seeded `peekPoolOrder`; each after MOVE_DELAY) → another MOVE_DELAY → correct `applyPeekSubmit` — SC-AI-05/15. Mocha: `setBotDelaysForTests(moveMs)` (optional second arg ignored).
- **Training pause (SC-AI-20):** while paused, bots must not move / peek / rescue; `getBotDebugForTests().trainingPaused === true`; after clear, bot may resume (re-schedule when turn unchanged and no held-trap resume already scheduled).

## Finish (SC-FINISH)

Canonical coverage: `test/MyRoom.test.ts` (SC-FINISH-*) + finished cases in `test/touristMove.test.ts`.

- Center land → `piece.finished=true`; transfer piece carried → `delivered` (Map + public schema + `deliveredAt` on increase); re-send private `knowledge` (outcome ± write-through); finished pieces do not occupy cells.
- Full seat finish → `finishPlace = 1` + `knowledge.outcome = 'finish'` (no ranked places / place UX).
- Penultimate cut (`maxSeats≥2`): last seat `finishPlace = 1` + `outcome = 'cut'`; burn unfinished carried without adding to delivered (SC-FINISH-32/34). `maxSeats===1` skips cut.
- Finished seat rejects `move`; may still `say`; never holds `currentTurnSessionId`.
- All remaining seats finished → `currentTurnSessionId === ""`; join in playing stays spectator (SC-FINISH-07 / SC-MOVE-19).

## Preset say (SC-SAY) + ready

Canonical coverage: `test/MyRoom.test.ts` (SC-SAY-* / ready cases).

- Accept `hello` / `luck` → `broadcast('say', { sessionId, presetId, at })` to seated + spectators.
- `ready` message → `seat.ready` + say preset `ready` (bypass live cap); reject raw say `presetId: 'ready'`.
- `say` / `ready` remain allowed during `trainingPause` (board/peek rejected).
- Reject non-whitelist, spectator, offline-grace seat without broadcast (silent).
- Turn ownership not required; max `SAY_MAX_LIVE` (3) concurrent per session within `SAY_TTL_MS` (10s) — readiness broadcast bypasses the cap.
- Do **not** assert say via schema — use `client.waitForMessage('say')` / message listeners.
- TTL / countdown cases may need `this.timeout(…)` above the default.
