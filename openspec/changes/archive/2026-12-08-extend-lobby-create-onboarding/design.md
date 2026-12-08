## Context

See `proposal.md` — Why. Client already has Lobby welcome + Driver (`@gfmois/vue3-driver` / `driver.js`) for two surface steps (`createBtn`, `rooms`), device flag `ht-lobby-onboarding` as `{ completed }`, and create modal fields (map → seats/opponent; pack → task sets) inline on Lobby. Skill canon: `.agents/skills/client/work-with-lobby/onboarding.md`. Server / `lobby/rooms` create contract unchanged.

## Goals / Non-Goals

**Goals:**

- Per-hint progress + resume; full complete only when all catalog hints done, Already know, or Готово on last
- One learning path Lobby → create modal (create tour starts on modal open)
- Intro map→pack without forcing selection; then unlock; selection + ~500ms delay → seats→opponent and/or taskSets by first choice
- Keep RU chrome + dark popover; extend i18n copy

**Non-Goals:**

- Game-board onboarding
- New tour library / server sync of progress
- Changing create payload or listing rules
- Любые правки `happy-tourist-server` (rooms / schema / messages / HTTP / DB / auth)

## Server contract (unchanged — no work)

Client-only overlay поверх существующего Lobby create-flow. **Нет** новых room messages, HTTP routes, schema fields, DB columns, auth API. Прогресс подсказок — только device `localStorage` (`ht-lobby-onboarding` → `doneHints`); без round-trip к server (SC-ONBOARD-09). Create/join/listing `lobby/rooms` (mapId / packId / taskSetIds / maxSeats / opponentMode) и realtime LobbyRoom — без изменений этим change.

**Sibling evidence (align-back):** `happy-tourist-server` `src/rooms/MyRoom.ts` уже парсит create `maxSeats` / `opponentMode` и snapshot map/pack/taskSets (`roomContentSnapshot`) — hints не требуют новых BE claims.

**Client→Server coverage:** UI create-подсказок только подсвечивает уже существующие create controls (`lobby/rooms`); новых server-bound полей/действий/API нет — метка `[fe-only-without-be]` не применяется.

## Decisions

### D1 — Hint catalog IDs (stable)

| id | Anchor | Advance |
|----|--------|---------|
| `createBtn` | create open control | Далее / popover close |
| `rooms` | available-games region | Далее / popover close |
| `map` | create map select | Далее / popover close (no select required) |
| `pack` | create pack select | Далее / popover close |
| `seats` | max seats control | after map selected + delay; Затем Далее |
| `opponent` | opponent mode area | after seats done; one popover |
| `taskSets` | task sets area | after pack selected + delay |

**Готово** only when the shown hint is the last remaining not-done in this catalog.

### D2 — Persistence model (BREAKING vs binary flag)

Store device JSON roughly:

```json
{ "doneHints": ["createBtn", "rooms"] }
```

- Full complete ⇔ every catalog id ∈ `doneHints` (or explicit all-done write on Already know / last Готово).
- Migrate legacy `{ "completed": true }` / `'1'` → all catalog ids done.
- Legacy incomplete / missing → empty `doneHints`.
- Session: keep a lightweight “sequence active / waiting for create open / waiting for selection” gate so Explain does not re-`start` noisily in the same visit; do **not** treat Driver `onDestroyed` as full complete anymore.

**Alternative rejected:** keep boolean `completed` plus separate create flag — conflicts with “нет отдельного тура, есть пройденные подсказки”.

### D3 — Driver session vs pause

`@gfmois/vue3-driver` exposes only `start` / `refresh` / `clear` — **no** `pause` / `destroy` / `moveNext` on `useDriver()`. «Pause» = let the current segment end (Driver natural destroy after last step of that drive, or close), keep **session gates**, then later `start` again. Do not invent a pause API.

