---
name: work-with-rooms
description: >-
  Use when adding, changing, reviewing, or debugging Colyseus Room handlers in
  the happy-tourist tourist server: MyRoom lifecycle (onAuth / onCreate /
  onJoin / onDrop / onReconnect / onLeave / onDispose), tourist reconnect grace
  vs LobbyRoom fire-and-forget, room registration in app.config (lobby +
  tourist + enableRealtimeListing), mapId/packId/taskSetIds + maxSeats
  (1…map.players; omit → min(2, map.players); density keys ignored) +
  opponentMode people|ai (effective AI = ai ∧ maxSeats≥2 → private + bots) /
  waiting-only seating / deferred pieces / seat connectivity / start phase,
  consented leave clears holding grilles (SC-PIECE-28) + owner trainingPause
  (SC-MOVE-142; not onDrop grace), onDispose cancels paced trap pipeline +
  training pause, JWT room gate, or aligning room name with client TOURIST_ROOM.
---

# Work With Rooms

Use this skill for **authoritative Colyseus Room handlers** in `happy-tourist-server`.

Room lifecycle and join gate live in **`src/rooms/MyRoom.ts`**. Registration lives in **`src/app.config.ts`**. Do **not** put board rules or move validation in Express routes.

Skills path: `happy-tourist-meta/.agents/skills/server/`. Runtime paths below are relative to this server repo root; sibling client is `../happy-tourist.github.io`.

Client counterpart (Pinia connect / leave / listeners):  
`happy-tourist-meta/.agents/skills/client/work-with-rooms/SKILL.md` (and lobby list: `work-with-lobby`).

**There is no separate `server/work-with-lobby` skill** — lobby policy for this package is documented here under Registration / LobbyRoom.

Coordinate with sibling skills when they exist: `work-with-schema`, `work-with-messages`, `work-with-game`.

## Map Of Pieces

| Layer | Path | Role |
|-------|------|------|
| Registration | `src/app.config.ts` | `lobby: defineRoom(LobbyRoom)`; `tourist: defineRoom(MyRoom).enableRealtimeListing()` |
| Game handler | `src/rooms/MyRoom.ts` | `Room` subclass: `onAuth`, `onCreate`, `onJoin`, `onDrop`, `onReconnect`, `onLeave`, `onDispose`; `onMessage('move'|'rescue'|'returnFromFinish'|'ready'|'say'|'trainingPause'|…)` |
| Schema | `src/rooms/schema/MyRoomState.ts` | Synced: `phase` / `maxSeats` / `grid` / `touristsPerPlayer` / peek session / `countdownRemaining` + seats (pieces by pieceId + `isBot`) + turn + `removedTaskKeys` + grilles/catapults |
| Snapshot | `src/lib/roomContentSnapshot.ts` | Immutable map+pack load on create |
| Geometry | `src/game/boardGeometry.ts` | Parse grid → playable/task/center |
| Easy AI | `src/game/botEasy.ts` | Center-race pick + gated return; `MOVE_DELAY_MS` only (`ANSWER_DELAY` retired); room spawns `bot:N` + schedules — see `work-with-game` |
| Tests | `test/MyRoom.test.ts` (+ `test/botEasy.test.ts`) | JWT, tourist connect; capacity/start (SC-START-*); seating/deferred pieces (SC-PIECE-*); turn/move/knowledge/grille/catapult/`trainingPause` (SC-MOVE-* incl. 140…144); finish/cut (SC-FINISH-*); say (SC-SAY-*); lobby (SC-LOBBY-*; density retired SC-LOBBY-40/41); AI (SC-AI-* incl. SC-AI-20 pause idle; private/join-deny/dispose) |
| Loadtest | `loadtest/example.ts` | `joinOrCreate`; `--room tourist` |

Registered room keys today: **`lobby`** (built-in listing) and **`tourist`** (playable `MyRoom` with realtime listing). Client `TOURIST_ROOM` / `LOBBY_ROOM` match these names — do not reintroduce `my_room`.

