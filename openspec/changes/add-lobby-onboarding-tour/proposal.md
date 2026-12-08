## Why

Новый игрок, попадая в лобби, не понимает, с чего начать партию. Нужен короткий обучающий контур: приветствие с выбором «объяснить / уже умею» и две подсказки по ключевым зонам лобби (создать игру / список доступных), с возможностью пройти обучение снова. После первого прохода тура выяснилось: stock popover Driver.js остаётся «светлым» в Quasar Dark, а кнопки chrome тура — на английском; welcome-copy нужно усилить путешествием.

## What Changes

- На экране Lobby при первом визите (пока обучение не отмечено пройденным) показывать приветственную модалку с двумя действиями: «Объяснить правила» и «Уже умею играть».
- Текст welcome body сразу после заголовка «Добро пожаловать…» начинается с фразы про путешествие («В нашем путешествии ты узнаешь много нового!»), затем краткое введение про старт в лобби.
- «Объяснить правила» запускает пошаговые подсказки (подсветка «Создать игру», затем области «Доступные игры»).
- «Уже умею играть» и любое закрытие тура подсказок отмечают обучение пройденным на этом устройстве; автопоказ больше не повторяется.
- Рядом с блоком приветствия лобби («Привет, …») — всегда видимое действие «Повторить обучение» (сброс прогресса и снова модалка).
- Прогресс хранится локально на устройстве (без синхронизации с аккаунтом в этом change).
- Chrome тура Driver (Далее / Назад / Готово) — на русском через i18n.
- Popover тура подстраивается под текущую тему UI (Quasar Dark / light): в тёмной теме не остаётся stock light-карточки.

## Capabilities

### New Capabilities

- `lobby/onboarding`: приветственная развилка и пошаговые подсказки лобби (create + список доступных игр), локальный прогресс, повтор обучения; theme-aware Driver chrome + RU labels.

### Modified Capabilities

- (нет) — create/join/listing из `lobby/rooms` не меняют контракт; onboarding — отдельный UX-слой поверх лобби.

## Scope

- Capability ID: `lobby/onboarding`.
- Пакет: **client** only (Lobby UX, локальное хранение прогресса, библиотека тура, CSS/i18n polish тура).
- Аудитория: все авторизованные пользователи лобби (гость и зарегистрированный) одинаково.
- Модалка приветствия: **persistent** — закрыть можно только двумя кнопками (без третьего исхода через Esc/оверлей/крестик).
- Theme fit тура: CSS под `body.body--dark` (и light stock / минимальный light override), без отдельного design mock.

## Out of scope

- Подсказки на Game / board / canvas.
- Серверная синхронизация флага обучения с аккаунтом / HTTP / DB.
- Обучение create-модалки (выбор карты/пака/мест) и join flow внутри карточки.
- Смена правил create/join/listing (`lobby/rooms`).
- Отдельный design mock / pixel-perfect бренд-chrome тура сверх читаемого theme-aware popover.
- Правка текста шага createHint (пока без новой формулировки от продукта).

## Impact

- Client: Lobby UX, локальный persist прогресса, зависимость `@gfmois/vue3-driver` + `driver.js`, i18n (welcome + Driver chrome), CSS theme overrides для `.driver-popover`, vitest на сценарии onboarding (+ chrome/copy asserts где уместно).
- Server: без изменений (см. `design.md` «Server contract»); флаг онбординга не уходит в HTTP/DB/аккаунт.
- Контракт room/HTTP (`lobby` / `tourist` / create-join): без изменений.
- Meta (после UI): sync client skills `work-with-lobby` / localization / `client-work-with-test` (+ topic onboarding) под theme/RU chrome — см. `tasks.md` §4–§5.

## References

- Explore-решения в чате (lib, localStorage, modal+tour, empty rooms highlight, repeat, any tour dismiss = done; theme + RU chrome polish).
- Sibling: `../happy-tourist.github.io/AGENTS.md`; skills `work-with-lobby` (+ `onboarding.md`), `work-with-localization`, `work-with-stores`, `client-work-with-test`, `work-with-styles`.
- Related main spec (без delta): `openspec/specs/lobby/rooms/spec.md`.
