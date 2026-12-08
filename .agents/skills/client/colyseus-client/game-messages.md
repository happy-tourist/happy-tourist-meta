# Tourist room messages (knowledge economy)

Read this when changing create options, `room.send` / `onMessage` game contracts, or knowledge sync. Core Colyseus client wiring: [SKILL.md](SKILL.md). Board UX: `work-with-game-board`. Authority: server `work-with-messages` / `work-with-game`.

## Create / join

| Direction | Name | Payload / behavior |
|-----------|------|--------------------|
| Client → server | `create('tourist', opts)` | `{ mapId, packId, taskSetIds, maxSeats, opponentMode: 'people'\|'ai' }` — omit/`people` → human table; effective AI only when `ai` ∧ maxSeats≥2 (server coerce; private + bots; join deny). **no** `grilleDensity` / `catapultDensity` (server ignores if sent; fixed exclusive seed **15% grille / 20% catapult** — SC-LOBBY-40/41 / SC-BOARD-80/81) |
| Client → server | `joinById(roomId)` | Tourist join (spectator if not waiting / full); effective AI rooms deny extra humans (`ai_room_join_denied`) |

## Client → server

| Name | Payload | Behavior |
|------|---------|----------|
| `move` | `{ pieceId, row, col }` via `sendMove` | One board action per turn (`boardActionUsed`); land → paced traps → open-on-land Q&A **or** `advanceTurn`. No steps budget. |
| `rescue` | `{ pieceId }` via `sendRescue` | Free before board action; does **not** spend board action; clears grille → empty cell. |
| `returnFromFinish` | `{ pieceId, row, col }` via `sendReturnFromFinish` | Counts as board action (like move). |
| `peekPlace` / `peekSubmit` | append `{ answerCardId }` / remove `{ slotIndex, answerCardId: '' }` / `{}` | Peeker only while shared session open (land-driven dense strip). Pool order from schema `peekPoolOrder` (+ optional `peekOpen.poolOrder`). |
| `ready` / `say` | empty / `{ presetId }` | Unchanged waiting ready + ephemeral presets. |
| `trainingPause` | `{ active: boolean }` via `sendTrainingPause` | Game onboarding freeze (D3 / SC-GAMEON-15). Start/end only via Pinia; leaveGame / `_leaveTouristRoom` / GamePage end **always** send `false` while room is live (local flag may be stale after soft-drop). Soft-drop reattach with open bundle re-asserts `true`. |
| `push` | — | **Retired** — `sendPush` always no-op; server rejects (SC-MOVE-114). |
| `peek` | — | **Retired as open trigger** — server rejects; modal opens only on land (SC-BOARD-84). |
| `endTurn` | — | **Retired** — `canSendEndTurn` always false; server rejects (SC-PRESENCE-55). |

## Server → client

| Name | Payload | Behavior |
|------|---------|----------|
| `knowledge` (owner) | `{ outcome?: 'finish'\|'cut', delivered?, pieces? }` | Private; **`outcome`** selects finish\|cut modal copy (SC-FINISH-31/32/34). Scores are **authoritative on schema**; payload MAY optionally write-through `delivered` / `pieces` (D1/D7). Arm +N fall only after `knowledgeSynced` (SC-PRESENCE-51). Other seats MUST NOT need this message to see scores. |
| `allJailWarning` (owner) | `{}` | **Inert** — keep `allJailWarning = false`; teleport modal retired (SC-MOVE-119). |
| `allJailSkip` (all) | `{}` | Top-center Notify «Все туристы в решётке — ход пропущен» for every client; never open start-reset modal (SC-PRESENCE-57 / D7). |
| `peekClose` (all) | `{ sessionId, correct, row, col, reason?: 'wrong'\|'timeout' }` | Header flash + top-center Notify toast (SC-PRESENCE-36 / SC-BOARD-88). Multi turn timeout uses `'timeout'`. |
| `say` (all) | `{ sessionId, presetId, at }` | Ephemeral. |
| Schema sync | seats/pieces (+ public `knowledge`, `deliveredKnowledge`, `deliveredAt`, `remainingTurns`, `isBot`), peek session, traps, `turnUntil` / `turnBudgetSeconds`, holes | `onStateChange` — see `work-with-stores/game.md`. |

## Store mirrors (Pinia `game`)

- Public (schema): piece `knowledge` (carried), seat `deliveredKnowledge` / `deliveredAt`; getter `knowledgeStandings` (delivered desc → earlier `deliveredAt` → join/Map order — D2).
- Own HUD convenience: `knowledgeDelivered` / `knowledgePieces` refreshed from own seat schema (optional private write-through); `knowledgeOutcome` / `knowledgeSynced` from private message and/or first own-seat mirror.
- Public piece: `remainingTurns` (grille countdown 3…1; 0 when free).
- Turn ring: mirror `turnUntil` / `turnBudgetSeconds` (60s multi when ≥2 eligible).
- Local (GamePage): board-action spent flag after successful `sendMove` / `sendReturnFromFinish`; clear spent **and** return-mode latch when `currentTurnSessionId` leaves own seat **or** when synchronized `turnUntil` is re-armed to a new deadline while own seat remains current (same-seat skip-back — D11 / SC-MOVE-128). Do **not** clear on countdown ticks within the same armed `turnUntil` (SC-MOVE-110).
- `sendPush` / `sendEndTurn` / `sendPeek` stay as no-ops or absent from UI — do not revive affordances.

## Do / Don't

- Do: Colyseus I/O only via `stores/game`; keep create payload density-free; listen `knowledge` for `outcome` (± write-through); treat schema as authoritative for scores; Notify on `peekClose` and `allJailSkip`.
- Don't: revive density create keys, push/end-turn/peek-open affordances, steps/peeks HUD, private-only opponent scores, numeric `finishPlace` presence badges, all-jail teleport modal, or treat `finishPlace` as ranked place UX (`finishPlace` 0→1 opens delivered-knowledge modal by `outcome`).
