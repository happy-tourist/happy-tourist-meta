---
name: colyseus-client
description: >-
  Use when adding, changing, or reviewing Colyseus client I/O in the
  happy-tourist tourist SPA: Client singleton from src/boot/colyseus.ts,
  LobbyRoom live listing (subscribeLobby), room create/join/leave (map+pack+maxSeats+opponentMode;
  no density), room.send move/rescue/returnFromFinish/peekPlace/peekSubmit/say/
  trainingPause (push/peek-open/endTurn retired), private knowledge outcome ±
  write-through / public schema scores / allJailWarning (inert) / allJailSkip
  Notify, client.auth, Pinia auth/game stores, or VITE_COLYSEUS_URL /
  VITE_API_URL. Game message details: game-messages.md.
---

# Colyseus Client

Use this skill when adding or changing realtime / HTTP I/O in the **tourist client** (`happy-tourist.github.io`).

Stack: Vue 3 Composition API / `<script setup>`, Quasar 2, Pinia 4, TypeScript, `@colyseus/sdk` 0.18.

Sibling server: `../happy-tourist-server`. Coordinate room name, state schema, and message protocol with that package.

There is **no** axios layer and **no** BFF. Live lobby uses `LobbyRoom` WebSocket messages; gameplay uses room WebSocket messages. HTTP `client.http` is used for registered theme preference (`GET`/`POST` `/api/theme` in `stores/theme`) and support/admin (`stores/support` → `/api/support/*`, `/api/admin/*`); lobby listing still prefers live LobbyRoom (`GET /rooms/tourist` remains unused fallback).

## Specialized Topics

Read the matching file when the change involves that area (do not load every file at once):

| Topic | File |
|-------|------|
| Tourist room create + game `send*` / `onMessage` (knowledge economy) | [game-messages.md](game-messages.md) |


> **Knowledge economy (public standings):** create has no density; schema carries public `knowledge` / `deliveredKnowledge` / `deliveredAt`; private `knowledge` = `outcome` ± optional write-through; listen `knowledge` not `budgets`; push / peek-open / endTurn retired. Canonical message table: [game-messages.md](game-messages.md). Older sample snippets below that still show `budgets`/`grilleDensity`/`sendPush`/`sendEndTurn` are historical — do not copy them.

## Quick Reference

| Topic | Client pattern |
|-------|----------------|
| Client singleton | `export const client = new Client(import.meta.env.VITE_COLYSEUS_URL)` in `src/boot/colyseus.ts` |
| Prefer import | `import { client } from '@/boot/colyseus'` (also `$colyseus` on `globalProperties`) |
| Where I/O lives | Pinia stores only: `stores/auth.ts`, `stores/theme.ts` (preference HTTP), `stores/game.ts`, `stores/support.ts` (tickets/staff/admin HTTP) |
| Pages | Call store actions; do not call `client.*` from pages/components |
| Live lobby list | `subscribeLobby` → `joinOrCreate(LOBBY_ROOM, { filter: { name: TOURIST_ROOM } })` + `rooms` / `+` / `-` |
| HTTP fallback | `refreshRooms` → `client.http.get('/rooms/tourist')` — unused by LobbyPage; **not** `getAvailableRooms` |
| Theme preference | `stores/theme.ts` → registered `client.http.get('/api/theme')` restore (≠ JWT-only) + `post('/api/theme', { body: { theme } })` on toggle; guest uses `localStorage` only |
| Room names | `TOURIST_ROOM = 'tourist'`; `LOBBY_ROOM = 'lobby'` in `stores/game.ts` |
| Connect | `client.create` / `joinById` / `joinOrCreate` via game store actions |
| Game messages | See [game-messages.md](game-messages.md) — `move`/`rescue`/`returnFromFinish`/`peekPlace`/`peekSubmit`/`ready`/`say`; listen `knowledge` / `allJailWarning` / `peekClose` / `say`; push/peek-open/endTurn retired |
| Auth | `client.auth` — register / signIn / signOut / `onChange`; token key `colyseus-auth-token` |
| Env | `VITE_COLYSEUS_URL`, `VITE_API_URL` (typed in `env.d.ts`) |
| Errors | Store `error` string; pages show `q-banner` |
| Loading | Store flags (`auth.loading`, `game.listing`, `game.status`); reset in `finally` |
| Style | Prefer `async/await` + `try/catch` + `finally` |
| Commands | Agent runs `npm run lint` / `typecheck` / `build` from client package root; may start `quasar dev` for smoke when needed |

