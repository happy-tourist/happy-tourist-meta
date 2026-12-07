## Context

See `proposal.md` — Why / Scope. Explore closed D1–D7 (чат 2026-12-07): public knowledge, ранг = delivered, race-to-score, board TL badge, header list, modal standings, solo hide, spectator yes, no overtake toast.

Follow-up polish (чат 2026-12-07): «очков знаний» copy; status+list centered group; Easy tie-break prefer still-present task; preload static Game images.

Follow-up all-jail (чат 2026-12-07): auto-skip must not fire when the seat still has a legal `returnFromFinish` (product: skip only when nobody who can play remains actionable — unfinished all trapped **and** no legal return). Aligns `game/move` with existing Easy return-when-stuck (`SC-AI-12`). Same explore: instant all-jail skip back to the acting human leaves Colyseus `currentTurnSessionId` unchanged on the wire → local `boardActionSpent` never clears → cannot select a tourist on the re-granted turn (D11).

Packages: **server** + **client** (room `tourist`). Main specs today keep knowledge **private** (`client.send('knowledge')`) and forbid board/cross-seat score UX — this change reverses that slice of `rewrite-knowledge-economy` D2/D8/D9. Polish extends already-applied standings chrome without reopening privacy. All-jail return gate is server-authoritative; spent recovery is client-local; toast follows existing `allJailSkip` broadcast.

## Goals / Non-Goals

**Goals:**

- Public sync of per-piece carried and per-seat delivered (+ delivered-at for ties).
- Board TL yellow carried + strip TR yellow (own); all avatars show delivered; grille stays TR.
- Standings table (header list + knowledge modal) ordered by delivered desc, then earlier delivered-at.
- Provisional vs final place copy in finish/cut modal; `finishPlace` remains gate-only.
- Product Russian delivered copy uses «очков знаний».
- Header list immediately right of match-status in a centered group.
- Easy bot: among equal best center reductions, prefer still-present task (8-neighbor).
- Decode static Game artwork on Game mount before first trap reveal.
- All-jail skip only when the current seat cannot spend a board action (all unfinished trapped **and** no legal return); keep turn so human/bot can return.
- Clear local board-action spent when `turnUntil` is re-armed while the local seat remains current (instant skip-back).

**Non-Goals:**

- Revive monotonic `nextFinishPlace` / place badges on presence.
- Persist scores to DB; cross-room leaderboard.
- Overtake Notify toast; new icon fonts.
- Change difficulty grant / cut burn rules.
- Preload brand/lobby/content/pack-bg or unused board icons; pack answer images.
- Hard AI / knowledge-primary Easy policy.
- Allow a second board action after the trapping land on the same turn (land still spends the one action → advance after settle).
- Restore all-jail teleport / `allJailWarning`.
- New public schema field for turn epoch / boardActionUsed (reuse existing `turnUntil` re-arm).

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

- **Choice:** Icon-only Material `list` in Game **application header**, placed in a **centered group immediately to the right of** match-status (`data-test-id="game-status"`), vertically centered with the status — **not** only among trailing account/theme/leave. Opens `q-dialog` with a **shared** standings table component/block also embedded in the knowledge-delivered modal on GamePage. Gate **all** standings chrome (header control, header dialog, table inside knowledge modal) on `maxSeats ≥ 2` — when `maxSeats === 1`, no list button and no standings table in the finish modal. Table columns: **place** (1-based rank), **identity** = same presence chrome as HUD markers (`touristId` avatar + `game.presenceAi` caption when `Seat.isBot`; **no** separate displayName field), **delivered** (number + Material `lightbulb`). No toast on silent standings changes. Aria for the header control: `game.standingsOpenAria`.
- **Why:** Explore UX; polish follow-up — list beside status; one table definition; solo stays quiet.
- **Alt:** FAB on board — rejected. Separate page — rejected. Invent player nicknames — rejected. Keep list only in right chrome cluster — rejected (polish).

### D6 — Modal copy: provisional vs final + «очков знаний»

- **Choice:** Keep finish vs cut i18n bodies; when `maxSeats ≥ 2`, embed the shared standings table in the same knowledge modal. **Provisional** when, after the local seat is finished/cut, **at least one other** seat remains eligible (`countEligible()` among seats with `finishPlace === 0` ∧ ¬`timeExpired` ≥ 1) — Russian product sense «Пока {place}-е место — доставлено {n} очков знаний» (`game.knowledgeStandingsProvisional`). **Final** when no eligible seats remain — «{place}-е место — доставлено {n} очков знаний» (`game.knowledgeStandingsFinal`, no «пока»). Full finish / cut bodies likewise use «доставили {n} очков знаний». Place N is **not** schema `finishPlace`. Prefer **live** bind of place/eligibility/table while the modal is open. Update meta localization skill examples in the same apply as i18n.
- **Why:** Explore; polish wording; avoids reviving place-gate UX.
- **Alt:** Always final on modal open — rejected. Bare «знаний» — rejected (product).

