## 0. Scope gate (server)

- [x] 0.1 Подтвердить: этот change — client-only; задач на `happy-tourist-server` / `lobby/rooms` contract / HTTP / schema / DB **нет** (см. proposal Scope/Out of scope, design «Server contract»; подтверждено review-change align-back vs sibling create options)

## 1. Store: per-hint progress

- [x] 1.1 Перед работой: `design.md` (D2/D6), delta `specs/lobby/onboarding/spec.md` (SC-ONBOARD-03/04/05/06/09/17/18), skill `.agents/skills/client/work-with-lobby/onboarding.md`, текущий `../happy-tourist.github.io/src/stores/lobbyOnboarding.ts` (+ store tests)
- [x] 1.2 Заменить binary `completed` на device `doneHints` (+ migrate legacy `{completed:true}`/`'1'` → все id каталога); API `markHintDone` / `isFullyComplete` / Already know = all done / Repeat = clear; session `activeHintId` + `onTourDestroyed` → `markHintDone(activeHintId)` только если id ещё set (explicit dismiss/advance); abort leave/close → clear `activeHintId` до destroy (не full complete, текущий hint не done) — store vitest SC-ONBOARD-09 (+ progress/migrate/dismiss≠complete / abort≠mark)

## 2. i18n create-hint copy

- [x] 2.1 Перед работой: design D5 (точные ключи/RU), SC-ONBOARD-20, `../happy-tourist.github.io/src/i18n/en-US/index.ts` (`lobby.onboarding`), skill `work-with-localization`
- [x] 2.2 Добавить `mapHint` / `packHint` / `seatsHint` / `opponentHint` / `taskSetsHint` по таблице D5; убедиться assert/i18n тест SC-ONBOARD-20 проходит вместе с suite онбординга

## 3. Lobby surface + create sequence wiring

- [x] 3.1 Перед работой: design D1/D3/D4/D7, SC-ONBOARD-01/02/13–21, `LobbyPage.vue`, `boot/driver.ts`, create `data-test-id`s, `LobbyOnboarding.test.ts` / `LobbyCreateWire.test.ts` как контракт полей
- [x] 3.2 Провод Driver (только `start`/`refresh`/`clear` у vue3-driver — пауза = конец сегмента + session gate): welcome только при пустом `doneHints` (partial → auto-resume surface без welcome/Explain, SC-ONBOARD-21); resume not-done `createBtn`→`rooms`; после `rooms` waiting-for-create (не full-complete); на open create — map→pack intros подряд + `:disable`/lock без unlock между ними, unlock после обоих; selection + 500ms + wait target mounted (pack: `!packDetailLoading`) → seats→opponent и/или taskSets; сегмент-terminal при незакрытом каталоге — `doneBtnText`=Далее (SC-ONBOARD-11/18); explicit popover close/Далее/Готово = `markHintDone(activeHintId)`; abort leave Lobby / close create → clear `activeHintId` до destroy (тот же hint resume); Готово только на последнем remaining = full complete; Назад без снятия done; confirm gate без регрессии; dark popover SC-ONBOARD-12 без регрессии — vitest SC-ONBOARD-01/02/04/11/12/13–21 (mock `useDriver`)

## 4. Skill canon + client verify

- [x] 4.1 Перед работой: обновлённые store/page/tests, topic `work-with-lobby/onboarding.md`, `client-work-with-test` (onboarding mock Driver)
- [x] 4.2 Обновить `onboarding.md` под `doneHints` / create chain / dismiss≠full complete; из `../happy-tourist.github.io` прогнать `npm test` (онбординг + create), `npm run lint`, `npm run typecheck` — зелёные
