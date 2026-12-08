## Context

See `proposal.md` — Why. Lobby уже имеет Driver.js (`@gfmois/vue3-driver`), `lobbyOnboarding` store, boot `driver.ts` с scope `lobby` и `onDestroyed` → lobby store. Game-подсказок нет. Дедлайн хода авторитетен в `MyRoom` (`turnUntil`); AI — server scheduler; task modal **не** ставит дедлайн на паузу. Катапульта — paced overlay на GamePage + server pipeline.

Пакеты: **client** (`../happy-tourist.github.io`) + **server** (`../happy-tourist-server`), room name `tourist`.

## Goals / Non-Goals

**Goals:**
- Device-local `gameOnboarding` каталог связок + триггеры на GamePage
- `trainingPause` `{ active }` → freeze `turnUntil` + hold trap pipeline + AI idle
- Lobby: people create/join gate; Complete vs Repeat (**MODIFIED** main always-Repeat); Already know / Complete / Repeat ↔ оба каталога
- Катапульта: static hold до конца связки `catapult` (**MODIFIED** catapult presentation / `game/board`)
- i18n copy = канон из `game/onboarding` spec (без вольной переписки)

**Non-Goals:**
- People-multi обучение / status для чужих людей
- Server persistence прогресса обучения
- Новые tour-библиотеки
- Смена peek toast strings

## Decisions

### D1 — Отдельный store `gameOnboarding`, связь с lobby

- **Choice:** Pinia store `gameOnboarding` + device-local `localStorage` key **`ht-game-onboarding`** (JSON `{ doneBundles: string[] }`, пусто/отсутствие = incomplete — зеркало `ht-lobby-onboarding`). Lobby handlers при Already know / Complete / Repeat вызывают `markAllDone` / `clear` на game store (или shared helper «complete all training» / «reset all training»).
- **Alt:** один объединённый store — отвергнуто, чтобы не ломать существующие lobby SC без нужды; связь явная в LobbyPage handlers.

### D2 — Driver scope `game`

- **Choice:** расширить `boot/driver.ts`: scopes `lobby` | `game` (vue3-driver уже разделяет steps по `scope` в `v-driver-step` / `start(scope)`). **Plugin `onDestroyed` не получает имя scope** (`@gfmois/vue3-driver` прокидывает один глобальный `driver.js` callback) — поэтому session-флаг **`activeDriverScope: 'lobby' | 'game' | null`** (module ref в `boot/driver.ts` или тонкий helper): Lobby/Game выставляют scope **перед** `start`, сбрасывают в `null` после destroy/abort. `onDestroyed` маршрутизирует по этому флагу (lobby → `lobbyOnboarding.onTourDestroyed`; game → `gameOnboarding.onTourDestroyed` / abort **без** `markBundleDone`). Сегмент = одна связка (несколько steps); Назад внутри сегмента; disable prev на первом step; Готово на последнем step связки → `markBundleDone` (весь bundle, не per-step как lobby). Mid-bundle close/dismiss на Game **не** копирует Lobby `onCloseClick`→mark — только abort + `trainingPause` end. Chrome **Далее/Назад/Готово** — переиспользовать `lobby.onboarding.next|prev|done` (те же RU строки); тела шагов — только `game.onboarding.*`.
- **Alt:** отдельный Driver instance вне plugin — лишний риск; остаёмся на vue3-driver.

### D3 — Training pause protocol