## Rules

| Do | Don't |
|----|--------|
| Import `client` from `@/boot/colyseus` | Create a second `Client`, or call `axios` / raw `fetch` for Colyseus |
| Keep Colyseus I/O inside Pinia (`auth`, `theme`, `game`) | Scatter `client.http` / `client.create` / `room.send` across components |
| List rooms via `subscribeLobby` (LobbyRoom `rooms` / `+` / `-`) | Poll `setInterval` + HTTP, or use `client.getAvailableRooms` |
| Restore/save registered theme via `stores/theme` → `GET`/`POST` `/api/theme` | Theme HTTP from page templates; JWT-only restore after reload; save guest theme to the server |
| Use `TOURIST_ROOM` / `LOBBY_ROOM` constants | Hardcode room names in multiple places or invent names without the server |
| Enter rooms via `createGame` / `joinGame` (`_enterRoom`) | Duplicate connect + `onStateChange` wiring in pages |
| Keep room I/O in Pinia `game` store | Call `room.send` from GamePage — use `sendMove` / `sendRescue` / `sendPush` / `sendReturnFromFinish` / `sendPeek` / `sendPeekPlace` / `sendPeekSubmit` / `sendEndTurn` / `sendSay` |
| Auth via `client.auth.*` in `stores/auth` | Import `@colyseus/auth` on the client (that package is **server-side**) |
| Catch into store `error`; clear loading in `finally` | Leave `listing` / `loading` stuck on reject |
| Pages → stores → `client` | Pages → `client` directly |
| Change contracts with `../happy-tourist-server` | Invent alternate move/turn shapes without lockstep |

## Client singleton

Implementation: `src/boot/colyseus.ts`.

```ts
import { defineBoot } from '#q-app';
import { Client } from '@colyseus/sdk';

export const client = new Client(import.meta.env.VITE_COLYSEUS_URL);

export default defineBoot(({ app }) => {
  app.config.globalProperties.$colyseus = client;
});
```

- One shared `Client` for the whole SPA.
- Prefer `import { client } from '@/boot/colyseus'` in `<script setup>` / stores.
- `$colyseus` is for Options API / templates only; do not use it as a second entry point for new code.
- Boot is registered in `quasar.config.ts` (`colyseus` boot file).

### Env

| Variable | Role |
|----------|------|
| `VITE_COLYSEUS_URL` | WebSocket / SDK endpoint (`new Client(...)`) |
| `VITE_API_URL` | HTTP base when needed (same host family as Colyseus) |

Local defaults: `.env.development` → `localhost:2567`. Production: `.env.production` / CI vars → `api.happy-tourist.ru` (WSS/HTTPS).

## Where Colyseus I/O lives

| Area | Store | SDK surface |
|------|-------|-------------|
| Auth | `stores/auth.ts` (setup store) | `client.auth.registerWithEmailAndPassword`, `signInWithEmailAndPassword`, `signInAnonymously`, `signInWithProvider('google')`, `signOut`, `onChange` |
| Lobby list | `stores/game.ts` → `subscribeLobby` / `unsubscribeLobby` | `joinOrCreate('lobby', { filter })` + messages `rooms` / `+` / `-` |
| HTTP fallback | `stores/game.ts` → `refreshRooms` | `client.http.get('/rooms/tourist')` (unused by LobbyPage) |
| Room lifecycle | `stores/game.ts` → `createGame` / `joinGame` / `leaveGame` | `client.create` / `joinById` / `joinOrCreate`, `room.leave` |
| Game board UI | `pages/GamePage.vue` | Layout + pieces / strip / presence / grilles / budgets / peek / rescue / push / return icon / say; calls store sends (no direct `room.send`) |
| Live state | `stores/game.ts` → `_attachRoom` | `onStateChange` (`seats`/`phase`/`maxSeats`/`grid`/`touristsPerPlayer`/peek session/`countdownRemaining`/`currentTurnSessionId`/`removedTaskKeys`/`holdingGrilleKeys`/`revealingCatapultKeys`/`brokenCatapultKeys`); `onMessage('say'|'budgets'|'allJailWarning'|'peekClose')` (+ synced peek); `onError`, `onLeave` |

