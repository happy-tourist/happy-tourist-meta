# Game store (`stores/game.ts`)

Read with the [core stores skill](SKILL.md). Board UI: `work-with-game-board`; lobby subscribe: `work-with-lobby`; reconnect: `work-with-rooms`. Messages: `colyseus-client/game-messages.md`.

## Ownership

`game` owns lobby listing + tourist room lifecycle, reconnect token, and mirrored
state: seats (pieces by **pieceId**, incl. public `knowledge` / `trapped` /
`remainingTurns`; seat `deliveredKnowledge` / `deliveredAt`) / `phase` /
`maxSeats` / `grid` / `touristsPerPlayer` / `packTitle` / `flippedCells` /
`answerCards` / peek session (`openPeek.placements` dense + `poolOrder` ← `peekPoolOrder`) / turn / `removedTaskKeys` / grilles/catapults;
own HUD mirrors `knowledgeDelivered` / `knowledgePieces` (from schema; optional
private write-through) / `knowledgeOutcome` / `knowledgeSynced`; getter
`knowledgeStandings` (D2); `allJailWarning` inert; `peekStatusFlash` + Notify from
room `peekClose` (`correct` + `reason?: 'wrong'|'timeout'` → flash + toast);
`createGame({ mapId, packId, taskSetIds, maxSeats, opponentMode })`
(`OpponentMode = 'people'|'ai'`; always send; no client coerce at maxSeats=1;
no density keys); mirror seat `isBot` for presence «AI» caption;
`sendMove` / `sendRescue` / `sendReturnFromFinish` / `sendPeekPlace` /
`sendPeekSubmit` / `sendReady` / `sendSay` / `sendTrainingPause(active)`
(`trainingPause` `{ active }` — local `trainingPauseActive` mirror; not schema).
`sendPush` / `sendEndTurn` / `sendPeek` retired (no-op / always false).
Leave / `_leaveTouristRoom` always send `trainingPause` false while the room
handle exists (before any await / detach). Soft-drop `_resetRoomState` clears
the local flag; GamePage re-asserts pause after reattach if a bundle is open.

Consumers: `LobbyPage`, `GamePage`, `App.vue` leave (+ standings header). Selection / hints /
board-busy / say picker / modals stay page-local on `GamePage`.

Room constants: `TOURIST_ROOM = 'tourist'`, `LOBBY_ROOM = 'lobby'`.

## Options store pattern (knowledge economy)

```ts
export const useGameStore = defineStore('game', {
  state: () => ({
    rooms: [],
    lobbyRoom: null,
    lobbyWanted: false,
    room: null,
    roomId: null,
    sessionId: null,
    phase: 'waiting',
    maxSeats: 2,
    countdownRemaining: 0,
    started: false, // legacy mirror of phase === 'playing'
    currentTurnSessionId: '',
    turnUntil: 0, // 60s multi when ≥2 eligible; 0 leftover/single-player
    turnBudgetSeconds: 0,
    seats: [], // pieces include knowledge + remainingTurns; seats include delivered*
    removedTaskKeys: [],
    knowledgeDelivered: 0, // own HUD — from schema Seat.deliveredKnowledge
    knowledgePieces: {}, // own strip — from schema Piece.knowledge
    knowledgeOutcome: null, // 'finish' | 'cut' from private knowledge
    knowledgeSynced: false,
    openPeek: null,
    peekStatusFlash: null,
    status: 'idle',
    error: null,
    listing: false,
  }),
  getters: {
    isInRoom: (state) => Boolean(state.room),
    mySeat: (state) =>
      state.seats.find((s) => s.sessionId === state.sessionId) ?? null,
    isSeated: (state) =>
      Boolean(state.sessionId && state.seats.some((s) => s.sessionId === state.sessionId)),
    isMyTurn: (state) =>
      Boolean(
        state.sessionId &&
        state.currentTurnSessionId &&
        state.sessionId === state.currentTurnSessionId &&
        state.seats.some((s) => s.sessionId === state.sessionId),
      ),
    isPlaying: (state) => state.phase === 'playing',
    knowledgeStandings: (state) =>
      orderKnowledgeStandings(/* delivered desc → deliveredAt asc → join order */),
    canSendReady: (state) => { /* waiting + ≥2 + under maxSeats + own !ready */ },
    canSendEndTurn: () => false, // retired SC-PRESENCE-55
  },
  actions: {
    async subscribeLobby() { /* lobbyWanted + joinOrCreate lobby + quiet resubscribe */ },
    async unsubscribeLobby() {
      /* sync: lobbyWanted=false, rooms=[], lobbyRoom=null;
         then Promise.race(leave.catch(…), LOBBY_LEAVE_TIMEOUT_MS=1500) — SC-LOBBY-37 */
    },
    async createGame(options: {
      mapId: string;
      packId: string;
      taskSetIds: string[];
      maxSeats: number;
      opponentMode: 'people' | 'ai';
    }) {
      return this._enterRoom(() => client.create(TOURIST_ROOM, options));
    },
    sendMove(pieceId, row, col) { /* one board action; no steps budget */ },
    sendRescue(pieceId) { /* free before board action */ },
    sendPush() { return false; },
    sendReturnFromFinish(pieceId, row, col) { /* board action */ },
    sendPeek() { return false; },
    sendPeekPlace({ answerCardId, slotIndex? }) { /* append omit index; remove + empty id */ },
    sendPeekSubmit() { /* … */ },
    sendEndTurn() { return false; },
    sendReady() { /* … */ },
    sendSay(presetId) { /* … */ },
    sendTrainingPause(active) { /* trainingPause { active }; mirror trainingPauseActive */ },
  },
});
```

## Attach notes

- Mirror public `Piece.knowledge`, `Seat.deliveredKnowledge`, `Seat.deliveredAt` on every `onStateChange` (D1/D7 / SC-MOVE-130). Refresh own `knowledgeDelivered` / `knowledgePieces` from own seat; set `knowledgeSynced=true` once own seat is mirrored.
- Pure helper: `src/lib/knowledgeStandings.ts` (`orderKnowledgeStandings`) — same order as server (D2 / SC-MOVE-132…134).
- `onMessage('knowledge', …)` → primarily `outcome?`; optional score write-through; schema overwrite wins on next sync.
- Do **not** listen for `budgets`. `allJailWarning` listener stays inert (`= false`).
- `onMessage('allJailSkip', …)` → Notify top-center `game.allJailSkipToast` (SC-PRESENCE-57); never open start-reset modal.
- Piece mirror: map `remainingTurns` + `knowledge` from schema; mirror `turnUntil` / `turnBudgetSeconds` for presence ring.
- Seat mirror: `isBot: Boolean(seat.isBot)` on `GameSeat` (SC-PRESENCE-60) — presence caption only; humans stay `false`.
- `finishPlace` 0→1 is a boolean-ish finished/cut **gate** — GamePage opens knowledge modal by `knowledgeOutcome`, not place UX; **never** render numeric `finishPlace` badges on presence (standings place comes from `knowledgeStandings`).
- `peekClose` → header flash + Quasar Notify top-center (SC-PRESENCE-36 / SC-BOARD-88).
- Peek mirror: dense filled `placements` only; mirror `peekPoolOrder` → `openPeek.poolOrder`; if `peekOpen` omits order, keep same-session schema order (no pack-order fallback). `sendPeekPlace` append omits `slotIndex`; remove is `{ slotIndex, answerCardId: '' }` only (mid-overwrite gated).
