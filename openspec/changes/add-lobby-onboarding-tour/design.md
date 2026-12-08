## Context

См. `proposal.md` — Why. Базовый контур Lobby onboarding уже в client: `@gfmois/vue3-driver` + `driver.js`, boot `src/boot/driver.ts`, store `lobbyOnboarding`, LobbyPage welcome + tour + repeat, i18n `lobby.onboarding.*`, skills topic `work-with-lobby/onboarding.md`. Quasar Dark — `body.body--dark`. Stock `driver.css` hardcode light popover (`#fff` / `#2d2d2d`); chrome кнопки по умолчанию Next / Previous / Done. Этот delta дополняет theme-aware CSS, RU chrome и welcomeBody.

## Goals / Non-Goals

**Goals:**

- Client-only контур: persistent welcome-fork → optional Driver tour (create + available-games region) → device-local completed.
- Стабильные DOM-якоря для Quasar-кнопки create и области списка (включая empty).
- Повтор обучения с greeting-ряда без серверного API.
- Welcome body с journey-фразой; RU chrome тура; popover читаем в Dark (и light).

**Non-Goals:**

- Game/board tour, canvas overlays, account sync флага.
- Рефактор `lobby/rooms` create/join контракта.
- Любые правки `happy-tourist-server` (rooms / schema / messages / HTTP / DB / auth).
- Pixel-perfect brand mock тура; смена createHint / roomsHint без новых product-формулировок.

## Server contract (unchanged — no work)

Client-only overlay поверх существующего Lobby. **Нет** новых room messages, HTTP routes, schema fields, DB columns, auth API. Флаг «обучение пройдено» — только device `localStorage` (`ht-lobby-onboarding`); без round-trip к server (SC-ONBOARD-09). Create/join/listing `lobby/rooms` и realtime LobbyRoom — без изменений этим change.

**Client→Server coverage:** UI тура только подсвечивает уже существующие create/listing controls (`lobby/rooms`); новых server-bound полей/действий/API нет — метка `[fe-only-without-be]` не применяется.

## Decisions

### D1 — Библиотека тура: `@gfmois/vue3-driver` + `driver.js`

- **Выбор:** scoped steps (`scope: 'lobby'`), директива `v-driver-step`, `target` для Quasar host → реальный DOM; автоочистка при unmount/route change.
- **Альтернативы:** raw `driver.js` (ручная регистрация/cleanup); npm `vue3-driver` (wobsoriano, другой пакет, API 0.1.x `VueDriver`/`drive()`) — отвергнуты.
- **Install:** `npm install @gfmois/vue3-driver driver.js` в `../happy-tourist.github.io` (не bare `vue3-driver`; peer `driver.js` ^1.4).
- **Import path (канон):** всегда `from '@gfmois/vue3-driver'` — `Vue3DriverPlugin`, `useDriver`. Upstream README пакета ошибочно пишет `npm i vue3-driver` / `from 'vue3-driver'`; **не** копировать эти строки.
- **Врезка:** Quasar boot `src/boot/driver.ts`, зарегистрирован в `quasar.config.ts` `boot`:

```ts
import { defineBoot } from '#q-app';
import { Vue3DriverPlugin } from '@gfmois/vue3-driver';
import 'driver.js/dist/driver.css';

export default defineBoot(({ app }) => {
  app.use(Vue3DriverPlugin, {
    defaultScope: 'lobby',
    // + onDestroyed → lobbyOnboarding; + RU next/prev/done (D8)
  });
});
```

- **Start API:** `const driver = useDriver(); driver.start('lobby')` (не `drive()` из wobsoriano `vue3-driver`).

### D2 — Welcome = Quasar dialog, не шаг Driver

- Первый контакт — `q-dialog` **persistent** с двумя кнопками; Esc/оверлей/крестик не закрывают (нет третьего исхода).
- «Объяснить правила» → закрыть dialog → `driver.start('lobby')` в том же заходе (после tick/`nextTick`/`rAF`, чтобы шаги успели зарегистрироваться).
- «Уже умею играть» → `markCompleted()`, dialog закрыть, тур не стартовать.

### D3 — Шаги тура только DOM-подсветки

| Index | Target | Copy (RU, через i18n) |
|-------|--------|------------------------|
| 0 | create control (`data-test-id="lobby-create-open"`; `v-driver-step` + `target` на host кнопки) | `lobby.onboarding.createHint`: «Начать можно, создав игру.» |
| 1 | available-games **wrapper** (`data-test-id="lobby-available-games"`) | `lobby.onboarding.roomsHint`: «Или войдите в одну из уже созданных.» |

- **Пример binding (create):** на `q-btn` create —  
  `v-driver-step="{ scope: 'lobby', index: 0, target: '[data-test-id=lobby-create-open]', popover: { description: t('lobby.onboarding.createHint') } }"`  
  (или `target` как `(host) => host` / class-селектор — главное: реальный DOM кнопки, не vnode Quasar).
- **Пример wrapper:** один корневой `div` с `data-test-id="lobby-available-games"` + `v-driver-step` (`scope: 'lobby'`, `index: 1`) вокруг заголовка «Доступные игры» и ветки loading/empty/grid.

- **Wrapper scope:** один стабильный host вокруг заголовка «Доступные игры» **и** всех трёх состояний списка: loading / empty / grid. SC-ONBOARD-07: empty остаётся подсвечиваемым.
- Переход между шагами — штатные кнопки Driver; подписи chrome — **не** дефолт EN, а i18n (см. D8).
- Любое закрытие/abort тура → `markCompleted()` (Driver `onDestroyed` / mid-leave `onTourDestroyed`).