Allowed dependency direction: `pages` → `stores` / `boot` / `components`. Keep all `client.*` and `room.*` I/O in stores.

### Existing actions (do not invent parallel names)

| Store | Actions / API |
|-------|----------------|
| `auth` | `register`, `login`, `loginAnonymously`, `loginWithGoogle`, `logout`, `whenReady` |
| `game` | `subscribeLobby`, `unsubscribeLobby`, `createGame`, `joinGame`, `rejoinGame`, `leaveGame`, `sendMove`, `sendRescue`, `sendPush`, `sendReturnFromFinish`, `sendPeek`, `sendPeekPlace`, `sendPeekSubmit`, `sendEndTurn`, `sendReady`, `sendSay` (`refreshRooms` HTTP unused) |

Pages already wired:

| Page | Calls |
|------|-------|
| `LoginPage` | `auth.register` / `login` / `loginAnonymously` / `loginWithGoogle` |
| `LobbyPage` | `subscribeLobby` / `unsubscribeLobby`, `createGame`, `joinGame`, `leaveGame` (session logout → App header, not this page) |
| `GamePage` | `game.rejoinGame(roomId)` on remount / soft-fail; pieces + grilles + presence + budgets + peek from store; move → `sendMove`; rescue/push/return → `sendRescue` / `sendPush` / `sendReturnFromFinish`; peek → `sendPeek` / `sendPeekPlace` / `sendPeekSubmit`; end-turn → `sendEndTurn`; say → `sendSay`; `leaveGame` |
| Router | `authGuard.ts`: `whenReady()` then silent guest / Login upgrade / staff-admin meta ([guards.md](../client-work-with-auth/guards.md)) |

## Auth (`client.auth`)

Token is managed by the SDK and persisted under **`colyseus-auth-token`**. Sync UI state from `client.auth.onChange` — do not hand-roll localStorage token logic.

```ts
client.auth.onChange((data) => {
  token.value = data.token ?? null;
  user.value = (data.user as AuthUser | null) ?? null;
  ready.value = true;
  resolveReady?.();
});
```

| Method | Store action |
|--------|--------------|
| `registerWithEmailAndPassword(email, password, options?)` | `register` — `options` e.g. `{ name }` passed to server `onRegisterWithEmailAndPassword` |
| `signInWithEmailAndPassword(email, password)` | `login` |
| `signInAnonymously(options?)` | `loginAnonymously` |
| `signInWithProvider('google')` | `loginWithGoogle` |
| `signOut()` | `logout` |

`whenReady()` resolves after the first `onChange` (session restore). Router `authBeforeEach` must `await auth.whenReady()` before silent guest / Login bounce / staff-admin redirects ([guards.md](../client-work-with-auth/guards.md)).

Pattern for auth actions — loading + error + `finally`:

```ts
async function login(email: string, password: string) {
  loading.value = true;
  error.value = null;
  try {
    await client.auth.signInWithEmailAndPassword(email, password);
  } catch (e) {
    error.value = e instanceof Error ? e.message : String(e);
    throw e;
  } finally {
    loading.value = false;
  }
}
```

## Live lobby listing (LobbyRoom)

Primary path — `subscribeLobby` / `unsubscribeLobby` (see `work-with-lobby`):

```ts
const lobby = await client.joinOrCreate(LOBBY_ROOM, {
  filter: { name: TOURIST_ROOM },
});
lobby.onMessage('rooms', (rooms) => { this.rooms = rooms ?? []; });
lobby.onMessage('+', ([roomId, room]) => { /* upsert */ });
lobby.onMessage('-', (roomId) => { /* remove */ });
```

