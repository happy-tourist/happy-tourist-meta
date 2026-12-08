---
name: work-with-messages
description: >-
  Use when adding, changing, reviewing, or debugging Colyseus room messages in
  the happy-tourist tourist server — onMessage handlers (move, rescue,
  returnFromFinish, peekPlace, peekSubmit, ready, say, trainingPause;
  push/peek/endTurn reject), private knowledge sends (`outcome?` ± score
  write-through; schema authoritative for carried/delivered), `allJailSkip`
  broadcast when trapped with no legal return and eligible ≥2 (`allJailWarning`
  retired; D10), open-on-land peek, paced trap pipeline / pendingTurnAdvance /
  idle ensure+absorb / 60s multi timeout `peekClose.reason:'timeout'`, training
  pause freeze (turnUntil park + trap hold + AI idle — SC-MOVE-140…144 /
  SC-AI-20), validating intents before schema mutate, or aligning contracts
  with the client. Not lobby listing.
---

# Work With Messages

Use this skill for **room WebSocket messages** in `happy-tourist-server`.

Coordinate with: `work-with-rooms`, `work-with-schema`, `work-with-game` (rules / knowledge), `server-work-with-errors`. Client: `.agents/skills/client/colyseus-client/game-messages.md`.

## Scope Boundary

| In scope | Out of scope |
|----------|--------------|
| `this.onMessage(...)` for game actions | Lobby listing (LobbyRoom) |
| Private `client.send('knowledge', …)` (`outcome?` ± write-through; schema scores public) | Auth join (`onAuth`) |
| Payload guards; open-on-land peek session | Express routes |
| Validate → mutate schema or ephemeral `say` | Pure geometry (`touristMove.ts`) |

## Client Contract (knowledge economy)

| Direction | Name | Payload / behavior |
|-----------|------|--------------------|
| Client → server | `move` | `{ pieceId, row, col }` — playing + eligible + `!boardActionUsed` + pipeline idle → set board action; land → paced traps → open-on-land **or** advance |
| Client → server | `rescue` | `{ pieceId }` — free while `!boardActionUsed`; clears grille → empty; does **not** spend board action |
| Client → server | `returnFromFinish` | `{ pieceId, row, col }` — board action like move |
| Client → server | `peekPlace` / `peekSubmit` | dense strip: append `{ answerCardId }` (omit `slotIndex` or `slotIndex===length`) / remove `{ slotIndex, answerCardId: ''\|null }` splice; mid-overwrite / OOR / unknown id → no-op; submit `{}`; open seeds `peekPoolOrder` (+ `peekOpen.poolOrder`) |
| Client → server | `ready` / `say` | waiting ready; whitelist `hello`/`luck` (allowed during training pause) |
| Client → server | `trainingPause` | `{ active: boolean }` — seated non-bot owner; park `turnUntil=0` + hold trap presentation + `clearBotTimers`; silent-reject board/peek while paused (SC-MOVE-140…144 / SC-AI-20); clear on `active:false` / definitive leave (not onDrop grace) |
| Client → server | `push` / `peek` / `endTurn` | **Reject / no-op** (retired) |
| Server → owner | `knowledge` | `{ delivered, pieces: Record<pieceId, number>, outcome?: 'finish'\|'cut' }` — outcome (+ optional write-through); **schema** is authoritative for scores |
| Server → owner | `allJailWarning` | **Retired** — server must not send (all-jail wait; SC-MOVE-119) |
| Server → all | `allJailSkip` | `{}` when seat skipped for all-jail (all unfinished trapped **and** `!hasLegalReturn`) and `countEligible() ≥ 2` (SC-MOVE-124/125/126/127 / SC-PRESENCE-57); not sent when trapped-but-return-legal |
| Server → all | `peekClose` | `{ sessionId, correct, row, col, reason?: 'wrong'\|'timeout' }` — multi 60s timeout uses `'timeout'` |
| Server → all | `say` | ephemeral broadcast |
| Schema | — | seats/pieces/`knowledge`/`deliveredKnowledge`/`deliveredAt`/`remainingTurns`/peek session/traps/`turnUntil`/holes |

**`move`:** reject if trapped piece, pipeline busy, openPeek held by another path incorrectly, or board action already used. Center → finish knowledge transfer + maybe `finishPlace=1` / cut. Removed holes landable.

**`rescue`:** own trapped + Chebyshev-1 free own piece; silent reject otherwise.

**Open-on-land:** after pipeline idle on Q&A cell → bind-if-needed + sync peek session (owner = landing seat; clear dense `peekPlacements`; shuffle `peekPoolOrder` from catalog). Client `peek` open rejected. Correct → +difficulty on piece + remove tile; wrong → KEEP + advance. Easy bot peek (effective AI): successive **append** via `applyPeekPlace({ answerCardId })` (no mid-`slotIndex` overwrite) place-by-place with `MOVE_DELAY_MS` → `applyPeekSubmit` — no fake Client messages; see `work-with-game`.

**`peekClose` reason:** `'wrong'` on wrong submit / leave-force; `'timeout'` on multi turn deadline (SC-MOVE-112/123 / SC-BOARD-70); omit when `correct`.

## Server Today

- `MyRoom.ts` — register move/rescue/return/peek*/push/endTurn/ready/say/trainingPause; private knowledge map; `boardActionUsed`; exclusive trap seed; paced pipeline + training-pause hold.
- Helpers: `touristMove.ts` (`pickExclusiveTrapKeys`, move/rescue/return legality, fling).
- Room `tourist`; **no** dedicated catapult message (schema reveal keys only).

## Rules

| Do | Don't |
|----|--------|
| Prefer server match client contract; silent reject bad intents | Revive `budgets` / density create / push success / endTurn advance / peek-open spend / `allJailWarning` |
| Dual-write public carried/delivered/`deliveredAt` on schema; private `knowledge` = outcome ± write-through | Keep scores private-only; invent draughts `{ from, to }` |
| Hold turn while shared peek open; multi timeout → `'timeout'` + advance; all-jail skip only when trapped **and** no legal return | Permanent leftover `timeExpired`; all-jail teleport; blind `allJailSkip` while return is legal |
| `trainingPause` parks `turnUntil` + holds trap + idles bots; `say`/`ready` still allowed; clear on end / definitive leave | Synced schema pause field; clear pause on `onDrop` grace; allow board/peek while paused |

## Checklist

1. Handler registered; payload typed; authority checks (phase/seat/turn/pipeline/boardAction/`trainingPause`).
2. Knowledge re-sent after solve/finish/cut/burn.
3. Client store listens `knowledge` (not `budgets`); UI has no push/end-turn/peek-open; `trainingPause` via store action.
4. Mocha covers reject paths for retired messages + knowledge/open-on-land/cut + SC-MOVE-140…144 / SC-AI-20.