### D4 — Pinia store + localStorage (без plugin persist)

- Setup-store `lobbyOnboarding` (аналог persist helpers у `theme`, **без** HTTP sync): флаги `lobbyCompleted` + session `tourStarted` (не ретраить `start('lobby')` в том же заходе); actions `markCompleted` / `markTourStarted` / `reset` / `onTourDestroyed`.
- Ключ `ht-lobby-onboarding`: JSON `{ "completed": true|false }` (или legacy `'1'`/`'0'`); read на init store.
- **Не** синхронизировать с `/api/*` в этом change.
- Gate автопоказа: `!lobbyCompleted` на mount Lobby (и после `reset` из «Повторить обучение»).

### D5 — UI на LobbyPage + i18n copy

- Welcome dialog (`q-dialog` persistent) + кнопка **«Повторить обучение»** всегда видна на Lobby рядом с блоком приветствия («Привет, …»).
- Обёртка `data-test-id="lobby-available-games"` — см. D3.
- i18n namespace **`lobby.onboarding.*`** в `src/i18n/en-US` (RU copy):

| Key | RU draft |
|-----|----------|
| `lobby.onboarding.welcomeTitle` | Добро пожаловать в «Счастливый турист» |
| `lobby.onboarding.welcomeBody` | Коротко покажем, как начать партию в лобби. В нашем путешествии ты узнаешь много нового! |
| `lobby.onboarding.explain` | Объяснить правила |
| `lobby.onboarding.alreadyKnow` | Уже умею играть |
| `lobby.onboarding.createHint` | Начать можно, создав игру. |
| `lobby.onboarding.roomsHint` | Или войдите в одну из уже созданных. |
| `lobby.onboarding.repeat` | Повторить обучение |
| `lobby.onboarding.next` | Далее |
| `lobby.onboarding.prev` | Назад |
| `lobby.onboarding.done` | Готово |

### D6 — Тесты

- Vitest: store persist (mock `localStorage`); LobbyPage — modal gate, explain → tour start hook (mock `useDriver`), already-know, repeat, host `data-test-id="lobby-available-games"` присутствует (в т.ч. при empty); SC-ONBOARD-10 — welcome body contains journey sentence; SC-ONBOARD-11 — i18n / boot config wires Далее/Назад/Готово (не обязательно рендерить реальный Driver overlay в jsdom).
- SC-ONBOARD-12 — наличие CSS override под `body.body--dark` для `.driver-popover` (assert в тесте стилей / snapshot контракта или grep-style unit, без flaky visual Driver).
- Не гонять реальный Driver.js overlay в jsdom глубже мока composable/plugin.

### D7 — Theme-aware Driver popover (CSS)

- **Выбор:** CSS overrides в client styles (например `src/css/app.scss` или рядом с onboarding) под `body.body--dark .driver-popover` (+ title/description/footer-btn/close/arrow sides), канон как у остальных dark overrides в app. Stock `driver.css` остаётся базой для light.
- **Альтернативы отвергнуты для MVP:** отдельный `popoverClass` + JS sync theme class на каждый `start` (лишняя связка, если CSS на `body.body--dark` уже live); полная замена Driver chrome на Quasar components.
- Mid-tour переключение темы: цвета подхватываются CSS без обязательного restart тура.
- Не требуется pixel-perfect бренд; цель — читаемый dark popover (тёмный фон, светлый текст, согласованные кнопки/стрелка).

### D8 — RU chrome через Driver config + i18n

- В `src/boot/driver.ts` (или эквивалент при старте плагина) задать `nextBtnText` / `prevBtnText` / `doneBtnText` из i18n keys D5 (`lobby.onboarding.next|prev|done`).
- Boot может читать каталог через уже загруженный i18n (`app.i18n` / `i18n.global.t`) — порядок boot: `i18n` до `driver` в `quasar.config.ts`, если ещё не так.
- Не оставлять английские Next / Previous / Done на UI тура.

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| Путаница npm `vue3-driver` vs `@gfmois/vue3-driver` | Install/import только `@gfmois/vue3-driver`; peer `driver.js`; игнор README upstream с bare `vue3-driver` |
| Tour start до регистрации directive steps | start после `nextTick`/`requestAnimationFrame`; шаги в том же page mount |
| Empty list без highlight host | Обязательный wrapper `lobby-available-games` вокруг заголовка + loading/empty/grid |
| Driver CSS vs Quasar Dark | D7: CSS под `body.body--dark .driver-popover`; light — stock |
| Boot order i18n vs driver для RU chrome | `i18n` раньше `driver` в `quasar.config.ts`; иначе static RU strings в boot как fallback only if needed |
| jsdom + Driver overlay flaky | Мок `useDriver`; SC-ONBOARD-11/12 без реального overlay |

## Migration Plan

- Базовый onboarding уже у пользователей; polish — additive CSS/i18n/boot options.
- Rollback polish: убрать dark overrides и RU config → снова stock light EN chrome; welcomeBody можно откатить отдельно.

## Open Questions

- (нет блокеров) createHint / roomsHint остаются как в D5, пока продукт не пришлёт новые формулировки.
- Глубина dark palette (строго Quasar tokens vs простые dark neutrals) — default: читаемые dark neutrals + согласованность с app dark cards; не блокер.

## Implementation checklist

Чеклист реализации — `tasks.md`.
