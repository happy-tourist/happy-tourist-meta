## Context

See `proposal.md` — Why / Scope. Explore closed D1–D7 (чат 2026-12-07): public knowledge, ранг = delivered, race-to-score, board TL badge, header list, modal standings, solo hide, spectator yes, no overtake toast.

Packages: **server** + **client** (room `tourist`). Main specs today keep knowledge **private** (`client.send('knowledge')`) and forbid board/cross-seat score UX — this change reverses that slice of `rewrite-knowledge-economy` D2/D8/D9.

## Goals / Non-Goals

**Goals:**

- Public sync of per-piece carried and per-seat delivered (+ delivered-at for ties).
- Board TL yellow carried + strip TR yellow (own); all avatars show delivered; grille stays TR.
- Standings table (header list + knowledge modal) ordered by delivered desc, then earlier delivered-at.
- Provisional vs final place copy in finish/cut modal; `finishPlace` remains gate-only.

**Non-Goals:**

- Revive monotonic `nextFinishPlace` / place badges on presence.
- Persist scores to DB; cross-room leaderboard.
- Overtake Notify toast; new icon fonts.
- Change difficulty grant / cut burn rules.

## Decisions

### D1 — Public schema fields (not private-only scores)

- **Choice:** Add synchronized public fields (Colyseus schema types):
  - `Piece.knowledge` — `t.uint8().default(0)` (carried on unfinished piece);
  - `Seat.deliveredKnowledge` — `t.uint16().default(0)` (banked total);
  - `Seat.deliveredAt` — `t.number().default(0)` — **Unix ms via server `Date.now()`** when the current delivered total was reached; `0` while delivered is 0 (same number pattern as `reconnectUntil` / `turnUntil`; **not** room-relative clocks, **not** `uint32`).
  Keep room-private Map + owner `knowledge` message for **`outcome`** (`finish`|`cut`) and optional owner write-through of `{ delivered, pieces }`, but **all clients** (including owner HUD/standings) MUST treat **schema mirrors as authoritative** for scores. On grant/transfer/burn/seed: update Map **and** schema mirrors in the same authoritative path (including mocha `setKnowledgeForTests` / seed helpers — dual-write, and set `deliveredAt` when tests bump delivered > 0).
  **Skill follow-through (meta, at apply):** today’s server skills still forbid public knowledge on schema (`work-with-schema` «Do not put knowledge… on schema»; `work-with-game` anti-goal «public knowledge fields»). Apply MUST flip those lines to match D1 (scores public on schema; private message keeps `outcome` ± optional write-through) so later agents do not fight the change.
- **Why:** Specs require opponents/spectators to see scores without owner-only messages; Colyseus schema is the existing public channel (`remainingTurns` pattern).
- **Alt:** Broadcast room-wide `knowledgePublic` message — rejected (extra protocol; schema already used for piece chrome). Keep scores private and fake UI — rejected.

### D2 — Standings computed on client from public fields

- **Choice:** No separate standings schema array. Client (and tests) sort seated players: `deliveredKnowledge` desc, then `deliveredAt` asc (earlier wins), then **seats Map insertion order** (= room join order; same sequence as room-private `turnOrder` on the server — **no new synced join-order field**). Server mocha asserts schema timestamps + a pure ordering helper if extracted; UI reads store getters. Bots (`Seat.isBot`) are seated players and MUST appear in the table.
- **Why:** Single source of truth; avoids desync of a second ranking list; clients already rebuild `seats[]` via MapSchema `forEach` in join order.
- **Alt:** Server pushes ranked snapshot message — rejected (redundant). Use `finishPlace` as rank — rejected (gate stays 0|1). Sync explicit `joinIndex` — rejected (Map insertion order already matches join).

### D3 — `deliveredAt` update rule

- **Choice:** When `deliveredKnowledge` increases to a new value N>0, set `deliveredAt = Date.now()` on the server (same Unix-ms pattern as `reconnectUntil` / `turnUntil`). Do **not** refresh `deliveredAt` on no-op. Cut burn does not change delivered → `deliveredAt` unchanged. Seed/reset to 0 → `deliveredAt = 0`. For mocha SC-MOVE-131 («strictly after T0»), prefer an injectable room clock (`nowMs` / `Date.now` seam) so two successive banks can assert a newer timestamp without `sleep`.
- **Why:** Race-to-score «кто первым набрал 10».
- **Alt:** Track first-ever point only — rejected (explore). Lexicographic sessionId — rejected. Room-relative ms epoch — rejected (extra state; Unix ms already used elsewhere).

### D4 — Board TL vs grille TR

- **Choice:** Carried yellow badge **top-left** on board piece; grille red counter stays **top-right** (strip knowledge stays TR). Both may show together.
- **Why:** Explore D7.
- **Alt:** Hide knowledge while trapped — rejected.

### D5 — Header standings entry + shared table chrome