- Session gates (not persisted): sequence active / waiting for create open / waiting for selection / **`activeHintId`** (current shown catalog id for dismiss→`markHintDone`).
- Surface: register **all remaining** not-done among `createBtn`→`rooms` as **one** `drive()`, then `start('lobby')` — **Назад** works within the segment.
- After `rooms` done: tour segment ends → **do not** mark full complete; set waiting-for-create. If only create-modal hints remain on Lobby revisit — **no** welcome, **no** surface tour; resume only when create opens.
- On create modal open (after paint / pickers ready): register remaining create intros `map`→`pack` as **one** drive (full-width `.lobby-onboarding-highlight` wrappers + `data-test-id`s: `lobby-create-map`, `lobby-create-pack`, …; `target: () => document.querySelector(...)`), `refresh` + `start` (skip already-done). Mid-segment **Далее** = `markHintDone` + `moveNext` (no new drive); **Назад** = `movePrevious` only.
- **Unlock for map/pack selection only after all remaining map→pack intros are advanced** (same-drive sequential steps; no interactive gap between map and pack intros). Prefer `:disable` on create controls while an intro popover is active **plus** Driver `disableActiveInteraction` as needed. Then overlay off until a selection-triggered hint.
- On selection: wait **500ms** (canon), then **wait until the hint target is in the DOM** (`v-if` seats/opponent after map — sync; taskSets after pack — also wait `!packDetailLoading` / `loadLivePack` so `lobby-create-task-sets` exists, not only the loading caption). Then `nextTick`/`rAF` → `refresh` → one drive for remaining `seats`→`opponent` and/or `taskSets` by first choice. Catalog membership for «last remaining / Готово» stays the full ordered set in D1; **display** order of `taskSets` vs `seats`/`opponent` follows selection branch (SC-ONBOARD-14).
- Mid leave Lobby / close create modal (**abort**, not Далее/popover-close/Готово): persist `doneHints` as-is; **clear `activeHintId` first** (so a subsequent Driver `onDestroyed` does **not** treat abort as advance); tear down active Driver (segment destroy / unmount path) without writing full complete; later resume the **same** remaining hint (SC-ONBOARD-04 abort path).

**Готово vs Далее (segment chrome):** Driver.js labels the primary advance as **Done** (`doneBtnText`) when the step is last in the **current** `drive()` segment. Catalog rule (D1 / SC-ONBOARD-18) is stronger: show **Готово** only when the shown hint is the last remaining not-done in the **full** catalog; otherwise the primary advance MUST read **Далее** even if this segment ends here. Implement via per-step `popover.doneBtnText` / `nextBtnText` (or `onPopoverRender`) keyed off remaining catalog size — e.g. segment-terminal but more catalog hints left → `doneBtnText: t('lobby.onboarding.next')`; true catalog-last → `doneBtnText: t('lobby.onboarding.done')`. Explicit advance: mid-segment Далее → `markHintDone` + `moveNext` (keep session active); Close / last-segment Next / Done → `markHintDone` + `clearActiveHintId` + `destroy` → `continueAfterHint` for **segment end** only. Abort paths above do **not**.

**`onDestroyed` contract:** boot/`onTourDestroyed` MUST NOT write full complete. If `activeHintId` is still set (explicit dismiss / segment end after advance wiring), mark **only** that id done, then clear session active; if `activeHintId` was already cleared (abort leave/close), mark nothing. Full complete only when catalog exhausted / Already know / Готово on last remaining.

**Alternative rejected:** single uninterrupted `drive()` with all steps pre-registered — conditional `v-if` seats/taskSets are not mounted yet.

### D4 — Interaction lock

While a hint popover is visible:

- Prefer create-form `:disable` (map/pack/seats/opponent/taskSets/cancel) while intros / selection-triggered popovers are active, **and** Driver overlay + `disableActiveInteraction` so non-chrome Lobby actions do not fire.
- After **both** applicable map→pack intros are done: unlock create form for map/pack clicks; later unlock again between selection-triggered hints the same way (popover visible ⇒ locked; after Далее/close on that hint ⇒ unlocked until next popover).
- Create **confirm** remains gated by existing `canConfirmCreate` (map + pack + task sets + seats range) — not a separate onboarding rule.
- Driver popover `z-index` in stock `driver.css` is already far above Quasar dialog (~6000); still `refresh` after dialog paint if highlight geometry is wrong (D7).

### D5 — Copy / i18n