Constants: `RECONNECT_GRACE_SECONDS = 30`, `COUNTDOWN_SECONDS = 5`. Multi turn deadline: `TURN_BUDGET_SECONDS = 60` when ≥2 eligible (`turnUntil` / `turnBudgetSeconds`; mocha `setTurnBudgetsForTests` / `resetTurnBudgets`). Solo leftover wall-clock (`SOLO_BUDGET_SECONDS`) stays retired — never arms permanent `timeExpired`. Trap presentation budgets shared with client (`MOVE_ANIM_MS`, `CATAPULT_ANIM_MS`, `CATAPULT_BROKEN_PRESENTATION_MS`, `GRILLE_ANIM_MS`) — mocha: `setTrapPresentationBudgetsForTests` / `resetTrapPresentationBudgets`. Paced trap pipeline / knowledge / open-on-land: `work-with-game`.

## Lifecycle Flow

```text
client create({ mapId, packId, taskSetIds, maxSeats?, opponentMode? }) / joinById / joinOrCreate / reconnect('tourist')
        │  (density keys ignored; opponentMode ai∧maxSeats≥2 → private + bots)
        ▼
  static onAuth(token)     ← JWT.verify; fail → reject join
        │  returns userdata → onJoin(…, auth)
        ▼
  onCreate(options)        ← async once per room instance
        │  setState; loadRoomContentSnapshot(options) → maxSeats=chosen≤map.players + grid + pack
        │  refreshMetadata({ title, status, maxSeats, seats, mapGrid, packTitle, taskSetLabels[+taskCount], … })
        │  onMessage('move'|'rescue'|'returnFromFinish'|'peek*'|'push'|'endTurn'|'ready'|'say'|'trainingPause')
        │  (push/peek-open/endTurn reject; trainingPause room-private; enableRealtimeListing → LobbyRoom)
        ▼
  onJoin(client, options, auth)
        │  seat only if phase===waiting && seats.size < maxSeats; else spectator
        │  touristId + kind; pieces deferred until playing (materialize on enterPlaying)
        │  connected=true; reconnectUntil=0; ready=false; timeExpired=false
        │  maybeStartCountdown (full table → countdown)
        ▼
  onDrop(client)           ← unexpected disconnect (seated only)
        │  connected=false; reconnectUntil=now+30s; allowReconnection(client, 30)
        │  spectators: no hold; does not cancel countdown; does NOT clear trainingPause
        ▼
  onReconnect(client)      ← within grace
        │  connected=true; reconnectUntil=0; same seat/pieces
        ▼
  onLeave(client)          ← consented leave, grace timeout, or reconnect denied
        │  if owner of trainingPause → clearTrainingPause({ abandoningSessionId })
        │  delete seat; refreshMetadata; maybeStartCountdown (remaining all-ready)
        │  seating for subsequent joins only while phase===waiting (D13)
        │  if seats.size===0 → disconnect() (spectators do not hold room)
        ▼
  onDispose()              ← cancel trap pipeline + clear trainingPause (+ clearTurnDeadline); lobby `-`
```

### Hook responsibilities