- Room constants: `LOBBY_ROOM = 'lobby'`, `TOURIST_ROOM = 'tourist'`.
- `listing` flag during subscribe connect; clear in `finally`.
- LobbyPage: `onMounted` → `subscribeLobby`; `onUnmounted` → `unsubscribeLobby`. **No** `setInterval` poll.
- After successful tourist connect, `_enterRoom` does `void unsubscribeLobby()` (failed enter keeps lobby live; do not await leave).

### HTTP fallback (unused by LobbyPage)

`getAvailableRooms` was **removed** in Colyseus SDK 0.16+. `refreshRooms` still exists as unused HTTP fallback:

```ts
const { data } = await client.http.get(`/rooms/${TOURIST_ROOM}`);
this.rooms = (data ?? []) as RoomAvailable<GameRoomMeta>[];
```

Do **not** wire LobbyPage back to HTTP poll. Coordinate listing-shape / server registration with `../happy-tourist-server` (`lobby` + `tourist` + `.enableRealtimeListing()`).

## Rooms: create / join / leave

Room type constants:

```ts
export const TOURIST_ROOM = 'tourist';
export const LOBBY_ROOM = 'lobby';
```

| Intent | Store | SDK |
|--------|-------|-----|
| New room | `createGame(options?)` | `client.create(TOURIST_ROOM, options)` |
| Join by id | `joinGame(roomId, options?)` | `client.joinById(roomId, options)` |
| Join or create | `joinGame()` (no id) | `client.joinOrCreate(TOURIST_ROOM, options)` |
| Leave | `leaveGame()` | `room.leave()` (errors swallowed if already closed) |

All connect paths go through `_enterRoom`:

1. Set `status = 'connecting'`, clear `error`.
2. `await _leaveTouristRoom()` to detach any previous tourist room (lobby stays live during the attempt).
3. `await connect()`, then **immediately** `_attachRoom(room)` (register `onStateChange` / mirror before any other await), then **`void unsubscribeLobby()`** on success (SC-LOBBY-05/37 — initiate sync clear + timeout-bound leave; **do not** await leave completion before returning the room).
4. On failure: `status = 'idle'`, set `error`, rethrow (lobby subscription remains).

Do **not** await anything between `connect()` resolve and `_attachRoom` — the first `ROOM_STATE` can arrive in that gap and leave `seats` empty forever. Do **not** `await unsubscribeLobby()` in `_enterRoom` after attach either — hang leave would block create/join UX.

### State sync (`_attachRoom`)

Mirror seating + turn from schema.

| Field | Meaning |
|-------|---------|
| `phase` | `waiting` \| `countdown` \| `playing` — primary start gate; drives Pinia `status` |
| `maxSeats` / `countdownRemaining` | Capacity + authoritative countdown seconds |
| `started` | Legacy; client mirrors `phase === 'playing'` |
| `seats` Map | Key = `sessionId` → `touristId` + `pieces` (+ `finished`/`trapped`/`knowledge`/`remainingTurns`) + `deliveredKnowledge`/`deliveredAt` + connectivity + `ready` + `finishPlace` (gate) |
| `currentTurnSessionId` | Synced whose turn; `""` if no seated / all finished → getter `isMyTurn` |
| `removedTaskKeys` | Synced `"r,c"` holes after **correct** peek only; **landable** visual holes (stand-on-hole OK). Incorrect KEEP → no hole |
| `holdingGrilleKeys` | Synced revealed holding grille cells (`"r,c"`); overlay on GamePage |
| `revealingCatapultKeys` | Short-lived synced catapult cells for sequential client presentation (`"r,c"`); hidden unspent never sync; client `$patch` seats+revealing atomically (D13) |
| `brokenCatapultKeys` | Subset of revealing keys with no fling dest — client shows intact→broken holds then vanish (no travel) |
| `sessionId` | From `room.sessionId` — for `mySeat` / strip / turn check |

Private / optional — wire in `_attachRoom`:

| Message | Pinia fields |
|---------|--------------|
| `knowledge` `{ outcome?, delivered?, pieces? }` | `knowledgeOutcome`; optional write-through of scores (schema authoritative — D7) |
| synced peek session / optional `peekOpen` | `openPeek` |
| `allJailWarning` `{}` | **Inert** — keep `allJailWarning = false` (teleport modal retired; SC-MOVE-119) |
| `budgets` (legacy) | **Ignore** — hard-cut; no steps/peeks HUD |

