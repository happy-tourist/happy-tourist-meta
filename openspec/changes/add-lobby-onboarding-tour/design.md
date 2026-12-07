## Context

См. `proposal.md` — Why. Lobby уже умеет create/join/listing (`LobbyPage`, Pinia `game`); онбординга и tour-библиотек в client нет. Quasar подключает расширения через `src/boot/*` + `quasar.config.ts` `boot`, не через `main.ts`. Persist UI-предпочтений на устройстве уже есть по аналогии с темой (`localStorage` helpers), без `pinia-plugin-persistedstate`.

## Goals / Non-Goals

**Goals:**

- Client-only контур: persistent welcome-fork → optional Driver tour (create + available-games region) → device-local completed.
- Стабильные DOM-якоря для Quasar-кнопки create и области списка (включая empty).
- Повтор обучения с greeting-ряда без серверного API.

**Non-Goals:**

- Game/board tour, canvas overlays, account sync флага.
- Рефактор `lobby/rooms` create/join контракта.
- Любые правки `happy-tourist-server` (rooms / schema / messages / HTTP / DB / auth).

## Server contract (unchanged — no work)

Client-only overlay поверх существующего Lobby. **Нет** новых room messages, HTTP routes, schema fields, DB columns, auth API. Флаг «обучение пройдено» — только device `localStorage` (`ht-lobby-onboarding`); без round-trip к server (SC-ONBOARD-09). Create/join/listing `lobby/rooms` и realtime LobbyRoom — без изменений этим change.

**Client→Server coverage:** UI тура только подсвечивает уже существующие create/listing controls (`lobby/rooms`); новых server-bound полей/действий/API нет — метка `[fe-only-without-be]` не применяется.

## Decisions

### D1 — Библиотека тура: `@gfmois/vue3-driver` + `driver.js`

- **Выбор:** scoped steps (`scope: 'lobby'`), директива `v-driver-step`, `target` для Quasar host → реальный DOM; автоочистка при unmount/route change.
- **Альтернативы:** raw `driver.js` (ручная регистрация/cleanup); npm `vue3-driver` (wobsoriano, другой пакет, API 0.1.x `VueDriver`/`drive()`) — отвергнуты.
- **Install:** `npm install @gfmois/vue3-driver driver.js` в `../happy-tourist.github.io` (не bare `vue3-driver`; peer `driver.js` ^1.4).
- **Import path (канон):** всегда `from '@gfmois/vue3-driver'` — `Vue3DriverPlugin`, `useDriver`. Upstream README пакета ошибочно пишет `npm i vue3-driver` / `from 'vue3-driver'`; **не** копировать эти строки.
- **Врезка:** новый Quasar boot (например `src/boot/driver.ts`), зарегистрировать в `quasar.config.ts` `boot`:

```ts
import { defineBoot } from '#q-app';
import { Vue3DriverPlugin } from '@gfmois/vue3-driver';
import 'driver.js/dist/driver.css';

export default defineBoot(({ app }) => {
  app.use(Vue3DriverPlugin, {
    // Driver.js Config (onDestroyed / allowClose / …) + defaultScope
    defaultScope: 'lobby',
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

- **Wrapper scope:** один стабильный host вокруг заголовка «Доступные игры» **и** всех трёх состояний списка: loading («Загрузка списка комнат…»), empty («Пока нет открытых комнат»), grid (`lobby-rooms-grid`). SC-ONBOARD-07: empty остаётся подсвечиваемым; loading тоже внутри host, чтобы якорь не исчезал.
- Переход между шагами — штатная кнопка continue/OK тура Driver; подписи next/done — дефолт библиотеки (отдельные i18n для chrome Driver **не** требуются в этом change).
- Любое закрытие/abort тура → `markCompleted()` (Driver `onDestroyed` / эквивалент через опции плагина или обёртку start).

### D4 — Pinia store + localStorage (без plugin persist)

- Setup-store `lobbyOnboarding` (аналог persist helpers у `theme`, **без** HTTP sync): флаги `lobbyCompleted` + session `tourStarted` (не ретраить `start('lobby')` в том же заходе).
- Ключ `ht-lobby-onboarding`: JSON `{ "completed": true|false }` (или эквивалент `'1'`/`'0'`); read на init store, write в actions `markCompleted` / `reset`.
- **Не** синхронизировать с `/api/*` в этом change.
- Gate автопоказа: `!lobbyCompleted` на mount Lobby (и после `reset` из «Повторить обучение»).

### D5 — UI на LobbyPage

- Welcome dialog (`q-dialog` persistent) + кнопка **«Повторить обучение»** всегда видна на Lobby рядом с блоком приветствия («Привет, …») — и при incomplete, и при completed (не только после прохождения).
- Обёртка `data-test-id="lobby-available-games"` — см. D3.
- i18n namespace **`lobby.onboarding.*`** в `src/i18n/en-US` (RU copy):

| Key | RU draft |
|-----|----------|
| `lobby.onboarding.welcomeTitle` | Добро пожаловать в «Счастливый турист» |
| `lobby.onboarding.welcomeBody` | Коротко покажем, как начать партию в лобби. |
| `lobby.onboarding.explain` | Объяснить правила |
| `lobby.onboarding.alreadyKnow` | Уже умею играть |
| `lobby.onboarding.createHint` | Начать можно, создав игру. |
| `lobby.onboarding.roomsHint` | Или войдите в одну из уже созданных. |
| `lobby.onboarding.repeat` | Повторить обучение |

### D6 — Тесты

- Vitest: store persist (mock `localStorage`); LobbyPage — modal gate, explain → tour start hook (mock `useDriver`), already-know, repeat, host `data-test-id="lobby-available-games"` присутствует (в т.ч. при empty).
- Не гонять реальный Driver.js в jsdom глубже мока composable/plugin, если нестабильно — достаточно проверки вызовов start/completed и DOM `data-test-id`.

## Risks / Trade-offs

| Risk | Mitigation |
|------|------------|
| Путаница npm `vue3-driver` vs `@gfmois/vue3-driver` | Install/import только `@gfmois/vue3-driver`; peer `driver.js`; игнор README upstream с bare `vue3-driver` |
| Tour start до регистрации directive steps | start после `nextTick`/`requestAnimationFrame`; шаги в том же page mount |
| Empty list без highlight host | Обязательный wrapper `lobby-available-games` вокруг заголовка + loading/empty/grid |
| Driver CSS vs Quasar Dark | Подключить stock `driver.css`; при сильном конфликте — минимальный override в app styles (не блокер MVP) |
| jsdom + Driver overlay flaky | Мок `useDriver` в page tests; store/UI ветки без реального overlay |

## Migration Plan

- Новая зависимость только в client; существующие пользователи увидят welcome один раз (ключ отсутствует → incomplete).
- Rollback: удалить boot/store/UI + deps; localStorage-ключ безвреден.

## Open Questions

- (нет блокеров) Черновик RU/`lobby.onboarding.*` зафиксирован в D5; при apply допускается лёгкая правка формулировок без смены смысла.
- Визуальный polish popover Driver vs бренд — later, out of scope.

## Implementation checklist

Чеклист реализации — `tasks.md`.