- **Choice:** room message **`trainingPause`** with payload `{ active: boolean }` (`true` = start, `false` = end). **Client:** только через Pinia `game` store action `sendTrainingPause(active)` (pages/GamePage **не** вызывают `room.send` напрямую — как move/rescue/say). Start при активации связки; end при Готово / abort mid-bundle / уходе с Game (`onUnmounted` / consented leave) если pause ещё активна. Server keeps a **room-private** flag + owner `sessionId` (no required synced schema field for v1 — AI/solo достаточно server gate; «стол на паузе» = семантика room, не обязательный `@type` в schema).
  - **AuthZ / lifecycle:** start only from a seated non-bot human; idempotent if that seat already owns the pause; ignore/reject start from other seats while owned. Clear on `active: false` from owner, or definitive seat loss (`onLeave` / seat remove — **not** mid-`onDrop` reconnect grace).
  - **Turn deadline freeze (MyRoom analogue: `turnTimerGeneration` + `startTurnDeadline`):** on pause start, if a deadline is armed (`turnUntil > 0`), store `remainingDeadlineMs = max(0, turnUntil - Date.now())`, bump `turnTimerGeneration` (cancel pending timeout), and **park synced `turnUntil = 0`** for the pause duration so the client ring cannot drain on wall clock without a schema pause bit; keep `turnBudgetSeconds` (or a private “was armed” flag) so resume knows the deadline still applies. On clear: if still multi-eligible playing and `remainingDeadlineMs > 0`, re-arm via existing deadline helper with that remaining budget (`turnUntil = now + remaining`, timeout = remaining). Solo / leftover-no-deadline rooms: freeze is a no-op for the clock.
  - **Client frozen ring (moves bundle / pause UX):** HEAD `GamePage` shows the outer turn ring only when `turnUntil > 0` (`showTurnRing`). While training pause parks `turnUntil = 0`, the trainee client MUST still render a **frozen** outer ring on the current (own) seat — value from remembered remaining seconds (or full `turnBudgetSeconds` if unknown) with non-transparent track — so (a) wall-clock does not drain the UI and (b) moves-bundle step «таймер» has a visible highlight target. In solo / no-deadline rooms the reserved presence outer chrome stays mountable (SC-PRESENCE-11); highlight that chrome even when inactive (no fake ticking solo clock).
  - **Trap pipeline hold (MyRoom analogue: `trapPipelineGeneration` / paced `clock.setTimeout` hops):** on pause start while `trapPipelineActive`, cancel the in-flight presentation timeout (generation bump and/or tracked `Delayed.clear` like `botTimers`), **preserve** `trapPipelineActive` + `pipelineLand` + which completion is pending (catapult fire/relocate, grille settle → `onTrapPipelineIdle`, next hop), and store `remainingPresentationMs`. Do **not** undo effects already applied at reveal (grille may already set `piece.trapped` / `remainingTurns` before the settle wait — hold is settle / relocate / pipeline turn-advance, not un-trap). On clear: reschedule the pending completion with the preserved remaining ms. If pause arrives after relocate/settle already applied — too late; see D5 race.
  - **AI:** on pause start call the existing bot-timer cancel path (`clearBotTimers` / `botTimerGeneration`); do not schedule or execute bot board/peek while paused; on clear, re-enter `scheduleBotController` if it is still a bot’s turn.
  - **Board gate:** silent-reject `move` / `returnFromFinish` / `rescue` / `peekPlace` / `peekSubmit` (and retired board equivalents) from **any** seat while paused; `say` / `ready` remain allowed. Teach-then-act: interactive bundles (moves / task / answer / rescue) expect **Готово → pause end →** then the trainee acts; peek reject during the hint is intentional.
- **Alt:** только client-side fake timer — отвергнуто (рассинхрон с сервером). Synced schema boolean — отложено (не нужно для AI/solo gate).

### D4 — People gate client-only (device progress)

- **Choice:** как lobby onboarding — гейт на клиенте до `client.create` / `join` people; сервер AI unlist без изменений. Обход с другого устройства / DevTools возможен (принято, как у lobby flags). Одно persistent informational dialog для create **и** join: body **«В режиме обучения вы можете играть только с компьютером.»**, dismiss **«Понятно»** (i18n `lobby.onboarding.trainingPeopleOnlyBody` / `trainingPeopleOnlyOk`; `data-test-id="lobby-training-people-only"`). Complete control label **«Завершить обучение»** → `lobby.onboarding.complete` (`data-test-id="lobby-onboarding-complete"`), взамен Repeat пока game incomplete — delta **MODIFIED** main «MUST always offer Repeat», иначе после sync противоречие.
- **Alt:** server-enforced training flag per account — нет канона sync прогресса.

