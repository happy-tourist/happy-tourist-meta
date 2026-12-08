# Work With Stores Tests

Use with the [core test skill](SKILL.md) when the unit under test depends on a
Pinia store, or when the store itself is the SUT.

Product store conventions: meta skill `work-with-stores`. Domains: `auth`,
`theme`, `game`, `support` (`change_pack`+`packId`; pages
`SupportChangePack.test.ts`, store `support.changePack.test.ts`), `content`
(HTTP packs via `client.http`; working copy / `submitPack` / add-task-set /
staff lock+save / soft-unpublish pack+set/`inCatalog` / needs_revision; cascadeGap* / hasLive confirm; simplify ACL
SC-PACK-100…136 — pages `Content*Acl.test.ts` incl. `ContentCatalogAcl` /
`ContentCollectionAcl` / `ContentPackAcl`, `ContentSoftUnpublish.test.ts`
(SC-PACK-120…125 staff unpublish/republish + staff-muted soft-unpub chrome;
catalog card actions assert short `taskSetCardUnpublish`/`taskSetCardRepublish`
SC-PACK-250 — confirm dialog keeps long `unpublish`/`republish`),
`ContentFollowUp4.test.ts` (SC-PACK-129…133 + SC-PACK-139 unpublishConfirm warns open requests / SC-PACK-132/292 soft-unpub task sets **staff-only omit** for non-staff /
live summary+drill-in / SC-PACK-261 AddTaskSet no top live grid + dialog mini-card pool), `ContentFollowUp5.test.ts`
(SC-PACK-134…136 slot card text / ordinal `taskSetLabel` no author / Tasks
`content.back`),
`ContentPackTasksHints.test.ts` (SC-PACK-115/119 staff session + stable hints),
`ContentPackAnswerCompose.test.ts` / `ContentPackTaskCompose.test.ts`
(SC-PACK-256…263/276/277 answer/task compose dialogs + peek mini-card pool + reusable pool cards + CSV outside dialog; left-edge dots + centered word badge SC-PACK-276; GameBoardWire peek SC-BOARD-45/49/50…54 — peeks=0 finite hides peek affordance on flipped; illustrated `assets/board` / `.board-action-icon`; left-edge dots + centered badge via `.peek-diff-header`),
`ContentPackAddTaskSetDraft.test.ts` (SC-PACK-264…268/271…275 quiet autosave
incomplete draft + leave flush + top delete/`discardAddTaskSetDraft` by
`canHardDelete` + catalog draft mark + persisted dirty / pending→draft /
dirty needs_revision),
`ContentPackDraftLifecycle.test.ts` (SC-PACK-269/270/272/274/275 hidden shell
+ activate draft + pending withdraw + never-published delete),
`src/stores/__tests__/content.draftLifecycle.test.ts` (store sync of
`hasUnsubmittedChanges` / `canHardDelete`),
`ContentModerationUx.test.ts` (SC-PACK-126 editor cascade CSS; SC-PACK-127 slot
chips on staff hub; SC-PACK-128 add-task-set thread/status/reply;
SC-PACK-194/195 no `content.catalogNav` on pack/staff/my-moderation pages),
pack CSV SC-PACK-210…229/239…248: `src/lib/__tests__/packContentCsv.test.ts`,
`src/components/__tests__/PackTasksCsvControls.test.ts`,
`src/pages/__tests__/ContentPackEditorCsv.test.ts` (framed CSV panel +
in-frame errors — not `content.error`; no `PackCsvImportDialog`), tile smoke
portrait `PackAnswerCardTile` SC-PACK-222/225/282/283 / portrait `PackTaskTile`
SC-PACK-278/283 + `src/lib/__tests__/taskFilledSlots.test.ts` +
`ContentPackPlayingCards` (answer pack-card chrome) + sizes/contrast
SC-PACK-225…227/282/283 + catalog `PackListCardTile` /
`ContentPackListCards` SC-PACK-228/249…255 (~180×260 + published-only set preview +
overflow sibling of `.pack-list-tile__sets-list` + CSS-px title/desc/badge +
outline actions + revise badge / SC-PACK-254 title.fg; soft-unpub pack
`pack-list-tile--muted` via `:muted` — no `set-row--muted`; SC-PACK-255 shared
`--pack-card-*` on `.pack-card-grid` + short catalog Снять/Вернуть) + task-set `PackTaskSetCardTile` /
`src/components/__tests__/PackTaskSetCardTile.test.ts` +
`ContentPackListCards` SC-PACK-229/239…248 (summary chrome / `#{n}` / colored outline
dots / pale dividers between every stats row + above actions / SC-PACK-244
lead/label/count grid + reserved top without badge / slim `dense` ~28–32px
actions / empty `#actions` omitted for viewers; soft muted `--pending`/`--muted`
pills + pale action outline (not Quasar solid fills); SC-PACK-245→247 spacing
retune (`--pack-ts-title-gap: 7px`, `--pack-ts-divider-air: 2–3px`); SC-PACK-246
themed hover no-scale; SC-PACK-248 SVG total+badge CSS masks from
`src/assets/content/task-set-*.svg` + `data-icon` / `pack-task-set-status-icon--*`;
muted soft-unpublish `opacity: 0.72` + `border-style: dashed`; short badges /
outline+icon; card «Снять»/«Вернуть»; no author on `taskSetLabel`; tile file
`PackTaskSetCardTile.test.ts`) + maps list `MapListCardTile` /
`ContentMaps` SC-MAP-55/66/67/68,
staff-edit-draft-submit SC-PACK-231…238 / 234/271…273 / SC-MAP-62…65:
`src/lib/__tests__/editorDirty.test.ts` (autosave dedupe; pack Submit = server
dirty),
`src/pages/__tests__/ContentPackStaffBoot.test.ts`,
`ContentPackDirtySubmit.test.ts` (persisted dirty survives reload; dirty
needs_revision), `ContentPackTasksCsvHide.test.ts`
(+ `ContentMaps` staff boot / dirty Submit; `PackTaskComposeDialog` width/dots/Save
SC-PACK-279…281 + portrait `PackTaskTile` outline+icon / 24px Q / raised slots
SC-PACK-223/224/278 + peek-slot chrome SC-PACK-237/260),
store `content.simplifyAcl.test.ts`; spy `client.http`, do not hit live server;
cascade helpers + `isStaffEditSessionNavigation`: meta `work-with-stores/content.md`;
unify follow-ups: `ContentUnifiedList.test.ts` (`openRequestType` pack→Edit /
task_set→live SC-PACK-191/192; cancel→draft; no published badge),
`ContentAuthorEditTake.test.ts` (author Edit/take + set marks + `neverLive`
ghost `pack-task-set-ghost-*` → add-task-set Edit SC-PACK-188…190),
`maps` (HTTP maps via `client.http`; paint helpers; pages
`ContentMaps.test.ts` SC-MAP-06…08 / 14 / 17 / 21 / 24–25 / 29–30 / 41…56 /
  62…65 / 71/72
  (cancel→draft, view meta, title-row Edit SC-MAP-51, author pending→Edit
  SC-MAP-50, paint race SC-MAP-53, palette under + shared `tileSkinCssVars` SC-MAP-54/71/72,
  `MapListCardTile` SC-MAP-55/66/67/68 (quoted mask `url("`…), centered seats SC-MAP-56,
  staff published boot SC-MAP-62, never-published Submit SC-MAP-63, dirty gate SC-MAP-65,
  no published badge); store
`maps.paint.test.ts` SC-MAP-04; errors via `mapsErrorI18nKey` → `maps.errors.*`;
meta `work-with-stores/maps.md` — shared staff queue still mocked via `content`
when testing type-badge / my-moderation map rows).
Game board geometry/skins: `src/lib/__tests__/boardGeometry.test.ts` (one center
tile per finish cell SC-BOARD-55) + `GameBoardWire.test.ts` (skin CSS vars /
radius 0 / dark flip digit SC-BOARD-56/57 + per-cell finish click SC-MOVE-65 +
board-action spent SC-MOVE-110 + same-seat `turnUntil` re-arm SC-MOVE-128 +
catapult timings 1500/450/300 + overlay `drop-shadow` SC-BOARD-23/24/58 +
`FINISH_TRAVEL_MS=550` / `FINISH_FADE_MS=300` + presentation travel clip source
asserts (`@/lib/travelClip` / `startTravelClip`; **no** `finishAnimFrom` /
`disappearingKeys` / `catapultDeferFinishKeys` / `finishTravelFrom`) + clearance
`translate(-50%,-100%)` ~8px above sprites SC-FINISH-01/17/19/20 / SC-BOARD-71) +
`src/lib/__tests__/travelClip.test.ts` (paint `from`/`to` by phase; return no
finish-fade SC-FINISH-15/35) + `GameFinishTravelClip.test.ts` (behavioral click→
center keeps `from`; early sync finished mid-clip / mid-catapult overlay does not
drop — SC-FINISH-35/36/37; **own-path** sync mid-travel keeps stable `.piece`
sibling index through hold→travel — SC-FINISH-38 / D6; return from nearest
center SC-FINISH-15) +
`GamePresenceFocus.test.ts` (say **12** / focus **3** on marker circumference
`translate(-50%,-50%)`; public delivered on all avatars + board TL/strip TR carried +
Material `lightbulb`; say-picker
`transform: none` / left edge visible SC-SAY-15; glyph ~36 / hit ~60;
illustrated `img.board-action-icon` — not Material `q-icon`; CSS + hit boxes —
SC-PRESENCE-14/30/33/37 / SC-SAY-07; not DOM-order alone) + `GameBoardWire` board-action
asset imports under `src/assets/board/` + transparent affordance chrome + ×2 glyph/hit
(~36 / ~52 board+return; flag ~18 unchanged) +
`src/lib/__tests__/knowledgeStandings.test.ts` +
`src/stores/__tests__/game.knowledgeStandings.test.ts` (D2 order + schema mirror /
standings getter — SC-MOVE-130…134) +
`src/lib/__tests__/preloadGameImages.test.ts` +
`src/pages/__tests__/GamePreloadImages.test.ts` (STATIC_GAME_IMAGE_URLS +
`preloadGameImages` on Game mount; decode failures swallowed — SC-BOARD-96) +
`src/stores/__tests__/game.peekStatusFlash.test.ts` (`peekClose` → `peekStatusFlash`
10s; legacy `correct:false` without `reason` skips — SC-PRESENCE-36 / SC-BOARD-70) +
`game.soloPresence` / leftover ∞ / end-turn gates **retired** with knowledge economy — prefer GamePresenceFocus public knowledge/focus@3 + board TL/strip TR badges + turn ring + «очков знаний» SC-FINISH-42; leftover fixtures should not assert ∞ budgets;
**no** `isSoloBudgetSeconds(300)`).
App shell crumbs + page bg: `src/__tests__/AppHeaderChrome.test.ts` — breadcrumbs **inside**
`q-page-container` (not elevated `q-header`; SC-BRAND-17…20 / SC-PACK-193 / SC-MAP-52);
**SC-PRESENCE-72…75** Game header `game-status-group` with `header-standings`
immediately right of `game-status` (not among theme/leave) + `standings-modal` /
`GameKnowledgeStandingsTable` when `maxSeats ≥ 2` ∧ `playing` (hidden solo/waiting);
**SC-PRESENCE-36** `game-status` flash copy + Quasar positive/negative/warning while
`peekStatusFlash` active;
narrow burger fold Acc/Theme/Logout **or** guest Theme-only (no login) (SC-BRAND-19/22/24); **SC-BRAND-23**
`q-page-container--with-crumbs` flex + `app.scss` min-height override (no body
`overflow:hidden`); **SC-BRAND-21** `q-layout` class `app-page-bg` + `app.scss`
source-match (fixed cover, four `pack-bg-*.jpg` urls, `@media` 599px /
`body.body--dark`, transparent canvas) + assets exist under `src/assets/packs/`;
**SC-BRAND-25/29/30** brand logo is theme wordmark PNG only (no separate
DOM «СЧАСТЛИВЫЙ ТУРИСТ» text); `logo-light`/`logo-dark` via `$q.dark.isActive`;
height **28px** + toolbar min-height **40** in `App.vue`;
**SC-BRAND-31 / SC-LEAVE-13** toolbar `header-logout` /
`header-game-leave` icon-only + aria (`auth.logout` /
`game.leave`) — no visible `:label`; guest has **no** `header-login` / `header-burger-login`;
**SC-BRAND-32** Account `[data-test-id="account-logout"]` icon-only + aria
`auth.logout` — `src/pages/__tests__/AccountLogout.test.ts`;
**SC-PACK-285** underlay rgba/pad/radius only on `.pack-card-grid` (not
`.peek-chrome`; catalog lists keep the same translucent underlay — **no** solid
cream/navy `.catalog-list-page .pack-card-grid` override — SC-BRAND-28 / D10);
**SC-BRAND-27** catalog create = Lobby Quasar `color="primary" icon="add"` (no
`unelevated` / `.catalog-list-create` sizing); **SC-PRESENCE-34** sticky
`.game-hud` translucent rgba α 0.78 (same as underlay; not opaque `#fff` /
`#121212`).
Auth guard: `src/router/__tests__/authGuard.test.ts` (silent
guest stay / fail→Lobby once or stay on Lobby / staff·admin→Lobby no anonymous /
Login upgrade); OAuth readable errors: `src/lib/__tests__/formatAuthError.test.ts` +
`src/stores/__tests__/auth.loginWithGoogle.test.ts` (SC-AUTH-05/16); Login hide guest CTA when
already anonymous: `src/pages/__tests__/LoginPageSilentGuest.test.ts`. Catalog /
maps guest chrome: `ContentUnifiedList` SC-PACK-153/286/289 + `ContentMaps`
SC-MAP-69/70 (**entire** filter row hidden for anonymous — not «Все» alone;
client omit soft-unpub `hasLive && inCatalog === false` for `!isStaff` / D2;
SC-BRAND-27/28 create=lobby + translucent underlay).
Pack detail add-task-set CTA+gate + live view-only: `ContentPackAcl` /
related SC-PACK-165/287/288/290/291 (anonymous+unverified see CTA →
login/verify gate / D3; `view=live` skips boot `checkGate` / D8); soft-unpub
task sets staff-only omit SC-PACK-132/292 / D6. Moderation
pages omit `content.catalogNav`: `ContentModerationUx` SC-PACK-194/195.
Lobby create/list ordinals (no set author): `LobbyCreateWire` SC-LOBBY-24/26
(`taskSetOption` / `taskSetLabel` «Набор заданий #{n}» / pack-index ordinals when soft sets hide ahead).
Lobby room **card listing**: `LobbyRoomCardTile` + `LobbyCreateWire` SC-LOBBY-25/26/33/34/35/36
(preview, seats/tourists metric rows = set-row rhythm with `…-label`/`…-count`
testids + plural by maxSeats / touristsPerPlayer, pack + `taskCount` rows,
~180/`--pack-card-*`/outline join, status overlay ОЖИДАНИЕ/ИГРА, set overflow ≤4).
Lobby enter hang leave (SC-LOBBY-05/37): store
`src/stores/__tests__/game.lobbyEnter.test.ts` — hang `lobby.leave` + fake
timers; `createGame`/`joinGame` resolve without awaiting leave → topic
[colyseus.md](colyseus.md).
Lobby **onboarding** (`lobby/onboarding`): store
`src/stores/__tests__/lobbyOnboarding*.test.ts` — empty `doneHints` default;
`markHintDone` / migrate legacy `{completed:true}`/`'1'` → all catalog ids;
`markCompleted` = all done; `onTourDestroyed` marks only `activeHintId` when
set (dismiss ≠ full complete; abort clears active first); `reset` clears;
revisit keeps per-hint progress (SC-ONBOARD-09); LobbyPage UI mock `useDriver`
(global setup — [plugins.md](plugins.md); do **not** drive real Driver.js) —
welcome only when empty / partial resume / explain→`start('lobby')` /
already-know marks **lobby + game** catalogs (SC-ONBOARD-22) / Complete finishes
both + replaces Repeat while game incomplete (SC-ONBOARD-23/24) / Repeat clears
both (SC-ONBOARD-25) / create chain map→pack→seats|taskSets /
Готово only on last remaining / `lobby-available-games` host when empty /
guest=registered gate (SC-ONBOARD-01…08/13…21); welcome journey body / RU
chrome / dark popover CSS contract (SC-ONBOARD-10/11/12); people gate
`LobbyCreateWire` SC-LOBBY-60…63 (seed incomplete `ht-game-onboarding`). Product:
`work-with-lobby/onboarding.md`.
Game **onboarding** (`game/onboarding`): store
`src/stores/__tests__/gameOnboarding.test.ts` — empty `doneBundles` /
`markBundleDone` ≠ full / `markAllDone` / `clear` / `onTourDestroyed` clears
active only (SC-GAMEON-01); `src/stores/__tests__/game.trainingPause.test.ts` —
`sendTrainingPause` + leave/detach clear (SC-GAMEON-15); steps
`src/lib/__tests__/gameOnboardingSteps.test.ts`; GamePage
`src/pages/__tests__/GameOnboarding.test.ts` (mock `useDriver`; pause / frozen
ring / catapult hold). Product: `work-with-pages/game-onboarding.md`.

## Testing a page / component that uses a store

- Declare store method mocks as separate variables outside `vi.mock`.
- Prefer plain state values on a mutable `mockState` object; assign before
  mount.
- Use real Vue `ref(...)` only when the test needs reactive updates after mount.
- Never pass ref-like `{ value: … }` into a mocked store that the page reads as
  plain state — match how the page consumes the store (setup stores expose
  refs that unwrap in templates; prefer returning plain fields from the mock
  unless the SUT reads `.value` in script).

```typescript
const mockLogin = vi.fn();
const mockState = {
  error: null as string | null,
  loading: false,
};

vi.mock('@/stores/auth', () => ({
  useAuthStore: vi.fn(() => ({
    error: mockState.error,
    loading: mockState.loading,
    login: mockLogin,
  })),
}));
```

If `vi.mock` needs a variable before initialization, use `vi.hoisted()` (see
[SKILL.md](SKILL.md) → Hoisted Mocks).

Do **not** mock `pinia` / `storeToRefs` locally unless the global setup already
documents a different pattern — prefer module mock of `use*Store`.

## Testing the store itself

- Use a real Pinia instance: `createPinia()` + `setActivePinia(createPinia())`
  in `beforeEach`.
- Spy on Colyseus I/O (`client.auth`, `client.http`, room helpers) — do not
  hit a live server → [colyseus.md](colyseus.md).
- Assert public actions / returned state / `error` / loading flags →
  [errors.md](errors.md).
- Do not assert private `_` helpers of the options `game` store unless they are
  the only way to observe a contract (prefer public actions).

```typescript
import { createPinia, setActivePinia } from 'pinia';
import { useAuthStore } from '@/stores/auth';
import { client } from '@/boot/colyseus';

beforeEach(() => {
  setActivePinia(createPinia());
});

it('sets error when login fails', async () => {
  vi.spyOn(client.auth, 'signInWithEmailAndPassword').mockRejectedValueOnce(
    new Error('bad credentials'),
  );

  const auth = useAuthStore();
  await expect(auth.login('a@b.c', 'secret')).rejects.toThrow();
  expect(auth.error).toBeTruthy();
  expect(auth.loading).toBe(false);
});
```

(Adapt spy method names to the real `client.auth` / store implementation.)

## Checklist

- Page tests: store method mocks are separate variables outside `vi.mock`.
- Store tests: real Pinia + Colyseus spies; no live network.
- `pinia` is not randomly mocked for page tests when a `use*Store` mock is enough.

## Anti-Patterns

```typescript
// Store mocks buried only inside vi.mock with no outer handles
vi.mock('@/stores/auth', () => ({
  useAuthStore: vi.fn(() => ({ login: vi.fn() })),
}));

// Hitting a real Colyseus URL from a unit test
await useGameStore().createGame({ maxSeats: 2 });
```