| Hook | Do here | Don't |
|------|---------|--------|
| `static onAuth` | `JWT.verify(token)`; return userdata | Trust client-supplied identity without JWT |
| `onCreate` | `setState`; **async** `loadRoomContentSnapshot(options)` → parse `maxSeats` (`1…map.players`; omit → `min(2, map.players)`; invalid → reject) + `opponentMode` (explicit `'ai'` only) + `grid` + pack; ignore density keys; effective AI → `setPrivate(true)`; `phase=waiting`; `refreshMetadata` (people listing); register move/rescue/return/peek*/push/endTurn/ready/say (push/peek-open/endTurn reject); do **not** set `maxClients = maxSeats` | Mutate board from HTTP; force `maxSeats = map.players` without host choice; revive density seed options; treat maxSeats=1+ai as effective AI |
| `onJoin` | People: seat only while `waiting` under `maxSeats`. Effective AI: first human seats + `spawnBotSeats()` → countdown; further humans → `ai_room_join_denied` (no spectator). Unique `touristId`; pieces deferred; `isBot:false` for humans; `ready=false`; `timeExpired=false` | Cap with `maxClients`; seat during `countdown`/`playing`; invent pieces in waiting; silent-spectator into AI rooms |
| `onDrop` | Seated human: mark offline + `allowReconnection(client, 30)`; hold seat/pieces; do not cancel countdown; do **not** pause turn deadline. Bots never grace | Treat unexpected drop as immediate seat delete; grace for spectators/LobbyRoom/bots |
| `onReconnect` | Restore seat online (`connected=true`, `reconnectUntil=0`) | Re-assign a new seat / touristId |
| `onLeave` | Clear holding grilles of this seat’s trapped cells (SC-PIECE-28), then permanent remove seat; subsequent joins get seats only while `phase === 'waiting'`; refreshMetadata; maybeStartCountdown; if zero seats → `disconnect()`. Effective AI: zero **human** seats → `disconnect()` even if bots remain; clear bot timers | Leave stale seats; leave orphan holding grilles; clear holding on `onDrop` grace; keep AI room alive on bots alone; clear others' `ready` on leave; reopen seating in countdown/playing |
| `onDispose` | Bump `trapPipelineGeneration` + clear `trapPipelineActive` / `pendingTurnAdvance` / training-pause fields; `clearTurnDeadline()` + cleanup other timers / logs | Assume clients still connected; leave dangling turn / trap pipeline / pause timeouts |

## Current Room (`MyRoom.ts`)

```ts
export const RECONNECT_GRACE_SECONDS = 30;
export const COUNTDOWN_SECONDS = 5;
export let TURN_BUDGET_SECONDS = 60;
export let SOLO_BUDGET_SECONDS = 60;

export class MyRoom extends Room<{ state: MyRoomState }> {
  static async onAuth(token: string, _options: any, _context: any) {
    const userdata = await JWT.verify(token);
    return userdata;
  }

  async onCreate(options: any) {
    this.setState(new MyRoomState());
    // await loadRoomContentSnapshot(options) → maxSeats=chosen≤map.players, grid, packTitle, …
    this.state.phase = "waiting";
    this.refreshMetadata(); // title / status / maxSeats / seats / mapGrid / packTitle / taskSetLabels[+taskCount] / …
    this.onMessage("move", …);
    this.onMessage("peek", …);
    this.onMessage("peekPlace", …);
    this.onMessage("peekSubmit", …);
    this.onMessage("ready", …);
    this.onMessage("say", …);
  }
  onJoin(client: Client, _options: any, auth: any) { /* seat+kind only in waiting under maxSeats; pieces deferred; maybeStartCountdown */ }
  onDrop(client: Client, _code?: number) { /* seated: offline + allowReconnection(30); deadline keeps ticking */ }
  onReconnect(client: Client) { /* seat online again */ }
  onLeave(client: Client, _code?: number) { /* clear holding of seat’s trapped cells (SC-PIECE-28); delete seat; empty → disconnect(); no seating reopen outside waiting */ }
  onDispose() { /* cancel trap pipeline generation; clearTurnDeadline() */ }
}
```

- `onAuth` is **static**; invalid JWT throws → client cannot connect.
- `auth` in `onJoin` is the userdata returned from `onAuth`.
- `refreshMetadata` feeds LobbyPage: `{ title, status, maxSeats, seats, mapGrid?, packTitle?, taskSetLabels?: [{ taskSetId, authorDisplayName?, taskCount }] }` — `seats` = occupied seated count; `status` is `playing` only when `phase === 'playing'` (else `waiting`, including countdown); per-set **`taskCount`** = create-time snapshot task count for that set (SC-LOBBY-32; UI shows ordinals+counts, not author).
- Consented client `leave()` goes straight to `onLeave` (no grace) → clear that seat’s holding grilles before seat delete (SC-PIECE-28). Unexpected drop uses Colyseus `onDrop` → `allowReconnection` (holding stays while grace holds the seat).
- Seating / start / reconnect / grille leave-clear details: `work-with-game` / `work-with-schema`.