### D5 — Catapult hold

- **Choice:** связка `catapult`: GamePage держит **static** highlight и не стартует fling overlay до `markBundleDone('catapult')` / skip. Server **не** применяет catapult relocate / fling chain, пока training pause активна (D3 trap-pipeline hold) — иначе state уедет раньше UI. **Race:** client MUST send `trainingPause` `{ active: true }` as soon as the catapult (or jail) trigger is observed — typically on first synced `revealingCatapultKeys` / own trap — **before** the server presentation budget elapses (HEAD defaults ~`CATAPULT_ANIM_MS` 1500 / `GRILLE_ANIM_MS` 1000). Late pause after `fireCatapultAfterPresentation` already relocated cannot roll back state. После Готово клиент шлёт `trainingPause` end; pipeline resumes оставшийся presentation budget и применяет authoritative destination; клиент тогда запускает обычный reveal/fling path вслед за resumed pipeline (не отдельная server phase `catapultHeld`).
- **Alt:** новый server phase `catapultHeld` — тяжелее; не нужно, если pause держит pipeline + client static gate.

### D6 — Finish standings step

- **Choice:** в каталоге step 5 условный: если `maxSeats === 1`, не регистрировать step в Driver segment.

### D7 — Тексты

- **Choice:** ключи `game.onboarding.*` со строками **дословно** из spec (включая продуктовые опечатки вроде «можено», «перелвернутой», «катапльтой», если так в spec — spec уже содержит канон пользователя). Не «улучшать» copy в apply.

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| Ученик застрял в AI-only до rare-связок | Already know / Complete снимают гейт сразу |
| Client забывает `trainingPause` end | onUnmount Game + store abort + server clear on leave |
| Driver `onDestroyed` смешивает lobby/game | раздельные scopes и handlers |
| Catapult desync presentation vs state | D3 holds trap pipeline + client static gate; после end pause — resume pipeline + overlay |
| Late `trainingPause` after catapult fire | D5: send pause ASAP on reveal (`revealingCatapultKeys` / trap); budget ~1–1.5s; mocha SC-MOVE-144 / SC-BOARD-100 |
| Synced `turnUntil` drains during pause (no schema bit) | D3: park `turnUntil = 0` while paused; restore remaining ms on clear; client frozen ring while parked |
| Plugin `onDestroyed` без scope | D2: session `activeDriverScope` |
| Готово vs Далее на последнем шаге связки (не всего каталога) | per-bundle Готово (не «весь game catalog»), в отличие от lobby catalog-last rule |

## Technical prerequisites (from explore)

- Закрыто: AI/solo-only; freeze; Complete; copy canon; catapult static-first.
- Нет открытых D* блокеров для propose.

## Implementation hooks

**Server:** `MyRoom` — `trainingPause` handler; remaining turn-budget preserve + park `turnUntil=0` while paused; trap-pipeline hold/resume (remaining presentation ms; grille mark-at-reveal OK); AI `clearBotTimers` / re-schedule; mocha SC-MOVE-140…144 / SC-AI-20 / SC-BOARD-100.

**Client:** `stores/gameOnboarding.ts` (`ht-game-onboarding`); LobbyPage Complete/Repeat/Already know + people gate dialog; `game.sendTrainingPause`; GamePage bundle triggers + data-test anchors; `boot/driver.ts` dual-scope `onDestroyed`; i18n `game.onboarding.*` + `lobby.onboarding.complete` / `trainingPeopleOnly*`; vitest.

**Чеклист реализации:** `tasks.md`.

## Migration Plan

- Новый localStorage key `ht-game-onboarding` (`{ doneBundles }`); пусто / отсутствие = incomplete.
- Нет server migration / DB.
- Rollback: убрать client gate + pause handlers; старый дедлайн/AI без паузы.

## Open Questions

- (нет) — message literal зафиксирован: `trainingPause` `{ active: boolean }`.