Wire once in the store:

```ts
room.onStateChange((state) => {
  const s = state as TouristRoomState;
  this.sessionId = room.sessionId;
  this.phase = parsePhase(s.phase);
  this.started = this.phase === 'playing';
  this.maxSeats = /* integer 1…4 from s.maxSeats; else 2 */;
  this.countdownRemaining = /* floor of s.countdownRemaining */;
  this.currentTurnSessionId =
    typeof s.currentTurnSessionId === 'string' ? s.currentTurnSessionId : '';
  // seats[] incl. ready/connectivity/trapped …
  // removedTaskKeys[] / holdingGrilleKeys[] / revealingCatapultKeys[] / brokenCatapultKeys[] from sync
  this.status = this.phase === 'playing' ? 'playing' : 'waiting';
});

room.onMessage('budgets', (message) => { /* steps / peeks / budgetsInfinite=peeks∞ / peekedThisTurn legacy */ });
room.onMessage('peekOpen', (message) => { /* openPeek */ });
room.onMessage('peekClose', (message) => { /* clear openPeek; peekStatusFlash from correct + reason */ });
room.onMessage('allJailWarning', () => { this.allJailWarning = false; }); // inert SC-MOVE-119
```

`GamePage` may call `rejoinGame(roomId)` if Pinia lost the room after refresh / soft-fail / browser reopen (`localStorage` reconnection token → `reconnect`, clear stale on fail → `joinById`); failed rejoin → navigate to lobby. Board tile geometry from synced `grid` (`lib/boardGeometry`); seats + phase + connectivity + turn + removed tiles + holding grilles + catapult reveal keys + peek session come from sync; own budgets from private messages. Token details: `work-with-rooms`.

## Messages: game actions

| Direction | Name | Payload |
|-----------|------|---------|
| Client → server | `move` | `{ pieceId, row, col }` via `sendMove` when playing + `isMyTurn` (spends step; **no** turn advance; may trap) |
| Client → server | `rescue` | `{ pieceId }` via `sendRescue` |
| Client → server | `push` | `{ pusherPieceId, targetSessionId, targetPieceId, row, col }` via `sendPush` (−1 step; relocates target only; no turn advance) |
| Client → server | `returnFromFinish` | `{ pieceId, row, col }` via `sendReturnFromFinish` |
| Client → server | `peek` / `peekPlace` / `peekSubmit` | `{ pieceId }` / place / submit — shared Q&A (no stub Correct/Wrong) |
| Client → server | `endTurn` | empty via `sendEndTurn` |
| Client → server | `ready` | empty via `sendReady` |
| Client → server | `say` | `{ presetId }` via `sendSay` |
| Server → owner | `budgets` | `{ steps, peeks, infinite, peekedThisTurn }` |
| Server → owner | `peekOpen` | legacy optional; prefer synced peek session |
| Server → all | `peekClose` | `{ sessionId, correct, row, col, reason?: 'wrong' \| 'timeout' }` → clear `openPeek` + 10s header `peekStatusFlash` (SC-BOARD-70 / SC-PRESENCE-36) |
| Server → owner | `allJailWarning` | `{}` |
| Server → clients | `say` | `{ sessionId, presetId, at }` → `sayEvents` (incl. readiness preset from ready) |

