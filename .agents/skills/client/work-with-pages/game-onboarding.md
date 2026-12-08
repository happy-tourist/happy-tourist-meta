# Game onboarding (`game/onboarding`)

Read with [game-page.md](game-page.md) / [SKILL.md](SKILL.md) when changing GamePage
Driver training bundles, `gameOnboarding` progress, `trainingPause`, frozen turn
ring, or catapult training hold. Lobby welcome / Complete / people gate stay in
`work-with-lobby/onboarding.md`. Message contract: `colyseus-client/game-messages.md`.
Store I/O pause: `work-with-stores/game.md`.

Device-local only — **no** HTTP / account sync (same posture as lobby).

## Contract

| Piece | Contract |
|-------|----------|
| Catalog | Ordered bundles: `intro` → `moves` → `task` → `answer` → `correct` → `wrong` → `jail` → `rescue` → `catapult` → `finish` (`GAME_ONBOARDING_BUNDLE_IDS`) |
| Store | `src/stores/gameOnboarding.ts` — `doneBundles`, `isFullyComplete`, session `activeBundleId`; `markBundleDone` / `markAllDone` / `clear` / `setActiveBundleId` / `clearActiveBundleId` / `onTourDestroyed` (**clear only** — mid-dismiss ≠ done); key `ht-game-onboarding` JSON `{ doneBundles }` |
| Steps | `src/lib/gameOnboardingSteps.ts` — `stepsForBundle(id, { maxSeats })`; finish skips standings step when `maxSeats === 1` (SC-GAMEON-11 / D6) |
| Driver scope | `src/lib/activeDriverScope.ts` — set `'game'` before `driver.start('game')`; boot `onDestroyed` routes by scope (design D2). Mid-dismiss / abort: `clearActiveBundleId` **before** destroy so destroy does **not** mark done |
| Boot | `src/boot/driver.ts` — shared RU chrome; `onDestroyed` → `game` → `gameOnboarding.onTourDestroyed`; `lobby` → `lobbyOnboarding.onTourDestroyed` |
| Offer gate | Only while seated tourist + playing (+ product `canOfferGameTraining`); skip done bundles; queue pending while another bundle is active |
| Pause | Bundle / trap open → `game.sendTrainingPause(true)` via Pinia only (SC-GAMEON-15 / D3). End with `false` when no open bundle **and** no catapult hold (or hold ending). Leave / `_leaveTouristRoom` always send `false` while room live (before await). Soft-drop clears local `trainingPauseActive`; reattach with open bundle / hold re-asserts `true`; **idle** remount/reattach → `clearStaleTrainingPauseIfIdle` (F5 must not leave server pause forever). Jail ASAP pause only when no tour already open. Overlay click → Далее; X/Esc → abort cleanup |
| Frozen ring | While paused, park shows `turnUntil=0` — keep outer ring from captured remaining / budget (`frozenTurnRingSeconds`; SC-GAMEON-03) |
| Catapult hold | Own land on unfinished `catapult` bundle → static intact overlay + pin **before** fling/fade; queue `catapult` bundle; release into normal queue after Готово / abort (D5 / SC-BOARD-100 / SC-GAMEON-10). Jail: pause ASAP even if another bundle showing |
| Anchors | Page `data-test-id` hosts (`game-onboarding-*`) + remounting `v-driver-step` hosts (`driveSegmentKey`); do not put steps on unstable transient nodes alone. Moves legal step: overlay `.legal-moves-onboarding-highlight` = Chebyshev ±1 around selected tourist (**not** whole `.tourist-board`). Correct emptyCell: `game-onboarding-correct-empty-cell` = last own peek land (emptied task under scoring tourist — **not** first `own-cell`). Correct knowledge: board TL `.knowledge-onboarding-highlight`. Wrong cell: `game-onboarding-wrong-cell` = last peek land. Finish return: keep `.return-affordance` during `finish` tour even if `canReturn` is false |
| i18n | Bodies under `game.onboarding.*` (verbatim canon); chrome reuses `lobby.onboarding.next`/`prev`/`done` |
| Lobby coupling | Already know / Complete → `lobbyOnboarding.markCompleted` **and** `gameOnboarding.markAllDone`; Repeat → both `reset`/`clear`; people multi create/join blocked while `!gameOnboarding.isFullyComplete` — see lobby topic |
| Match end | Own `finishPlace` 0→1 → abort open game tour + `markAllDone` (remaining unshown bundles count as done; people gate lifts) |

## Do / Don't

| Do | Don't |
|----|--------|
| Persist only device `{ doneBundles }`; mark done only on Готово / `markBundleDone` / lobby Complete|Already know | Treat mid-dismiss / leave Game as bundle done; HTTP sync; pinia-plugin-persistedstate |
| `sendTrainingPause` only via `stores/game`; clear pause on leave/detach while socket live | `room.send('trainingPause')` from GamePage; leave room paused after hang `unsubscribeLobby` |
| Hold catapult presentation until training Готово/abort; freeze ring while paused | Start fling during hold; hide turn ring because schema `turnUntil` is 0 |
| Dual-scope boot via `activeDriverScope`; clear scope on abort/destroy | Assume boot `onDestroyed` is lobby-only; leave stale `'game'` scope |

## Vitest

- Store: `src/stores/__tests__/gameOnboarding.test.ts` — empty / `markBundleDone` ≠ full / `markAllDone` / `clear` / `onTourDestroyed` clears active only (SC-GAMEON-01).
- Pause: `src/stores/__tests__/game.trainingPause.test.ts` — `sendTrainingPause` + leave / `_leaveTouristRoom` clear (SC-GAMEON-15).
- Steps: `src/lib/__tests__/gameOnboardingSteps.test.ts` — catalog targets + solo finish without standings.
- GamePage: `src/pages/__tests__/GameOnboarding.test.ts` — mock `useDriver`; assert `start('game')` / pause sends / frozen ring / catapult hold (do **not** drive real Driver.js).
- Lobby gates: `LobbyOnboarding.test.ts` SC-ONBOARD-22…25; `LobbyCreateWire.test.ts` SC-LOBBY-60…63.
- Harness: `client-work-with-test` topics `stores.md` + `plugins.md` (clear `ht-game-onboarding` with lobby key).

## Related

- GamePage chrome: [game-page.md](game-page.md)
- Lobby overlay + people gate: `work-with-lobby/onboarding.md`
- Board catapult presentation: `work-with-game-board`
- Messages / store pause: `colyseus-client/game-messages.md`, `work-with-stores/game.md`
