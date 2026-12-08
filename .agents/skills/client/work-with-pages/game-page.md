# Game page (`GamePage.vue`)

Read with the [core pages skill](SKILL.md) for the `game` route. Board/presence/move
chrome: `work-with-game-board` (+ `peek.md` / `focus.md` / `knowledge.md`). CSS:
`work-with-styles/board.md`. Store I/O: `work-with-stores/game.md`. Leave/status:
[shell.md](shell.md) in App.

## Composition

- Board in scroll region (`tileSkinCssVars()` on `.tourist-board`); stable `boardPieces`
  (seat→pieceId; finished only while travel clip or catapult-owned — SC-FINISH-36/37/38) +
  presentation travel clip (`lib/travelClip` finish|return; hold→travel→fade, return omits fade);
  holes for `removedTaskKeys` (still landable);
  grille overlays (`GRILLE_ANIM_MS = 1000`; defer drops while catapult queue busy);
  catapult sequential overlays (`CATAPULT_ANIM_MS = 1500`, broken 450+450+300,
  drop-shadow SC-BOARD-58).
- Rescue/return above sprite then +20px down; **no** peek-open / push affordances.
- Top presence row; sticky bottom `.game-hud` when seated (strip row / HUD ≤~420 → 2×2).
- Presence clock: say **12** / focus **3** (end-turn retired — SC-PRESENCE-53/55) +
  60s turn ring when `turnUntil` armed; **public delivered** + lightbulb on **every**
  occupied avatar (own HUD + opponents/spectators); bot `isBot` → muted «AI» caption
  (`game.presenceAi` — SC-PRESENCE-60); yellow carried **board TL** (all clients) +
  **own strip TR** (+ lightbulb); red TR `remainingTurns` above grille
  (`work-with-game-board/knowledge.md`).
- App header centered **status+list** (`game-status-group`): Material `list`
  immediately right of match status when `maxSeats ≥ 2` **and** phase is
  `playing` (hide solo / waiting / countdown; not among theme/leave —
  SC-PRESENCE-75); shared `GameKnowledgeStandingsTable` also in multi knowledge
  modal (provisional/final i18n «очков знаний» — D5/D6 / SC-FINISH-42).
- Open-on-land shared Q&A modal (place/submit only — `peek.md`); Notify peek toasts;
  finish\|cut knowledge modal on `finishPlace` 0→1 by `knowledgeOutcome` (+ standings
  when multi; «очков знаний» SC-FINISH-42; **no** numeric `finishPlace` presence
  badges / leftover timer / all-jail teleport modals).
- Mount: `preloadGameImages()` parallel with `ensureTouristRoom` (SC-BOARD-96;
  errors swallowed; brand/lobby/pack-bg out of scope).
- Sync via `useGameStore()`; `rejoinGame(roomId)` on mount / soft-fail.
- **No** page-local leave/status/roomId — App brand-logo + `header-game-leave` +
  status+list (incl. 10s peek outcome flash — SC-PRESENCE-36; toast from store Notify).
- **Game training** (device `gameOnboarding` + Driver scope `game`): bundle queue,
  `sendTrainingPause`, frozen turn ring, catapult hold — [game-onboarding.md](game-onboarding.md).

## Domain notes

| Surface | Notes |
|---------|--------|
| Route | `/game/:roomId` → `GamePage`; `meta.requiresAuth`; `roomId` reconnect only — not chrome |
| Store actions | `rejoinGame` / `sendMove` / `sendRescue` / `sendReturnFromFinish` / `sendPeekPlace` / `sendPeekSubmit` / `sendSay` / `sendTrainingPause` (`sendPush`/`sendEndTurn`/`sendPeek` retired) |
| Room | name `tourist`; mirror seats/pieces/`knowledge`/`deliveredKnowledge`/`deliveredAt`/`remainingTurns`/`isBot` / `turnUntil` / traps; private `knowledge` = `outcome` ± write-through (schema authoritative for scores); `allJailWarning` inert; local `trainingPauseActive` (not schema) |
| Economy | One board action per turn; free rescue; fixed exclusive traps **15%/20%**; multi 60s `turnUntil` (≥2 eligible); leftover/single-player no deadline; local board-action spent clears on turn leave **or** same-seat `turnUntil` re-arm (D11 / SC-MOVE-128; keep spent for same deadline — SC-MOVE-110) |
| Onboarding | Device bundles + Driver hosts — [game-onboarding.md](game-onboarding.md) |