## Registration And Live Lobby

```ts
// src/app.config.ts
import { defineRoom, LobbyRoom, /* … */ } from "colyseus";

rooms: {
  lobby: defineRoom(LobbyRoom),
  tourist: defineRoom(MyRoom).enableRealtimeListing(),
},
```

| Client action | Needs server |
|---------------|--------------|
| `joinOrCreate('lobby', { filter: { name: 'tourist' } })` | Key `lobby` → built-in `LobbyRoom` |
| Live `rooms` / `+` / `-` updates | `.enableRealtimeListing()` on `tourist` |
| `client.create('tourist', { mapId, packId, taskSetIds, grilleDensity?, catapultDensity? })` / `joinById` / `reconnect` | Key `tourist` in `rooms` + MyRoom grace hooks |
| `client.http.get('/rooms/tourist')` | Same (HTTP listing still available; UI uses LobbyRoom) |

Without `.enableRealtimeListing()`, lobby subscribers will not get create/dispose updates for `tourist`.

### LobbyRoom policy (D7 — no server lobby skill)

- Lobby is **listing only**. Do **not** call `allowReconnection` for LobbyRoom; do **not** add seat/connectivity grace for lobby subscribers.
- Dropped lobby clients are not held; client quietly resubscribes (see client `work-with-lobby`).
- Tests / loadtest use room name **`tourist`** (not `my_room`). Lobby listing tests cover SC-LOBBY-02 / SC-LOBBY-03.

## Intended Match Rules (Product)

Align with client Pinia expectations:

| Concern | Target |
|---------|--------|
| Capacity | No `maxClients = maxSeats`; seated ≤ `maxSeats` (`1…4`, chosen ≤ map.players) via seats check; spectators may join |
| Seats | Unique `touristId` 1…4; pieces deferred until `playing` (`touristsPerPlayer` pieces by pieceId on free start cells — see `work-with-game`); **new human seat only while `phase === 'waiting'`** and under maxSeats (people); AI fills remainder with `bot:N` / `isBot` |
| Connectivity | `connected` + `reconnectUntil` on Seat; online at assign; `timeExpired` unused (always false); bots stay `connected: true` without Client |
| Start | `phase` waiting → countdown → playing (+ materialize; turn deadline unless maxSeats=1); full table (incl. maxSeats=1 / AI-filled) or all-ready underfilled; legacy `started` mirrors `phase === 'playing'` |
| Turn timer | Multi ≥2 eligible: `TURN_BUDGET_SECONDS=60` + `turnUntil` / `turnBudgetSeconds`; leftover sole eligible / single-player: inactive; never leftover `timeExpired`; `trainingPause` parks `turnUntil=0` (room-private) — see `work-with-game` |
| Status metadata | `waiting` until `phase === 'playing'`; always publish `maxSeats` + occupied `seats` |
| Unexpected drop | Hold seat 30 s + `allowReconnection`; sync offline + deadline (SC-PIECE-11…14, 16); does not cancel countdown; does **not** clear `trainingPause` (SC-MOVE-142) |
| Consented leave | Immediate seat remove; owner `trainingPause` cleared (abandon path); free capacity does **not** reopen seating while phase is `countdown`/`playing` (SC-PIECE-07/08) |
| Empty seated | After permanent remove, `seats.size === 0` → `disconnect()` even with spectators (SC-PIECE-15 / D4) |
| Authority | Server mutates schema state; client only mirrors seats / presence / phase / renders |

Do not trust client-local board UI. Move validation belongs in the room (see `work-with-messages` / `work-with-game`).

## Client Protocol Expectations

From client rooms / lobby skills — server must provide **today**:

| Expectation | Notes |
|-------------|--------|
| Room type `tourist` | Registered key today; reconnect grace **only** here |
| Room type `lobby` | Built-in `LobbyRoom` for live list; **no** reconnect hold |
| Tourist board layout | Client-only tile geometry; server does **not** sync layout |
| Synced seats / phase / connectivity | `phase` / `maxSeats` / `countdownRemaining` + `seats` Map with `connected` / `reconnectUntil` / `ready` (+ legacy `started`) |
| Listing metadata | `title` / `status` / `maxSeats` / `seats` / `mapGrid` / `packTitle` / `taskSetLabels[+taskCount]` via `refreshMetadata` for LobbyPage cards (SC-LOBBY-32) |

Client: tourist token in `localStorage` + `reconnect` then `joinById`; lobby quiet resubscribe without token. Keep tourist rooms joinable by reconnection token within grace.

Do not treat legacy draughts `board` / `currentTurn` / cells `0`–`4` / `move` `{ from, to }` as current product requirements.

## Auth Gate

```ts
static async onAuth(token: string, _options: any, _context: any) {
  return await JWT.verify(token);
}
```

- Client sets `colyseus.sdk.auth.token` (JWT from `@colyseus/auth` login/anonymous).
- Tests: `JWT.sign({…})` then `colyseus.sdk.auth.token = token` before `createRoom` / `connectTo`.
- Secrets: `JWT_SECRET` (and related) in `.env.*` — not room-handler concerns beyond verify.
- LobbyRoom has no custom JWT `onAuth`; lobby screen is already behind client `requiresAuth`.

## Do / Don't

| Do | Don't |
|----|--------|
| Keep lifecycle in `MyRoom.ts` | Put match logic in `express(app)` routes |
| Register `lobby` + `tourist` with `.enableRealtimeListing()` | Reintroduce `my_room` or omit realtime listing |
| `allowReconnection` only on tourist seated `onDrop` | Add LobbyRoom grace / hold listing subscribers |
| Assign ≤`maxSeats` via seats check **only in `waiting`**; allow spectator joins | Cap the room with `maxClients = maxSeats`; seat during `countdown`/`playing`; gate seating only on legacy `started` |
| Prefer `phase` for start/move gates | Treat fourth-seat auto-`started` as current product |
| Dispose when last seated leaves (even with spectators) | Let spectators keep an empty-seated match alive |
| Return userdata from `onAuth` for `onJoin` | Skip JWT verify for "dev convenience" in committed code |
| Coordinate schema / messages / rules with sibling skills + client | Change state field names unilaterally |
| Update `test/MyRoom.test.ts` + loadtest when room name or auth changes | Assume tests still pass after rename |

## Change Checklist

1. Belongs in `MyRoom` lifecycle or `app.config` `rooms` map — not a new HTTP BFF.
2. Registration: `lobby` + `tourist` (+ `.enableRealtimeListing()` on tourist); no LobbyRoom `allowReconnection`.
3. `onAuth` still `JWT.verify`; userdata reaches seat assignment.
4. Seating + start phases/ready/countdown + consented vs unexpected leave/reconnect + empty-seated dispose are explicit; no `maxClients = maxSeats`.
5. Synced fields / messages match client skills (schema/messages/game) including connectivity, `phase`, `maxSeats`, `ready`.
6. Tests + loadtest use `tourist`; SC-PIECE + SC-START + SC-MOVE + lobby live-list covered where applicable.
7. Run `npm test` / `npm run build` from the server package root; fix failures before claiming done.

## Related

- Schema state: `.agents/skills/server/work-with-schema/SKILL.md` (when present)
- Messages: `.agents/skills/server/work-with-messages/SKILL.md`
- Tourist rules: `.agents/skills/server/work-with-game/SKILL.md` (when present)
- Locate files only: `.agents/skills/server/server-locate-change-points/SKILL.md`
- Server overview: `AGENTS.md` (Current vs client contract)
- Client lobby: `happy-tourist-meta/.agents/skills/client/work-with-lobby/SKILL.md`
- Client rooms (Pinia): `happy-tourist-meta/.agents/skills/client/work-with-rooms/SKILL.md`