```ts
sendMove(pieceId: string, row: number, col: number): boolean {
  if (!this.room || this.phase !== 'playing' || !this.isMyTurn) return false;
  this.room.send('move', { pieceId, row, col });
  return true;
}

sendRescue(pieceId: string): boolean {
  if (!this.room || this.phase !== 'playing' || !this.isMyTurn) return false;
  this.room.send('rescue', { pieceId });
  return true;
}

sendPush(
  pusherPieceId: string,
  targetSessionId: string,
  targetPieceId: string,
  row: number,
  col: number,
): boolean {
  if (!this.room || this.phase !== 'playing' || !this.isMyTurn) return false;
  this.room.send('push', { pusherPieceId, targetSessionId, targetPieceId, row, col });
  return true;
}

sendReturnFromFinish(pieceId: string, row: number, col: number): boolean {
  if (!this.room || this.phase !== 'playing' || !this.isMyTurn) return false;
  this.room.send('returnFromFinish', { pieceId, row, col });
  return true;
}

sendPeek(pieceId: string): boolean {
  if (!this.room || this.phase !== 'playing' || !this.isMyTurn) return false;
  this.room.send('peek', { pieceId });
  return true;
}

sendPeekPlace(payload: { answerCardId: string; slotIndex?: number }): boolean {
  if (!this.room || !this.openPeek || !this.isPeekOwner || !payload) return false;
  // Append: `{ answerCardId }` (no slotIndex). Remove-only: `{ slotIndex, answerCardId: '' }` (mid-overwrite gated).
  if (typeof payload.slotIndex === 'number') {
    if (!Number.isInteger(payload.slotIndex) || payload.slotIndex < 0 || payload.answerCardId) {
      return false;
    }
    this.room.send('peekPlace', { slotIndex: payload.slotIndex, answerCardId: '' });
    return true;
  }
  if (!payload.answerCardId) return false;
  this.room.send('peekPlace', { answerCardId: payload.answerCardId });
  return true;
}

sendPeekSubmit(): boolean {
  if (!this.room || !this.openPeek || !this.isPeekOwner) return false;
  this.room.send('peekSubmit', {});
  return true;
}

sendEndTurn(): boolean {
  if (!this.room || !this.canSendEndTurn) return false;
  this.room.send('endTurn');
  return true;
}

sendReady(): boolean {
  if (!this.room || !this.canSendReady) return false;
  this.room.send('ready');
  return true;
}

sendSay(presetId: SayPresetId): boolean {
  // whitelist hello|luck only (block ready); seated + connected; max 3 live
  this.room.send('say', { presetId });
  return true;
}
```

Do **not** use legacy draughts `{ from, to }`. Pages must not call `room.send` directly. GamePage may start travel animation only when `sendMove` / `sendPush` returns `true`. Peek / rescue / push / return / end-turn / say / ready UI uses store actions only (`work-with-game-board`).

## Loading and errors

| Flag | Where | Use |
|------|-------|-----|
| `auth.loading` | setup store ref | Auth form submit |
| `auth.error` | setup store ref | Login `q-banner` |
| `game.listing` | options store | Lobby subscribe connect window |
| `game.error` | options store | Lobby / game `q-banner` |
| `game.status` | options store | connecting / waiting / playing / finished / idle |

- Prefer `try/catch/finally` so loading flags never stick.
- No global Quasar loading overlay for Colyseus I/O today — keep store/page-local flags.
- Do not add empty `catch` blocks “just in case”; catch when the store or page must show `error` (or swallow known-closed `room.leave`).

## Patterns

### Live lobby subscribe

```ts
async subscribeLobby() {
  await this.unsubscribeLobby();
  this.listing = true;
  this.error = null;
  try {
    const lobby = await client.joinOrCreate(LOBBY_ROOM, {
      filter: { name: TOURIST_ROOM },
    });
    this.lobbyRoom = lobby;
    lobby.onMessage('rooms', (rooms) => { this.rooms = rooms ?? []; });
    lobby.onMessage('+', ([roomId, room]) => { /* upsert into this.rooms */ });
    lobby.onMessage('-', (roomId) => {
      this.rooms = this.rooms.filter((r) => r.roomId !== roomId);
    });
  } catch (e) {
    this.error = e instanceof Error ? e.message : String(e);
    this.rooms = [];
    this.lobbyRoom = null;
  } finally {
    this.listing = false;
  }
}
```

From `LobbyPage`: `onMounted` → `subscribeLobby`; `onUnmounted` → `unsubscribeLobby`. No poll interval.

### Enter room from lobby

```ts
const room = await game.createGame();
// or: await game.joinGame(roomId)
// or: await game.joinGame()  // joinOrCreate
await router.push({ name: 'game', params: { roomId: room.roomId } });
```