### D7 — Client store mirrors public fields

- **Choice:** Pinia `game` maps `seats[].deliveredKnowledge` / `deliveredAt` and per-piece `knowledge` from schema listeners; keep private `knowledgeOutcome` from `knowledge` message. Own HUD +N animation still local on delivered increase for the acting seat. Strip badges read own pieces’ public knowledge (same numbers). All clients (incl. spectators) read opponent scores from these schema mirrors — not from another seat’s private `knowledge` payload.
  **Skill follow-through (meta, at apply):** today’s client skills still forbid board yellow carried and public schema scores (`work-with-game-board/knowledge.md` «strip only» / «Don't … put delivered/carried on public schema»; `work-with-styles/board.md`; `colyseus-client/game-messages.md`; `work-with-pages/game-page.md`). Apply MUST flip those lines to match D1/D4–D7 (public TL board + strip TR; delivered on every avatar; standings header/modal; schema authoritative; private message = `outcome` ± optional write-through; no `finishPlace` rank badges) so later agents do not fight the change.
- **Why:** Colyseus I/O stays in Pinia per AGENTS.
- **Alt:** Components read room.state directly — rejected.

### D8 — Easy center-approach task preference on ties

- **Choice:** In `botEasy.pickCenterApproachMove`, after filtering to the best Chebyshev-to-center distance among improving (or all legal if none improve), if any destination is a **still-present task** (`board.isTask` ∧ ¬`removedKeys`), restrict the uniform pick to those task cells; else keep uniform among equal-best. Orthogonal and diagonal neighbors already in the 8-delta set — no separate axis policy. Add mocha `SC-AI-16` in `botEasy.test.ts`; tighten main Easy requirement wording via delta `game/ai`.
- **Why:** Explore — bots should open tasks when equally good for center race.
- **Alt:** Always prefer any task even if farther from center — rejected (breaks center-race). Prefer flipped/removed — rejected.

### D9 — Preload static Game images on mount

- **Choice:** On `GamePage` mount (or a small shared helper used there), warm-decode via `new Image()` + `decode()` (or equivalent) the URLs already imported for play: tourists 1…4, tile skins from `tileSkins`, grille, catapult + broken, board icons return/flag/focus/rescue/say. Fire early on mount; do not block first paint of the page chrome on failure — catch decode errors and continue. Do **not** add new npm deps. Vitest: assert preload path / helper is invoked (or SFC source lists decode of those URLs) for `SC-BOARD-96`.
- **Why:** First catapult reveal was cold (~95KB PNG); import alone does not decode.
- **Alt:** `<link rel="preload">` only — weaker decode guarantee. Preload lobby/brand — out of scope.

### D10 — All-jail skip gated on no legal return

- **Choice:** Treat «cannot perform a board action» for all-jail skip as: `isSeatAllUnfinishedTrapped(seat)` **and** `!hasLegalReturn(...)` for that seat (reuse pure `hasLegalReturn` from `touristMove.ts` with seat pieces + room pieces + removedKeys + board). Apply on **become-current** after grille ticks (and any other path that decides all-jail skip while the seat has not yet spent this turn’s board action). If trapped-but-return-legal: **keep** `currentTurnSessionId`, arm deadline as usual, `scheduleBotController` so Easy can pick return (`SC-AI-12` / `SC-AI-17`); **do not** `broadcast('allJailSkip')` / `advanceTurn`. If trapped and no legal return and `countEligible() ≥ 2`: existing skip + toast + advance. Land-settle after the trapping move still advances (board action already spent) even if finished pieces exist — no same-turn return after that land. Solo / `eligible < 2` toast suppression (`SC-MOVE-125`) unchanged.
  **Skill follow-through (meta, at apply):** blurbs in `work-with-game` / `work-with-messages` / `server-work-with-test` that say «all-jail → skip when all unfinished trapped» MUST add the return gate so agents do not reintroduce blind skip.
- **Why:** Product (explore): skip only when nobody who can still play has an action; Easy already returns when stuck; current code skips before the bot acts.
- **Alt:** Keep blind skip and change AI to never expect return while all-jailed — rejected (breaks `SC-AI-12` and human return UX). Skip only when **all** eligible seats are all-jailed — rejected (over-broad; free opponent must still get turns via normal rotation after a true no-action seat skips).

### D11 — Clear local board-action spent on re-armed `turnUntil`

- **Choice:** Keep optimistic `boardActionSpent` on successful `sendMove` / `sendReturnFromFinish` and clear when `isMyTurn` becomes false (existing). **Additionally** clear spent (and return-mode) when synchronized `turnUntil` **changes** while the local seat is still current — become-current re-arms the 60s deadline even if `currentTurnSessionId` never left the seat on the wire (instant all-jail skip bot→human). Do **not** clear solely because the countdown ticks down within the same armed deadline. Within one unchanged `turnUntil`, spent MUST stay set after a successful send (SC-MOVE-110). Vitest SC-MOVE-128: spent true → simulate same-seat `turnUntil` re-arm → interactive again. Update `colyseus-client/game-messages.md` spent blurb.
- **Why:** Explore bug — second re-grant after jailed opponent skip; UI blocked tourist select with turn indicator still “mine”.
- **Alt:** Force server to emit an intermediate other-seat `currentTurnSessionId` before skip-back — rejected (racy, slows bots, still batches). Sync public `boardActionUsed` — rejected (extra schema; `turnUntil` already re-arms). Clear spent whenever `isMyTurn` is true on any schema patch — rejected (would unlock mid-turn after own send).

## Risks / Trade-offs

- **[Risk] BREAKING for any client still assuming private-only scores** → Mitigation: ship client+server together; old clients simply ignore new schema fields until updated.
- **[Risk] Clock skew if clients compared local now** → Mitigation: only server writes `deliveredAt`; clients sort the synced number.
- **[Risk] Badge clutter (TL knowledge + TR grille)** → Mitigation: accepted product choice; keep sizes in existing badge family.
- **[Risk] Tests still assert owner-only knowledge message for scores** → Mitigation: update mocha/vitest to schema assertions; keep outcome message tests; dual-write helpers.
- **[Risk] Server skills still ban public knowledge fields** → Mitigation: update `.agents/skills/server/` (`work-with-schema`, `work-with-game`, messages/test blurbs) in the same apply as schema (tasks §1).
- **[Risk] Client skills still ban board yellow / public schema scores / «no place» modal** → Mitigation: update `.agents/skills/client/` (`work-with-game-board` + `knowledge.md`, `work-with-styles/board.md`, `colyseus-client` + `game-messages.md`, `work-with-pages/game-page.md`, `work-with-stores/game.md`) in the same apply as client UI (tasks §3.3); keep ban on numeric `finishPlace` presence badges.
- **[Risk] Same-ms `Date.now()` flaky SC-MOVE-131** → Mitigation: injectable `nowMs` seam in `MyRoom` for mocha.
- **[Risk] Header layout regresses status centering on narrow** → Mitigation: vitest SC-PRESENCE-75 + visual check; keep status+list as one flex group between dual spacers.
- **[Risk] Preload decode fails on some browsers** → Mitigation: try/catch; overlays still set `src` as today.
- **[Risk] Blind all-jail skip steals bot/human return turns** → Mitigation: D10 `hasLegalReturn` gate + mocha SC-MOVE-126/127 + bot SC-AI-17; land-settle advance stays (action spent).
- **[Risk] Occupied ring → `hasLegalReturn` false while finished pieces exist** → Mitigation: correct — no legal cell means true no-action skip; same as human affordance hidden.
- **[Risk] Instant skip-back leaves client spent stuck** → Mitigation: D11 clear on `turnUntil` re-arm + vitest SC-MOVE-128; keep SC-MOVE-110 for same deadline.
- **[Risk] Spurious `turnUntil` patches mid-turn clear spent early** → Mitigation: only clear on value **change** of armed deadline; countdown UX must not rewrite `turnUntil` every tick (existing server arms once per become-current).

## Migration Plan

1. Server schema + mirror writes + tests.
2. Client store + board/presence/header/modal + tests.
3. Polish: i18n + header placement + bot tie-break + image preload + tests.
4. All-jail return gate on become-current + mocha (+ skill blurbs).
5. Client spent clear on re-armed `turnUntil` + vitest (+ game-messages blurb).
6. No DB migration. Rollback = revert both siblings together.

## Technical prerequisites

None open (Vue/Quasar/Colyseus/material-icons already in stack; Image.decode available; `hasLegalReturn` already in `touristMove.ts`; `turnUntil` already synced). Explore blockers D1–D7, polish Q1–Q3, all-jail return, and spent skip-back closed by product answers.

## Key touch points (indicative)

**Server:** `rooms/schema/MyRoomState.ts` (`Piece`, `Seat`); `rooms/MyRoom.ts` (`addPieceKnowledge`, `transferPieceKnowledgeOnFinish`, cut/seed/`sendKnowledge`, `onBecomeCurrent` / all-jail skip, `maybeAllJailReset` land-settle, `resyncTurnDeadline`); `game/touristMove.ts` (`hasLegalReturn`); `game/botEasy.ts` (`pickCenterApproachMove` / stuck return); mocha `test/MyRoom.test.ts`, `test/botEasy.test.ts`.

**Client:** `stores/game.ts`; `pages/GamePage.vue` (board badge, avatars, modal, image preload, `boardActionSpent` + `turnUntil` watch); `App.vue` header (status+list group); i18n standings/finish strings; `lib/tileSkins.ts` URLs; vitest Game/presence/header/i18n/preload/spent; `allJailSkip` Notify unchanged (fires only when server broadcasts).

**Meta skills (apply):** server §1.4; client §3.3; localization examples §6; all-jail return gate blurbs (§9); spent/`turnUntil` blurb in `colyseus-client/game-messages.md` (§10).

Чеклист реализации — `tasks.md`.
