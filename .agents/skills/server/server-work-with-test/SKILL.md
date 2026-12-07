---
name: server-work-with-test
description: >-
  Use when planning or writing mocha + @colyseus/testing tests for
  happy-tourist-server: room connect with JWT, onAuth failures, waiting-only
  seating / deferred pieces until playing / reconnect grace (SC-PIECE), knowledge
  economy (public Piece.knowledge / Seat.deliveredKnowledge/deliveredAt dual-write
  + private knowledge outcome?; standings helper SC-MOVE-132…134; open-on-land
  peekPlace+Submit; exclusive traps 15%/20%; remainingTurns; push/endTurn/
  peek-open reject; multi 60s turnUntil; no leftover ∞/timeExpired; all-jail
  wait/skip + allJailSkip gated on !hasLegalReturn SC-MOVE-124/125/126/127;
  no teleport/allJailWarning)
  + Easy AI center-race / gated return / place-by-place MOVE_DELAY peek
  (`opponentMode` / `Seat.isBot` / `botEasy` + `test/botEasy.test.ts` /
  MyRoom SC-AI-* incl. SC-AI-17 stuck+return; ANSWER_DELAY retired)
  + content snapshot create (map+pack) + boardGeometry +
  trap / free rescue / returnFromFinish / leave-clear +
  catapult paced pipeline / deferred turn (SC-MOVE-78…93) +
  trap presentation budgets (setTrapPresentationBudgetsForTests) +
  setTurnBudgetsForTests / resetTurnBudgets, finish/cut outcome (SC-FINISH),
  preset say (SC-SAY),
  schema sync assertions, GET /rooms listing, preference HTTP (GET/POST /api/theme), auth
  email/password-policy (`zz-authEmail`) + profile displayName/change-password
  (`zz-authProfile` SC-PROFILE-*), support tickets + roles
  (test/support.test.ts — SC-SUP-* / SC-ROLE-*; mock mailer; BOOTSTRAP_ADMIN_IDS;
  incl. change_pack SC-SUP-27/28 + soft-unpublished reject D5/D9),
  or content packs (test/zz-contentPacks.test.ts — SC-PACK-* working copy +
  unified submit SC-PACK-100…105; add-task-set SC-PACK-108…110; staff lock/save
  SC-PACK-111…113; author delete SC-PACK-114; soft-unpublish/republish
  SC-PACK-120…124 (`in_catalog` pack) + cascade-cancel open requests + mail
  SC-PACK-137…141 + task-set soft-hide SC-PACK-131 + preview live cards / authorDisplayName SC-PACK-134…135
  (`content_task_sets.in_catalog`; last-set 409); cascade; my-moderation +
  needs_revision; cancel keeps working → list draft + per-set moderationStatus
  SC-PACK-171…179; open marks by request-set identity (no authorId fan-out) +
  set-author `neverLive` ghost on live SC-PACK-187…189; cancel never-live
  add-task-set GET restores draft + put/submit reuse SC-PACK-196/197;
  pre-submit draft put/get/discard SC-PACK-264…268; persisted lifecycle
  hidden shell/dirty/pending→draft/canHardDelete SC-PACK-234/269…275; staff
  omit false draft after staff-save SC-PACK-230; list
  `openRequestType`; mock mailer; ensureContentTables / setEmailVerifiedForTests;
  default packs SC-PACK-170 (grants retired) in test/zz-defaultContentPacks.test.ts;
  content maps in test/zz-contentMaps.test.ts — SC-MAP-01…28 create/list/submit/
  staff queue type map / soft-unpublish cascade-cancel + mail / room create ignores maps /
  cancel→draft when working differs SC-MAP-41/42 —
  isolated `game.test.db` via test/setupEnv.ts).
  Core workflow: test plan (mocks/verify) → write test/*.test.ts → run npm test
  from server package root and fix failures. Do not invent Jest/babel patterns.
trigger: slash
---

# Work With Test

Use this skill to plan and write integration-style tests for the Colyseus
server (`happy-tourist-server`). Start with a test plan, then implement tests
from that plan.

**Paths:** this skill lives in **happy-tourist-meta** at
`.agents/skills/server/server-work-with-test/`. Runtime `src/…` and `test/…`
paths are relative to the **happy-tourist-server** sibling root
(`../happy-tourist-server` from meta). Sibling client: `../happy-tourist.github.io`.

Stack: **mocha**, **tsx** (`-r tsx`), **`@colyseus/testing`**
(`ColyseusTestServer`, `boot`), **Node `assert`**, **TypeScript** ESM
(`"type": "module"`). Tests are `test/**.test.ts`.

Core principle: exercise the public contract of rooms / HTTP / auth as the
client will see them (JWT join, synced schema fields, `move`/`rescue`/
`returnFromFinish`/`peekPlace`/`peekSubmit` accept + push/peek-open/endTurn
reject, public knowledge schema + private `knowledge` outcome, room listing),
not private helpers — except pure `botEasy` / `knowledgeStandings` unit cases
(`test/botEasy.test.ts`, `test/knowledgeStandings.test.ts`). Prefer extending
`test/MyRoom.test.ts` patterns over inventing Jest, Vitest, or babel setups.

## Mocha / Colyseus Testing Setup

| Piece | Role |
|-------|------|
| Script | `npm test` → `mocha -r tsx -r ./test/setupEnv.ts test/**.test.ts --exit --timeout 15000` |
| Runner | mocha + `@types/mocha`; load TS via tsx; `setupEnv.ts` sets `COLYSEUS_TESTING=1`, `DATABASE_URL=./game.test.db`, and deletes that SQLite (+ `-wal`/`-shm`) before the suite so mocha never touches developer `game.db` |
| Harness | `@colyseus/testing`: `boot(appConfig)`, `cleanup()`, `shutdown()` |
| Auth | `JWT` from `@colyseus/auth` — `JWT.sign` then `colyseus.sdk.auth.token`; email flows use runtime JWT helpers |
| App under test | `import appConfig from "../src/app.config.js"` |
| Multi-suite HTTP | After each `boot`, call `keepLatestRequestListener(colyseus.server)` so stacked `request` listeners from reused `defineServer` do not double-fire (e.g. duplicate `sendEmail`) |

Do **not** add `jest.config`, `babel-jest`, `vitest`, or `.cjs` test files.

Agent **runs** `npm test` from the server package root after writing or changing
tests; fix failures before claiming done.

## File Layout

| Subject | Test path |
|---------|-----------|
| `src/rooms/MyRoom.ts` (or `TouristRoom` if renamed) | `test/MyRoom.test.ts` (match room module name) |
| Room schema / messages covered with room | Same room test file (or `test/<Room>.messages.test.ts` if large) |
| HTTP helpers (`/health`, `/rooms/:name`) | `test/http.test.ts` or next to the feature under test |
| Preference HTTP (`GET`/`POST /api/theme`) | `test/theme.test.ts` (auth reject + persist/login + GET after POST same JWT + cross-device older JWT) |
| Auth email flows (confirm / forgot / change-email / cooldown / password policy on register+reset) | `test/zz-authEmail.test.ts` — mock `setSendEmailImpl`; `clearConfirmSendCooldownForTests`; `keepLatestRequestListener` after boot; cover SC-AUTH-08 / SC-RESET-09 / SC-AUTH-10 where asserted |
| Auth profile (displayName + change-password) | `test/zz-authProfile.test.ts` — SC-PROFILE-01/02/04/05; bumpTokenVersion; reject no-password credential |
| Support tickets + roles (SC-SUP-* / SC-ROLE-*) | `test/support.test.ts` — mock mailer; `ensureSupportTables` / `bootstrapAdminIds` / `setUserRoleForTests` / `runAutoClose`; cover create-ack (SC-SUP-21), staff `topic`/`status` filters (SC-SUP-22), author self-reply **no** status mail, admin list excludes anonymous + `emailVerified`, role POST response includes `emailVerified` (SC-ROLE-09); `change_pack` in-catalog only + soft-unpublished → `pack_not_in_catalog` (D5/D9); `keepLatestRequestListener` after boot |
| Content packs (SC-PACK-*) | `test/zz-contentPacks.test.ts` — unified list/statuses/`openRequestType`/favorites/author re-edit/staff take + working copy/submit + soft-unpublish cascade + add-task-set **no** collection gate + set marks without authorId fan-out + `neverLive` ghost SC-PACK-187…189 + cancel restore GET/put/submit SC-PACK-196/197 + pre-submit draft put/get/discard/cancel/author-only SC-PACK-264…268 + persisted lifecycle hidden shell/dirty/pending→draft/dirty needs_revision/`canHardDelete` SC-PACK-234/269…275 + staff false-draft omit SC-PACK-230 + clear hanging working SC-PACK-233 + list `taskSetsPreview` SC-PACK-252/253; mock mailer; `keepLatestRequestListener` |
| Content maps (SC-MAP-*) | `test/zz-contentMaps.test.ts` — list statuses + author re-edit + staff take + soft-unpublish |
| Default content packs (SC-PACK-170) | `test/zz-defaultContentPacks.test.ts` — parse/eligible remain; grant/backfill/create-user **do not** auto-grant collections |
| Content maps (SC-MAP-*) | `test/zz-contentMaps.test.ts` — mock mailer; `ensureContentTables` (pulls `ensureContentMapTables`); cover create+verify gate SC-MAP-01…03, seats clamp SC-MAP-05, list visibility SC-MAP-06/07, submit starts gate SC-MAP-09…13, shared staff queue type badge + approve/needs_revision SC-MAP-14…18, author delete SC-MAP-19/20, soft-unpublish cascade-cancel + mail SC-MAP-21…27, room create uses map snapshot (no SC-MAP-28 ignore); cancel keeps working → list draft SC-MAP-41/42; live staff-save clears retained working SC-MAP-64; `keepLatestRequestListener` after boot |

Mocha picks up `test/**.test.ts` via the npm script. Mirror room names under
`test/` as rooms grow; keep relative imports to `../src/...`.

```typescript
import assert from "assert";
import { ColyseusTestServer, boot } from "@colyseus/testing";
import { JWT } from "@colyseus/auth";
import appConfig from "../src/app.config.js";
```

## Workflow

1. Read the SUT (room, schema, `app.config` room registration, HTTP surface)
   and note registered room names (`lobby` + `tourist`).
2. Produce a test plan with two sections: **What needs to be mocked / stubbed**
   and **What to verify**.
3. Place or extend a file under `test/` as `*.test.ts`, following the harness
   below and the coverage topics.
4. Cover success and failure paths that exist in the SUT (valid JWT join,
   invalid/missing token, illegal `move`, schema fields after join/move,
   lobby live-list `+` / `-` when applicable, JWT-gated HTTP like `GET|POST /api/theme`).
5. Run `npm test` from the server package root (optionally a single file if mocha
   path filtering is used); fix failures before claiming done.

## Test Plan

### What Needs To Be Mocked / Stubbed

Colyseus tests usually boot the real `appConfig` — prefer that over mocking
the framework. Stub only when the SUT would hit something you must not run:

- External side effects beyond the in-process SQLite user store (if a test
  would call out over the network).
- Time-dependent rules only if the room uses clocks you need to control
  (document the stub; do not invent fake timers APIs unused in the repo).

Do **not** mock `JWT.verify` when testing `onAuth` — use real `JWT.sign` /
  bad tokens so the gate matches production. Do **not** mock `@colyseus/schema`
  when asserting synced state.

### What To Verify

Use these categories only when the SUT has relevant behavior:

- Room connect: `sessionId` matches; `onAuth` userdata reaches `onJoin`.
- Auth failure: missing / invalid token → connect rejects (client cannot join).
- Schema sync: after join, client-visible state matches room —
  `phase` / `maxSeats` / `countdownRemaining` (+ legacy `started`), `seats` Map
  (`touristId` + `pieces` keyed by side `N|E|S|W` →
  `{ row, col, finished }` by pieceId — **empty until playing** + `connected` /
  `reconnectUntil` / `ready` / `finishPlace` / `timeExpired`),
  `currentTurnSessionId`, `turnUntil`, `turnBudgetSeconds`,
  `nextFinishPlace`, and `removedTaskKeys`. Assert deferred pieces then
  materialize / free start cells; leave reopens seating **only in waiting**;
  join in countdown/playing is spectator (SC-PIECE-01…08 / SC-PIECE-19 in
  `test/MyRoom.test.ts`). Also cover reconnect grace SC-PIECE-11…16 and start
  capacity SC-START-* (maxSeats create, ready → countdown → playing; move gated
  on playing).
- Messages / turn / timer / budgets: cover SC-MOVE-* in `test/MyRoom.test.ts`
  (first seated holds turn; join-order rotation; legal orthogonal/diagonal;
  occupied/non-playable reject; out-of-turn / spectator / pre-playing / finished /
  time-expired / no-steps reject; **successful `move` does not advance turn**;
  `peek`/`peekPlace`/`peekSubmit`/`endTurn`; private `budgets`; grant multi +1/+1 /
  leftover become-current → ∞ both, **no** +1 grant (already-current→leftover no re-grant — SC-MOVE-40/50);
  leftover ∞ peeks+steps (`maxSeats≥2`); single-player maxSeats=1 finite +1/+1 / no deadline / no-actions +1/+1 refresh (SC-START-14 / SC-MOVE-100…106); auto-end (keep turn when (peeks≥1 ∨ ∞) ∧ live `*` — flipped at peeks=0 does **not** keep, SC-MOVE-95); timeout force incorrect KEEP open peek; permanent leave
  advances; offline grace keeps turn for non-finished; deadline keeps ticking when armed;
  multi 60s auto-pass; leftover **60s** → `timeExpired`; SC-MOVE-48/97/98 rewritten (**no** steps-exhaustion / no time-lock from steps; `evaluateSoloStepsExhaustedForTests` removed). Also SC-BOARD-07… (reward bag,
  Correct removes tile / Incorrect KEEP, holes **landable**). Use `forcePlaying` (clears deadline) /
  `forcePlayingWithTimer` / `waitForPhase` helpers; accelerate clocks with
  `setTurnBudgetsForTests` + `resetTurnBudgets` in `beforeEach`/`afterEach`.
  Zero trap presentation budgets in `beforeEach` via
  `setTrapPresentationBudgetsForTests({ moveAnimMs: 0, catapultMs: 0, brokenMs: 0, grilleMs: 0 })`
  + `resetTrapPresentationBudgets` in `afterEach` so paced pipeline finishes inside short `waitMs`
  (override non-zero only for SC-MOVE-90…93 mid-hop / idle re-eval asserts).
  Pure rules: `test/touristMove.test.ts` (incl. finished occupancy /
  `finished` reject / `hasLegalMove` / `hasLegalPeek` / removed holes landable).
- Finish: cover SC-FINISH-* (center land → `piece.finished`; 4th finish →
  `finishPlace = nextFinishPlace++`; turn skips finished / time-expired; all
  finished clears turn; join in playing is spectator (no mid-join seat); finished may still `say`).
- Preset say / ready: cover SC-SAY-* and ready-broadcast cases (known preset
  broadcast; `ready` message → say preset `ready` bypassing live cap; raw say
  `ready` rejected; non-whitelist / spectator / offline grace silent reject;
  max 3 live / `SAY_TTL_MS`). Assert via `waitForMessage('say')` — **not** schema.
- Listing: live LobbyRoom — after `createRoom("tourist")`, lobby client
  receives `+`; after dispose, receives `-` (SC-LOBBY-02/03). HTTP
  `GET /rooms/tourist` remains optional fallback.
- Preference HTTP: `GET`/`POST /api/theme` — unauthenticated / anonymous rejected;
  registered JWT persists `theme`, returns it on next login, `GET` returns
  profile after POST with the same JWT without re-login, and an older session
  JWT also sees a theme saved from another session (`test/theme.test.ts`).

Formulation rules:

- Name the condition being tested.
- Assert outward contract (session, state fields, HTTP JSON), not private
  room fields with no sync.
- Cover both success and failure when the SUT branches on them.

Examples:

```text
Verify JWT room connect:
- Valid JWT.sign payload: connectTo succeeds; client.sessionId === room.clients[0].sessionId
- Missing/invalid token: connect rejects / join fails

Verify seating / pieces (SC-PIECE):
- First join (waiting): seat has touristId 1…4 and **no pieces** until playing
- After enter playing / `forcePlaying`: `touristsPerPlayer` pieces on free map starts via `pickMinDistanceFloorRandomStarts` (floor+random; not N/E/S/W sides; SC-PIECE-50)
- Two seats: unique touristId; no shared (row,col) among any pieces after materialize
- Fill maxSeats → further joiner is spectator; leave while under maxSeats reopens seat **only in waiting**; join in countdown/playing is spectator (SC-PIECE-19)

Verify start / capacity (SC-START / SC-LOBBY-22):
- create via mapId/packId/taskSetIds + `maxSeats` (`1…map.players`; omit → `min(2, map.players)`; invalid/out-of-range → reject `invalid_max_seats`)
- metadata.maxSeats = chosen capacity; metadata.players may still mirror map snapshot
- metadata.seats = occupied seated count (not clients)
- Full table while waiting → countdown (COUNTDOWN_SECONDS) → playing (+ materialize; turn deadline unless maxSeats=1 — SC-START-14)
- Underfilled ≥2: all ready → same countdown; single seated under maxSeats≥2: ready rejected
- Leave/drop during countdown does not cancel; moves rejected until playing

Verify reconnect grace (SC-PIECE-11…16):
- Unexpected drop (client.reconnection.enabled=false; leave(false)): seat held;
  connected=false; reconnectUntil ≈ now+RECONNECT_GRACE_SECONDS*1000
- reconnect(token) within grace: same sessionId/touristId/pieces; connected=true; reconnectUntil=0
- Grace timeout: seat removed; kind/cells reusable; subsequent seat only while waiting
- Last seated permanent leave closes room even with spectators
- Observer sees connectivity fields sync (SC-PIECE-16)

Verify move / turn / timer / budgets (SC-MOVE + SC-BOARD):
- First seated holds `currentTurnSessionId`; successful `move` spends a step and
  **does not** advance the queue — advance via `endTurn` / auto-end / timeout /
  full-seat finish (skip finished / time-expired)
- Legal orthogonal/diagonal one-step: piece row/col update; illegal/out-of-turn/
  spectator/pre-playing/finished/time-expired/no-steps: unchanged
- `peek` → shared session; every open (fresh **or** flipped) spends 1 peek in finite mode (SC-BOARD-45 / SC-MOVE-94); peeks=0 rejects both (incl. flipped); solo ∞ no decrement; `peekSubmit` Correct → +difficulty steps + `"r,c"` in
  `removedTaskKeys` (**landable**) + `peekClose` without `reason`; Incorrect KEEP + `peekClose.reason === 'wrong'` (SC-BOARD-44/70); multi peeks while peeks remain;
  auto-end advances when only flipped at peeks=0 (SC-MOVE-95); leftover ∞ peeks+steps (`maxSeats≥2`); single-player maxSeats=1 finite +1/+1 / no deadline / no-actions refresh (SC-START-14 / SC-MOVE-100…106); become-current into leftover → ∞ / no +1; already-current→leftover → ∞; SC-MOVE-48/97/98 → **no** steps-exhaustion time-lock
- Permanent leave of current advances turn; offline grace does not (non-finished);
  turnUntil keeps ticking; open peek → force incorrect KEEP: turn timeout → `peekClose.reason === 'timeout'` (SC-MOVE-42 / SC-BOARD-70); leave / endTurn → `'wrong'`
- ≥2 eligible: `turnBudgetSeconds===60`; timeout → advance without move; leftover:
  `===60`; timeout → `timeExpired`; single-player: `turnUntil`/`turnBudgetSeconds` stay `0`; timeout must not `timeExpired` (`onTurnTimeoutForTests`)
- `setTurnBudgetsForTests(multi, solo)` + `resetTurnBudgets()`; `forcePlaying` clears deadline; `forcePlayingWithTimer` uses `enterPlaying`

Verify finish (SC-FINISH):
- Legal move onto center → `piece.finished=true`; finished piece ignored for occupancy
- Seat’s 4th finished piece → `finishPlace = nextFinishPlace` then increment; seat stays seated
- Finished seat cannot `move`; may still `say`; turn never assigned to `finishPlace > 0`
- When every remaining seat is finished, `currentTurnSessionId === ""`; join in playing stays spectator (no mid-join seat)

Verify preset say (SC-SAY) + ready:
- Known `presetId` hello|luck → all clients get `say` `{ sessionId, presetId, at }`
- `ready` message → seat.ready + say preset `ready` (bypass live cap); raw say `ready` rejected
- Unknown / free text / spectator / offline grace → no broadcast
- Seated off-turn may say; spectators see seated say
- Fourth concurrent live say rejected; after `SAY_TTL_MS` may send again

Verify live lobby listing:
- joinOrCreate("lobby", { filter: { name: "tourist" } }); createRoom("tourist", { maxSeats }) → lobby receives +
- room.disconnect() → lobby receives -

Verify theme preference HTTP:
- No token / anonymous: GET/POST /api/theme reject (401/403)
- Registered: POST { theme: "dark" } → login userdata.theme === "dark"
- Registered: POST then GET /api/theme with same JWT → theme without re-login
- Cross-device: older session JWT GET returns theme saved from another session POST
```

## Coverage Topics

### Room connect with JWT

Canonical pattern (`test/MyRoom.test.ts`):

```typescript
describe("testing your Colyseus app", () => {
  let colyseus: ColyseusTestServer<typeof appConfig>;

  before(async () => (colyseus = await boot(appConfig)));
  after(async () => colyseus.shutdown());

  beforeEach(async () => {
    resetTurnBudgets();
    // Zero trap presentation so paced pipeline finishes within short waitMs.
    setTrapPresentationBudgetsForTests({
      moveAnimMs: 0,
      catapultMs: 0,
      brokenMs: 0,
      grilleMs: 0,
    });
    await colyseus.cleanup();
  });

  afterEach(() => {
    resetTurnBudgets();
    resetTrapPresentationBudgets();
  });

  it("connecting into a room with JWT", async () => {
    const token = await JWT.sign({ id: 1, username: "test" });
    colyseus.sdk.auth.token = token;

    const room = await colyseus.createRoom("tourist", {});
    const client1 = await colyseus.connectTo(room);

    assert.strictEqual(client1.sessionId, room.clients[0].sessionId);
  });
});
```

Always use `createRoom("tourist", …)` matching `app.config.ts`. Include lobby live-list cases when changing listing / metadata. Import `setTrapPresentationBudgetsForTests` / `resetTrapPresentationBudgets` from `MyRoom` alongside turn-budget helpers.

### onAuth failure

- Omit `colyseus.sdk.auth.token`, or set a garbage string.
- Assert that `connectTo` / join fails (rejected promise or error). Prefer
  matching how neighboring tests assert rejections (`assert.rejects`).
- Do not weaken `MyRoom.onAuth` / `JWT.verify` to make the test pass.

### Seating / pieces sync (SC-PIECE)

Canonical coverage lives in `test/MyRoom.test.ts`:

- First join (waiting) → seat+kind only, **no pieces**; on enter playing → `touristsPerPlayer` pieces on free map starts via `pickMinDistanceFloorRandomStarts` (SC-PIECE-50); `connected=true`, `reconnectUntil=0`, `ready=false`.
- Unique `touristId` among seats; no shared cell among any pieces in the room.
- Fill `maxSeats` → further joiners are spectators; leave while under maxSeats reopens a seat **only in waiting**; join in countdown/playing is spectator (SC-PIECE-19); leave/grace in playing does not reopen (SC-PIECE-08/14/21).
- Start: create `{ mapId, packId, taskSetIds, maxSeats? }` (omit → min(2, map.players); invalid → reject); full table (incl. maxSeats=1 — SC-START-14) or all-ready underfilled → countdown → playing (SC-START-*).
- Unexpected drop → hold seat for `RECONNECT_GRACE_SECONDS` (SC-PIECE-11…14); `reconnect(token)` restores online; grace timeout removes; empty seated → dispose with spectators (SC-PIECE-15); connectivity sync (SC-PIECE-16).

Helpers in that file (`listPieces`, `allRoomPieces`, `unexpectedDrop`, `assertOfflineGrace`, `forcePlaying`, `waitForPhase`, `placePiece`, `touristCreateOptionsForTests`)
are the preferred assertion style — extend them rather than inventing a parallel
seat-flat `side`/`row`/`col` model. Grace-timeout / countdown cases may need `this.timeout(…)` above the default 15s.

### Turn / move (SC-MOVE) — knowledge economy

Canonical coverage: `test/MyRoom.test.ts` (SC-MOVE-* / SC-LOBBY-41 / SC-BOARD-80/81) + pure `test/touristMove.test.ts`.

**Canon now:** one board action per turn (`move` or `returnFromFinish`); free `rescue` before board action; private `knowledge` (+ `outcome?` on finish/cut); open-on-land peek; exclusive seed **15%/20%** (create density options ignored — SC-LOBBY-40/41); multi **60s** `turnUntil` when ≥2 eligible; leftover/single-player **no** deadline / **no** leftover `timeExpired`; all-jail **wait/skip** (pieces stay trapped; **no** teleport / **no** `allJailWarning`; become-current `allJailSkip` when all unfinished trapped **and** `!hasLegalReturn` **and** eligible ≥2; keep turn when return legal — SC-MOVE-126/127 / SC-AI-17) → advance. **Retired:** steps/peeks budgets, `endTurn` success, `push` success, client peek-open, density seed 12/22/35%, all-jail start teleport.

- First eligible → `currentTurnSessionId`; advance after board action / peek resolve / multi timeout / finish-advance / leave-of-current (skip `finishPlace > 0`); leftover sole eligible stays current without wall-clock.
- Legal one-step `move` `{ pieceId, row, col }` spends the board action (not steps); land → paced traps → open-on-land Q&A or advance. Use `forcePlaying` / `setTurnBudgetsForTests` / `resetTurnBudgets` in isolation tests.
- Occupied / non-playable / out-of-turn / spectator / pre-playing / finished-seat / trapped → no move; `push` / client `peek` open / `endTurn` → reject.
- Grilles: fixed exclusive seed (not density UI); land → trap + `holdingGrilleKeys`; trapped rejects move; free `rescue` / `returnFromFinish`; all-jail keeps trapped + ticks `remainingTurns` (assert **no** `allJailWarning`); permanent leave clears that seat’s holding (SC-PIECE-28; onDrop grace does not). Pure helpers: `exclusiveGrilleCount` / `hasLegalRescue` / `validateReturnFromFinish`.
- Catapults / paced trap pipeline: exclusive **20%** after grilles; land → paced hop + presentation budget (SC-MOVE-78…93); `pendingTurnAdvance` until pipeline idle; helpers `setTrapPresentationBudgetsForTests` / `resetTrapPresentationBudgets` — production `CATAPULT_ANIM_MS = 1500`, broken **1200**. Assert seed counts **7 grille + 10 catapult** of 48 (SC-BOARD-80/81).
- All-jail: land-settle after trapping move still advances; become-current tick if still all-trapped **and** `!hasLegalReturn` → `allJailSkip` only when `countEligible() ≥ 2` (SC-MOVE-124/127); keep turn + no toast when return legal (SC-MOVE-126); bot stuck+return acts (SC-AI-17); no toast when eligible < 2 (SC-MOVE-125); assert **no** `allJailWarning`.
- Multi timeout while peek open → `peekClose.reason:'timeout'` + advance; non-current leave must **not** re-arm a fresh deadline for the current seat.
- Pure module tests cover playable set, Chebyshev, occupancy (ignores finished; trapped still occupy), exclusive seed counts without room I/O.

Server is authoritative; never assert by trusting a client-only board copy.

### Easy AI (SC-AI)

Canonical coverage: pure `test/botEasy.test.ts` + room cases in `test/MyRoom.test.ts` (SC-AI-*).

- Pure pick: center-race approach (equal-best reductions prefer still-present task — SC-AI-16), gated return (no return while a free unfinished piece can move), stuck return prefers task / nearer-to-task (`BotPickContext`; no knowledge/cut scoring) — SC-AI-04/11…14/16.
- Delays: only `MOVE_DELAY_MS`; full peek lower bound (N places + submit) exceeds one move sample — SC-AI-07; `ANSWER_DELAY_MS` retired.
- Room: effective AI private + join-deny + dispose; become-current schedules via sessionId helpers; open peek → successive append into dense `peekPlacements` (+ seeded `peekPoolOrder`; each after MOVE_DELAY) → another MOVE_DELAY → correct `applyPeekSubmit` — SC-AI-05/15. Mocha: `setBotDelaysForTests(moveMs)` (optional second arg ignored).

### Finish (SC-FINISH)

Canonical coverage: `test/MyRoom.test.ts` (SC-FINISH-*) + finished cases in `test/touristMove.test.ts`.

- Center land → `piece.finished=true`; transfer piece carried → `delivered` (Map + public schema + `deliveredAt` on increase); re-send private `knowledge` (outcome ± write-through); finished pieces do not occupy cells.
- Full seat finish → `finishPlace = 1` + `knowledge.outcome = 'finish'` (no ranked places / place UX).
- Penultimate cut (`maxSeats≥2`): last seat `finishPlace = 1` + `outcome = 'cut'`; burn unfinished carried without adding to delivered (SC-FINISH-32/34). `maxSeats===1` skips cut.
- Finished seat rejects `move`; may still `say`; never holds `currentTurnSessionId`.
- All remaining seats finished → `currentTurnSessionId === ""`; join in playing stays spectator (SC-FINISH-07 / SC-MOVE-19).

### Preset say (SC-SAY) + ready

Canonical coverage: `test/MyRoom.test.ts` (SC-SAY-* / ready cases).

- Accept `hello` / `luck` → `broadcast('say', { sessionId, presetId, at })` to seated + spectators.
- `ready` message → `seat.ready` + say preset `ready` (bypass live cap); reject raw say `presetId: 'ready'`.
- Reject non-whitelist, spectator, offline-grace seat without broadcast (silent).
- Turn ownership not required; max `SAY_MAX_LIVE` (3) concurrent per session within `SAY_TTL_MS` (10s) — readiness broadcast bypasses the cap.
- Do **not** assert say via schema — use `client.waitForMessage('say')` / message listeners.
- TTL / countdown cases may need `this.timeout(…)` above the default.

### Schema sync assertions

- After `connectTo`, read synced state from the client SDK view or room state
  the harness exposes; assert fields the client SPA expects:
  `phase` / `maxSeats` / `countdownRemaining` (+ legacy `started`), `seats` →
  `touristId` + `pieces` by pieceId `{ row, col, finished, trapped }` + `connected` /
  `reconnectUntil` / `ready` / `finishPlace`, `currentTurnSessionId`,
  `removedTaskKeys`, `holdingGrilleKeys`, and `nextFinishPlace`.
- Do not assert legacy draughts fields (`board`, `currentTurn`,
  `players[].color`) — they are not in product schema.
- Do not assert hidden grille locations on schema — only revealed `holdingGrilleKeys`.

### Live lobby listing (SC-LOBBY-02 / SC-LOBBY-03 / SC-LOBBY-32)

- Client lobby uses Colyseus built-in `LobbyRoom` with filter `name: tourist`.
- Tests: `joinOrCreate("lobby", { filter })`, wait for `+` on create and `-` on dispose.
- `createRoom("tourist", …)` and loadtest `--room tourist` must match `app.config.ts`.
- HTTP `GET /rooms/tourist` is optional fallback coverage, not the primary UI path.
- **SC-LOBBY-32:** after `createRoom("tourist", { mapId, packId, taskSetIds, … })`, assert
  `room.metadata.taskSetLabels[].taskCount` equals create-time snapshot task counts per
  `taskSetId` (compatible fields `seats`/`maxSeats`/`packTitle`/`mapGrid` must not regress).
  Multi-set fixture: `seedExtraTaskSetOnFixturePackForTests(taskCount)` from
  `src/lib/roomContentSnapshot.ts` (adds an in-catalog set on the cached pack without
  mutating fixture `taskSetIds` — pass the returned id into create options).

## Test File Structure

```typescript
import assert from "assert";
import { ColyseusTestServer, boot } from "@colyseus/testing";
import { JWT } from "@colyseus/auth";
import appConfig from "../src/app.config.js";

describe("MyRoom", () => {
  let colyseus: ColyseusTestServer<typeof appConfig>;

  before(async () => {
    colyseus = await boot(appConfig);
  });

  after(async () => {
    await colyseus.shutdown();
  });

  beforeEach(async () => {
    resetTurnBudgets();
    setTrapPresentationBudgetsForTests({
      moveAnimMs: 0,
      catapultMs: 0,
      brokenMs: 0,
      grilleMs: 0,
    });
    await colyseus.cleanup();
  });

  afterEach(() => {
    resetTurnBudgets();
    resetTrapPresentationBudgets();
  });

  it("should connect with a valid JWT", async () => {
    const token = await JWT.sign({ id: 1, username: "test" });
    colyseus.sdk.auth.token = token;

    const room = await colyseus.createRoom("tourist", {});
    const client = await colyseus.connectTo(room);

    assert.strictEqual(client.sessionId, room.clients[0].sessionId);
  });
});
```

Conventions:

- Top-level `describe` named after the room / area under test.
- Prefer `it("should …")` or the existing connecting wording; stay consistent
  within a file.
- Always `boot` once per suite, `cleanup` in `beforeEach`, `shutdown` in
  `after`.
- Use `assert` / `assert.strictEqual` / `assert.rejects` — not Jest `expect`.
- Room name in tests must match `app.config.ts` (`tourist`).

## Helpers (optional, keep in-file)

Prefer small local helpers in the test file over new packages:

```typescript
async function connectWithUser(
  colyseus: ColyseusTestServer<typeof appConfig>,
  roomName: string,
  user: { id: number; username: string },
) {
  const token = await JWT.sign(user);
  colyseus.sdk.auth.token = token;
  const room = await colyseus.createRoom(roomName, {});
  const client = await colyseus.connectTo(room);
  return { room, client, token };
}
```

Share helpers only when a second test file needs them (`test/helpers/…`);
default is a single `SKILL.md` and in-file helpers — no separate md required.

## Checklist Before Finishing

- Test plan covered; success and failure for auth/join (and move/schema when
  present).
- File is `test/**/*.test.ts` with relative imports to `src/**/*.js`.
- Harness: `boot` → `cleanup` → `shutdown`; JWT via `@colyseus/auth`.
- Room name matches `app.config.ts` registration (`tourist`; also cover `lobby` live-list when changing listing).
- No Jest / babel / Vitest APIs or config files.
- Ran `npm test` from the server package root; failures fixed before claiming done.

## Anti-Patterns

```typescript
// Jest / Vitest — wrong stack
import { describe, it, expect, jest } from "@jest/globals";
jest.mock("../src/rooms/MyRoom.js");
expect(x).toBe(y);

// babel-jest / .cjs tests — not used here
// test/MyRoom.test.cjs

// Skipping JWT when room uses onAuth
// colyseus.connectTo(room) without colyseus.sdk.auth.token

// Hard-coding a room name that does not match app.config.ts (`tourist` / `lobby`)
// without updating registration + tests + loadtest together

// Skipping npm test after adding or changing tests
```