- **Choice:** Icon-only Material `list` in Game **application header** (App chrome beside existing leave / match-status family; `data-test-id` for vitest). Opens `q-dialog` with a **shared** standings table component/block also embedded in the knowledge-delivered modal on GamePage. Gate **all** standings chrome (header control, header dialog, table inside knowledge modal) on `maxSeats ≥ 2` — when `maxSeats === 1`, no list button and no standings table in the finish modal. Table columns: **place** (1-based rank), **identity** = same presence chrome as HUD markers (`touristId` avatar + `game.presenceAi` caption when `Seat.isBot`; **no** separate displayName field), **delivered** (number + Material `lightbulb`). No toast on silent standings changes. Aria for the header control: new i18n key under `game.*` (e.g. `game.standingsOpenAria`).
- **Why:** Explore UX; one table definition; solo stays quiet; presence already identifies seats by tourist avatar / AI caption.
- **Alt:** FAB on board — rejected. Separate page — rejected. Invent player nicknames — rejected (not in schema).

### D6 — Modal copy: provisional vs final

- **Choice:** Keep finish vs cut i18n bodies; when `maxSeats ≥ 2`, embed the shared standings table in the same knowledge modal. **Provisional** when, after the local seat is finished/cut, **at least one other** seat remains eligible (`countEligible()` among seats with `finishPlace === 0` ∧ ¬`timeExpired` ≥ 1) — Russian product sense «Пока {place}-е место…» with `{place}` from client standings helper for the **local** seat and `{n}` = that seat’s public delivered (example key `game.knowledgeStandingsProvisional`). **Final** when no eligible seats remain (including the penultimate-cut path that zeroes remaining eligibility in the same authoritative apply) — no «пока» wording (example key `game.knowledgeStandingsFinal` or omit place line and show table only). Place N is **not** schema `finishPlace`. Prefer **live** bind of place/eligibility/table while the modal is open so a same-tick cut that clears eligibility does not leave stale «пока».
- **Why:** Explore; avoids reviving place-gate UX; aligns solo hide with D5; cut race stays coherent.
- **Alt:** Always final on modal open — rejected (others can overtake). Snapshot-only at open with no live update — rejected (penultimate cut can land in the same apply).

### D7 — Client store mirrors public fields

- **Choice:** Pinia `game` maps `seats[].deliveredKnowledge` / `deliveredAt` and per-piece `knowledge` from schema listeners; keep private `knowledgeOutcome` from `knowledge` message. Own HUD +N animation still local on delivered increase for the acting seat. Strip badges read own pieces’ public knowledge (same numbers). All clients (incl. spectators) read opponent scores from these schema mirrors — not from another seat’s private `knowledge` payload.
  **Skill follow-through (meta, at apply):** today’s client skills still forbid board yellow carried and public schema scores (`work-with-game-board/knowledge.md` «strip only» / «Don't … put delivered/carried on public schema»; `work-with-styles/board.md`; `colyseus-client/game-messages.md`; `work-with-pages/game-page.md`). Apply MUST flip those lines to match D1/D4–D7 (public TL board + strip TR; delivered on every avatar; standings header/modal; schema authoritative; private message = `outcome` ± optional write-through; no `finishPlace` rank badges) so later agents do not fight the change.
- **Why:** Colyseus I/O stays in Pinia per AGENTS.
- **Alt:** Components read room.state directly — rejected.

## Risks / Trade-offs

- **[Risk] BREAKING for any client still assuming private-only scores** → Mitigation: ship client+server together; old clients simply ignore new schema fields until updated.
- **[Risk] Clock skew if clients compared local now** → Mitigation: only server writes `deliveredAt`; clients sort the synced number.
- **[Risk] Badge clutter (TL knowledge + TR grille)** → Mitigation: accepted product choice; keep sizes in existing badge family.
- **[Risk] Tests still assert owner-only knowledge message for scores** → Mitigation: update mocha/vitest to schema assertions; keep outcome message tests; dual-write helpers.
- **[Risk] Server skills still ban public knowledge fields** → Mitigation: update `.agents/skills/server/` (`work-with-schema`, `work-with-game`, messages/test blurbs) in the same apply as schema (tasks §1).
- **[Risk] Client skills still ban board yellow / public schema scores / «no place» modal** → Mitigation: update `.agents/skills/client/` (`work-with-game-board` + `knowledge.md`, `work-with-styles/board.md`, `colyseus-client` + `game-messages.md`, `work-with-pages/game-page.md`, `work-with-stores/game.md`) in the same apply as client UI (tasks §3.3); keep ban on numeric `finishPlace` presence badges.
- **[Risk] Same-ms `Date.now()` flaky SC-MOVE-131** → Mitigation: injectable `nowMs` seam in `MyRoom` for mocha.

## Migration Plan

1. Server schema + mirror writes + tests.
2. Client store + board/presence/header/modal + tests.
3. No DB migration. Rollback = revert both siblings together.

## Technical prerequisites

None open (Vue/Quasar/Colyseus/material-icons already in stack). Explore blockers D1–D7 closed by product answers.

## Key touch points (indicative)

**Server:** `rooms/schema/MyRoomState.ts` (`Piece`, `Seat`); `rooms/MyRoom.ts` (`addPieceKnowledge`, `transferPieceKnowledgeOnFinish`, cut/seed/`sendKnowledge`); mocha `test/MyRoom.test.ts`.

**Client:** `stores/game.ts`; `pages/GamePage.vue` (board badge, avatars, modal); header chrome layout; i18n standings/provisional strings; vitest Game/presence/header.

**Meta skills (apply):** server §1.4; client §3.3 (`work-with-game-board`/`knowledge.md`, styles board, pages game-page, colyseus-client, stores game).

Чеклист реализации — `tasks.md`.
