# Game / App placement (board + standings)

Read this when placing GamePage chrome, App header Game controls, or shared
knowledge standings UI. Board UX details: `work-with-game-board` (+ `knowledge.md`).
Store I/O: `work-with-stores/game.md`.

## Components / lib

| Piece | Path | Role |
|-------|------|------|
| Shared standings table | `src/components/GameKnowledgeStandingsTable.vue` | Place / avatar(+AI) / delivered+lightbulb; used by App header status+list modal **and** multi knowledge modal (D5 / SC-PRESENCE-72…75) |
| Standings order | `src/lib/knowledgeStandings.ts` | Pure delivered desc → `deliveredAt` asc → join order (D2); store getter only — no Colyseus I/O |
| Static Game image preload | `src/lib/preloadGameImages.ts` | `STATIC_GAME_IMAGE_URLS` + `preloadGameImages()` on Game mount (SC-BOARD-96 / D9) |
| Travel clip helpers | `src/lib/travelClip.ts` | Finish/return presentation paint for GamePage |

## Lobby create options

`createGame({ mapId, packId, taskSetIds, maxSeats, opponentMode })` — **no**
`grilleDensity` / `catapultDensity` (server fixed 15%/20%).

## GamePage owns

- Tourist board scroll region + stable `boardPieces` + grille/catapult overlays
  (`GRILLE_ANIM_MS=1000`, `CATAPULT_ANIM_MS=1500`).
- Top presence + sticky seated `.game-hud` (strip row / HUD ≤~420 → 2×2; **no** chip/`q-menu`).
- Public delivered on **every** occupied avatar + board TL / own strip TR carried +
  Material `lightbulb`; free rescue/return (**no** push / peek-open / end-turn).
- On `isMyTurn`: local select/hints + `sendMove` / `sendRescue` / `sendReturnFromFinish`.
- Finish\|cut knowledge modal; embed `GameKnowledgeStandingsTable` when `maxSeats ≥ 2`.
- `rejoinGame(roomId)` on mount / soft-fail gated by `consentedLeaving`.

## App.vue owns (Game route)

- Centered **status+list** group (`game-status-group`: match status + Material `list`
  immediately to its right — SC-PRESENCE-75; peek flash on status).
- Icon-only Material `list` standings (`header-standings`) when `maxSeats ≥ 2` ∧
  phase `playing` → dialog with `GameKnowledgeStandingsTable` (not among trailing
  theme/leave).
- Icon-only leave (`header-game-leave`) + brand-logo leave confirm.
- **Not** page-local leave/status/standings/roomId chrome on `GamePage`.

## GamePage mount

- Fire `preloadGameImages()` early on mount (parallel with `ensureTouristRoom`);
  decode errors are swallowed (SC-BOARD-96).

## Domain anchors (short)

| Domain | Page / shell | Store / helpers |
|--------|--------------|-----------------|
| Lobby / rooms | `LobbyPage` | `subscribeLobby` / create `{ mapId, packId, taskSetIds, maxSeats, opponentMode }` / join |
| Game session | `GamePage` | seats public `knowledge`/`deliveredKnowledge`/`deliveredAt`; rescue/return; `knowledgeStandings` |
| Leave + status + standings | `App.vue` header | `leaveGame` + phase / `knowledgeStandings` |