Add these `lobby.onboarding.*` keys (RU product copy from explore wording; keep `next`/`prev`/`done`; light grammar fixes only — выберете / А можете / карточек):

| Key | RU copy |
|-----|---------|
| `mapHint` | Необходимо выбрать карту, на которой будут путешествовать ваши туристы. |
| `packHint` | Необходимо выбрать набор карточек с заданиями, которые нужно будет проходить во время путешествия. |
| `seatsHint` | Каждая карта рассчитана на определенное количество мест. Вы можете выбрать 1 место, и тогда будете играть один. А можете выбрать несколько, чтобы играть с друзьями или с компьютером. |
| `opponentHint` | Three paragraphs (Driver description via `innerHTML` — join with `<br/><br/>`): `Вы можете выбрать играть с реальными игроками или с компьютером.` / `Если выберете играть с людьми, то ваша созданная игра появится в общем списке и ваши друзья смогут к ней подключиться.` / `Если выберете играть с компьютером, то ваша игра в общем списке не появится. Все свободные места для игры займет компьютер.` |
| `taskSetsHint` | У каждого набора карточек может быть несколько наборов заданий. Вы можете выбрать с каким набором играть. |

### D6 — Files / layers (client)

| Area | Touch |
|------|--------|
| `src/stores/lobbyOnboarding.ts` | `doneHints`, migrate, `markHintDone`, `isFullyComplete`, Already know / Repeat |
| `src/boot/driver.ts` | `onDestroyed` → no longer = full complete; wire to “current step dismissed = mark current” or handle in page |
| `src/pages/LobbyPage.vue` | step defs, open-create → start create sequence, selection watchers + delay, unlock |
| `src/i18n/en-US/index.ts` | new strings |
| `src/css/app.scss` | reuse dark popover (no new theme work unless z-index vs `q-dialog`) |
| tests | `LobbyOnboarding.test.ts`, `lobbyOnboarding.test.ts` (+ create-hint cases) |
| skill | update `work-with-lobby/onboarding.md` after behavior lands |

### D7 — Prerequisites / blockers from explore

All product D* from explore are decided (progress model, resume, popover close = Далее, branches, Готово at end). No new external service. Technical risk: Driver ↔ Quasar dialog z-index — mitigate with refresh after dialog paint and elevated popover if needed.

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| `onDestroyed` currently marks full complete → would skip create hints | Change store contract (D2); update SC-ONBOARD-04 tests |
| Conditional DOM for seats/taskSets | 500ms + wait target mounted (pack: `!packDetailLoading`) + `nextTick`/`rAF` + `refresh` |
| Segment last step shows Done while catalog incomplete | override `doneBtnText` → Далее until catalog-last (D3) |
| `onDestroyed` used to full-complete | session `activeHintId` + `markHintDone` only (D2/D3); update SC-ONBOARD-04 tests |
| User closes create mid-branch / leaves Lobby | clear `activeHintId` before tear-down; persist doneHints; resume **same** remaining hint (SC-ONBOARD-04 abort / SC-ONBOARD-17) |
| Segment `onDestroyed` after abort | must not mark hint if `activeHintId` already cleared |
| Назад to done hint | show copy only; do not remove from doneHints |
| Partial progress + welcome gate | welcome auto-open only when `doneHints` empty (SC-ONBOARD-01/21); if some done but not all, skip welcome and resume next applicable hint on Lobby/create |

**Welcome when partially done:** if `doneHints` non-empty but not full complete, do **not** show welcome again; **auto-resume** the next surface hint on Lobby (no Explain click) or the next create hint when create opens (SC-ONBOARD-21). Welcome returns only on first incomplete (empty progress) or after Repeat.

## Migration Plan

1. Ship client with reader that upgrades legacy `completed: true` → all hints done.
2. No server migration.
3. Rollback: revert client; old boolean writer compatible if needed via dual-read one release.

## Open Questions

(none material — delay canon 500ms + DOM-ready wait for pack taskSets; welcome only when `doneHints` empty; partial auto-resume; unlock after both map→pack intros; segment chrome Далее vs Готово per D3; abort leave/close clears `activeHintId` before destroy; D5 keys fixed)