Catch at the page only if you need extra UI beyond `game.error`.

### Board + seats on GamePage

```ts
// GamePage: synced grid + pieces + presence + budgets + shared peek + say; remount → rejoinGame(roomId)
// Own turn: select → red targets → game.sendMove(pieceId, row, col); eye → sendPeek / place / submit
// Multi: end-turn affordance on own avatar (aria game.endTurn) → game.sendEndTurn(); leftover ∞ and single-player hide end-turn
// Own online marker: picker → game.sendSay('hello'|'luck'); bubbles from game.sayEvents
await game.leaveGame(); // consented — clears tourist reconnect token
await router.push({ name: 'lobby' });
```

Do not call `room.send` from the page; keep move/peek/end-turn/say protocol lockstep with server.

### Auth form submit

```ts
await auth.login(email, password);
await router.push({ name: 'lobby' });
```

Show `auth.error` in a `q-banner`. Router already blocks until `whenReady()`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `client.getAvailableRooms('tourist')` or LobbyPage HTTP poll | Live LobbyRoom `subscribeLobby`; HTTP only as unused `refreshRooms` fallback |
| `import … from '@colyseus/auth'` in the SPA | Use `client.auth` from `@colyseus/sdk` |
| Calling `client.create` / `room.send` in a page | Add/extend actions on `useGameStore` |
| Second `new Client(...)` | Reuse singleton from `@/boot/colyseus` |
| Treating GamePage layout as authoritative rules | Board geometry is UI only; seating/turn/moves live on the server |
| Inventing client-local seat assignment | Mirror `seats`/`phase`/`maxSeats`/`currentTurnSessionId` from schema only |
| Hardcoding room name in pages | Use `TOURIST_ROOM` / `LOBBY_ROOM` from `stores/game` |
| Leaving `listing` / `loading` true after error | Always `finally` |
| Skipping `whenReady` in router | Await in `authGuard` before silent guest / Login / staff-admin redirects |
| Inventing axios/BFF helpers | Stay on LobbyRoom + room messages (`client.http` only if needed) |
| Calling `room.send(…)` from GamePage | Use `game.sendMove` / `sendRescue` / `sendPush` / `sendReturnFromFinish` / `sendPeek` / `sendPeekPlace` / `sendPeekSubmit` / `sendEndTurn` / `sendSay` only |
| Skipping `lint` / `typecheck` after Colyseus client changes | Run `npm run lint` / `typecheck` from client package root; fix failures |

## Checklist for a new or changed Colyseus call

1. Belongs in `stores/auth` or `stores/game` (not a page).
2. Uses shared `client` from `@/boot/colyseus`.
3. Lobby list: LobbyRoom subscribe; rooms: `create({ mapId, packId, taskSetIds, grilleDensity, catapultDensity })` / `joinById` (no Play shortcut); Game `sendMove` → `move` `{ pieceId, row, col }`; `sendRescue` / `sendPush` / `sendReturnFromFinish`; `sendPeek` / `sendPeekPlace` / `sendPeekSubmit` / `sendEndTurn`; `sendReady` → `ready`; `sendSay` → `say` + `onMessage('say'|'budgets'|'allJailWarning'|'peekClose')`. HTTP only as unused fallback.
4. Room types use `TOURIST_ROOM` / `LOBBY_ROOM`.
5. Loading flag cleared in `finally`; failures set store `error`.
6. State fields / message payloads match `../happy-tourist-server` (lockstep), including `currentTurnSessionId` / `removedTaskKeys` / `holdingGrilleKeys` / `revealingCatapultKeys` / `brokenCatapultKeys` / piece `trapped` / private budgets.
7. Pages only call store actions and bind store state.
8. Run `npm run lint` / `npm run typecheck` from the client package root (and `quasar dev` if needed for smoke); fix failures before claiming done.

## Related context

- Client overview: `AGENTS.md` in this repo (auth, lobby, game, env, deploy).
- Lobby details: `.agents/skills/client/work-with-lobby/SKILL.md`
- Sibling server: `../happy-tourist-server` — `lobby` + `tourist` + `.enableRealtimeListing()`.
