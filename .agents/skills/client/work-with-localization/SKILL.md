---
name: work-with-localization
description: >-
  Patterns for vue-i18n strings in the happy-tourist Quasar client (boot/i18n,
  src/i18n, useI18n / $t). Use when adding or changing translations or
  user-facing copy — namespaces `auth.*`, `header.*`, `lobby.*`, `game.*`,
  `support.*`, `content.*` (packs + CSV keys; no csvImportModal*), `maps.*`.
  Catalog locale key is en-US (RU copy). Domain key lists live in body / related
  store topics (content.md), not in this description.
---

# Work With Localization

Use this skill for **client** UI strings (`happy-tourist.github.io`).

Stack: **vue-i18n 11**, Composition API (`legacy: false`), default locale **`en-US`**.

There is **no** country config, phone masks, locale switcher, or brand localization in this app.

## Reality check

Boot and message catalog exist; Login / Lobby still mostly **hardcode Russian**. Scaffold keys (`failed` / `success`) are barely used. **Exceptions already on i18n:** `login.google`; **auth-email** `auth.forgot*` / `auth.confirmSentDialog` / cabinet / verify-reminder keys (RU; post-send texts mention папка «Спам»); **password / cabinet profile** `auth.passwordPolicy` / `auth.passwordRule*` / `auth.passwordStrength*` / `auth.displayName*` / `auth.changePassword*` / `auth.currentPassword*` / `auth.logout` / `auth.login` (RU; register/reset/change-password; `auth.login` for LoginPage — no header guest login SC-BRAND-22); `game.say.*` (preset labels / affordance — never put display copy in the wire `presetId`); `game.peekStatusFlash.correct` / `.wrong` / `.timeout` («Правильно!» / «Ошибка!» / «Не успел!» — App header 10s + Notify toast SC-PRESENCE-36 / SC-BOARD-88); `game.readyButton` / `game.countdownSoon`; leave UX `game.leave` (aria-only for Game brand-logo exit **and** right-side icon-only `header-game-leave` — SC-LEAVE-13 / SC-BRAND-31; **no** visible `:label`) / `game.leaveConfirm` / `game.leaveCancel` / `game.leaveExit`; toolbar/Account session keys `auth.login` / `auth.logout` are **aria-only** on wide toolbar + Account icon-only logout (SC-BRAND-31/32; burger menu text labels stay); `header.*` (lobby/packs/maps/support/moderation/menu/theme — shared App section nav SC-BRAND-11…20); `auth.backToLobby` (aria-only for non-Game always-button logo → lobby / lobby noop; no page «В лобби» buttons); finish UX `game.knowledgeDeliveredModal` / `game.knowledgeDeliveredModalCut` / `game.knowledgeDeliveredModalOk` / `game.finishStripAria` (no numeric `finishPlace` badge; `outcome` finish|cut; SC-FINISH-42 «очков знаний»); standings `game.standingsOpenAria` / `game.knowledgeStandingsProvisional` / `game.knowledgeStandingsFinal` (D5/D6 — place from live `knowledgeStandings`, not schema gate; «очков знаний»); knowledge HUD `game.knowledgeCounterAria` / `game.focusActionable`; peek modal `game.peekModal` / word-only peek/compose badge via `content.difficultyWord.{n}` (SC-BOARD-50 / SC-PACK-276 — no `Сложность:` / digit; legacy digit-only `game.peekDifficulty` / unused portrait `game.peekSlotEmpty`) / `game.peekAffordance`; lobby density keys **removed** (SC-LOBBY-40/41); grille UX `game.rescueAffordance` / `game.returnAffordance` (**no** `pushAffordance`/`endTurn`/`soloUnlimitedModal*`) / `game.allJailWarningModal*` (**inert** — teleport modal retired SC-MOVE-119; **no** `returnConfirm*` — return uses strip icon only); **support** `support.*` (topics incl. `change_pack` / statuses/guest warning / staff+admin nav / rate-limit `support.errors.*` / roles — RU); **content packs** `content.*` (unified packs list + filters/favorites; **no** in_catalog list badge SC-PACK-185; author re-edit / cancel→draft; ordinal `taskSetLabel` «Набор заданий #{n}» **without** author (legacy `taskSetLabelFrom`); catalog overflow `packCardSetsOverflow` «ещё {k}» SC-PACK-249; card stats `taskSetCardTotal` «Заданий:» / `taskSetCardDiff1..3` «Лёгкие:»/«Средние:»/«Сложные:»; short card actions `taskSetCardUnpublish` «Снять» / `taskSetCardRepublish` «Вернуть» on catalog `PackListCardTile` **and** task-set cards (SC-PACK-241/243/250; pack **header** + confirm keep long `unpublish`/`republish`); short card badges `taskSetCardBadge.*` SC-PACK-240 (catalog revise uses `taskSetCardBadge.needs_revision` «ДОРАБОТАТЬ», not long `statuses.needs_revision`); thread marks `taskSetStatusMarks.*` on add-task-set; crumbs replace «К наборам»/live «Вернуться»; staff «Модерация» in App header not list chrome; «Набор карточек» working copy + unified submit; `addTaskSet*` **no** collection gate; `deleteAddTaskSetDraft*` / `addTaskSetDraftStatus` (SC-PACK-264…275); staff soft-unpublish `unpublish` / `republish` / `unpublishedByStaff` / `unpublishConfirm` (warns open requests cancelled — SC-PACK-139); `statuses.needs_revision` = «Нужна доработка»; `moderationThread` / `reply` / `sendReply` / `emptyThread` / `authorStaff` / `authorYou` / `authorUser`; `difficultyWord` (compose/peek word-only badge SC-PACK-276 / SC-BOARD-50; digit-prefix `difficulty.{n}` stays for list tooltips / legacy select) / `slotEmpty` / `slotFilled` / `submitHintNotDirty` (packs = server `hasUnsubmittedChanges` SC-PACK-234/271; maps session dirty SC-MAP-65); `deleteCardConfirm` / `deleteCardConfirmPublished` by hasLive; answers/tasks CSV `exportAnswersCsv` / `importAnswersCsv` / `exportTasksCsv` / `importTasksCsv` / `csvImportFailed` / `csvImportDisabled` / `csvAnswersHint` / `csvTasksHint` / `csvTasksNeedAnswers` / `csvTasksImportDisabled` / `csvTasksMissingAnswers` / `csvImportFormatLabel` / `csvAnswersFormatExample` / `csvTasksFormatExample` / list-tile Edit=`content.edit` («Редактировать»); Delete=`deleteCard`/`deleteTask`; compose titles MAY `editCard`/`editTask` (SC-PACK-210…229/239…251/283); quiet autosave; cascade yellow; author delete unpublished confirms; staff Approve / needs-revision / take; **no block UI**; gate login/verify; `content.errors.*` incl. `edit_locked` / `submit_need_task_sets` / `pack_unpublished` — RU). **lobby** also: `taskSetOption` `{pack} · {set}` + legacy `packSetsCaption`; card keys `join` / `roomCardSeats*` / `roomCardTourists*` (label plurals; count via `capacity` / bare n) / `roomCardTaskSetLabel` / `roomCardStatusWaiting|Playing` (SC-LOBBY-24/25/26/33/34/36; **no** set author); **onboarding** `lobby.onboarding.*` — `welcomeTitle` / `welcomeBody` (incl. journey sentence SC-ONBOARD-10) / `explain` / `alreadyKnow` / `createHint` / `roomsHint` / create-form `mapHint`/`packHint`/`seatsHint`/`opponentHint`/`taskSetsHint` (D5 / SC-ONBOARD-20) / `repeat` / `complete` (SC-ONBOARD-22…24) / `trainingPeopleOnlyBody`/`Ok` (SC-LOBBY-60) / `next`/`prev`/`done` = Далее/Назад/Готово wired into Driver boot + per-step `doneBtnText` (SC-ONBOARD-11/18; boot `i18n` before `driver`); game training bodies `game.onboarding.*` (bundles intro…finish — chrome reuses lobby next/prev/done). **maps** `maps.*` (list filters/statuses without in_catalog badge; View vs Edit; never-published→Edit; crumbs; View meta `seatConfig` / `viewOnlySubtitle`; list card capacity `mapCardPlayers` / `mapCardTourists` «ИГРОКОВ:»/«ТУРИСТОВ:» SC-MAP-55 — **not** `seatConfig` on the card; list pills reuse `content.taskSetCardBadge.*` + short `taskSetCardUnpublish`/`taskSetCardRepublish` — **not** long `maps.draftOnly` / `maps.unpublishedByStaff` on the pill; confirm keeps long `maps.unpublish*`; paint tools hidden in View). Product copy lives under locale key **`en-US`** (Russian strings) — there is no separate `ru-RU` catalog. Do **not** reintroduce `game.touristChipAria` (chip/`q-menu` removed).

**Auth-email language canon:** new human-facing strings in the auth-email contour (confirm/forgot success, confirm/reset SPA outcomes, cabinet, verify reminder, **password policy / strength / displayName / change-password**) MUST be **Russian**. After any mail send, remind the user to check the spam folder («Спам»). Forgot success must **not** hedge with «если аккаунт существует»; unknown email → `auth.forgotNotFound`. Do not require English copy for these surfaces.

When adding **new** user-facing strings, prefer i18n keys via `$t` / `useI18n`. Do not mass-migrate hardcoded Russian unless the user asks.

## Rules

| Do | Don't |
|----|--------|
| Put user-facing strings in `src/i18n/en-US/` and use `$t` / `useI18n` | Hardcode new shared UI copy in pages when adding fresh strings |
| Keep messages under the `en-US` locale tree (typed schema from that locale) | Invent a second `createI18n` or bypass the Quasar boot instance |
| Use Composition API (`useI18n`) in `<script setup>` | Assume Options API / `this.$t` patterns from Vue 2 apps |
| Mirror key shape if you add another locale later | Add country masks, brand locale maps, or a language switcher unless asked |
| Peek/compose difficulty badge = `t(\`content.difficultyWord.${n}\`)` (word only) | Revive `content.difficultyBadge` / `game.peekDifficultyBadge` («Сложность: {word}») or use digit `game.peekDifficulty` / `content.difficulty.{n}` as badge copy |

## Layout

| Path | Role |
|------|------|
| `src/boot/i18n.ts` | Quasar boot: `createI18n`, `locale: 'en-US'`, `legacy: false`, `app.use(i18n)` |
| `src/i18n/index.ts` | Locale map (`'en-US'` → messages) |
| `src/i18n/en-US/index.ts` | Message catalog (master schema for TypeScript) |
| `quasar.config.ts` → `boot` | Registers `'i18n'` (with `'colyseus'`) |

## Bootstrap

```ts
// src/boot/i18n.ts
const i18n = createI18n<{ message: MessageSchema }, MessageLanguages>({
  locale: 'en-US',
  legacy: false,
  messages,
});
app.use(i18n);
```

`MessageSchema` is derived from `messages['en-US']`. Do not create another i18n instance in pages or stores.

## Adding / changing strings

1. Open `src/i18n/en-US/index.ts`.
2. Add a key (flat or nested). Prefer clear namespaced keys, e.g. `lobby.title`, `game.yourTurn`.
3. In the page/component, use `$t` in the template or `useI18n()` in script.

**Catalog shape:**

```ts
// src/i18n/en-US/index.ts
export default {
  failed: 'Action failed',
  success: 'Action was successful',
  login: {
    google: 'Продолжить с Google', // LoginPage; catalog lives under en-US even when copy is RU
  },
  auth: {
    forgotSuccess:
      'Письмо со ссылкой отправлено. Проверьте почту и папку «Спам».',
    forgotNotFound: 'Аккаунт с таким email не найден',
    confirmSentDialog: 'Письмо отправлено. Проверьте почту и папку «Спам».',
    passwordPolicy:
      'Пароль: минимум 8 символов, латиница (строчная и заглавная), цифра и символ',
    passwordRuleMin: 'Не меньше 8 символов',
    // … passwordStrength* / displayName* / changePassword* / logout / login — human-facing RU
    // … cabinet / forgot / confirm / reset keys — human-facing RU
  },
  lobby: {
    map: 'Карта',
    pack: 'Набор карточек',
    taskSets: 'Наборы заданий',
    mapCapacity: '{players}×{tourists}',
    maxSeats: 'Число мест',
    opponentMode: 'Соперник', // SC-LOBBY-50; after maxSeats
    opponentPeople: 'Люди',
    opponentAi: 'AI',
    emptyMaps: 'Нет опубликованных карт',
    emptyPacks: 'Нет опубликованных наборов',
    emptyTaskSets: 'Нет опубликованных наборов заданий',
    taskSetOption: '{pack} · {set}', // SC-LOBBY-24; set = content.taskSetLabel
    packSetsCaption: '{pack} · {sets}', // legacy one-line listing; card uses roomCard*
    capacity: '{seats} / {maxSeats}', // SC-LOBBY-25 seats count cell only
    join: 'Войти', // SC-LOBBY-33 outline join
    roomCardSeatsOne: 'Место', // SC-LOBBY-25/36; plural by maxSeats
    roomCardSeatsFew: 'Места',
    roomCardSeatsMany: 'Мест',
    roomCardTouristsOne: 'Турист', // SC-LOBBY-25/36; plural by touristsPerPlayer; count bare n
    roomCardTouristsFew: 'Туриста',
    roomCardTouristsMany: 'Туристов',
    roomCardTaskSetLabel: 'Набор #{n}', // SC-LOBBY-26 short ordinal on ~180 card
    roomCardStatusWaiting: 'ОЖИДАНИЕ', // SC-LOBBY-34
    roomCardStatusPlaying: 'ИГРА',
    onboarding: {
      // SC-ONBOARD-01…06/10/11/18/20 — RU under en-US; Driver chrome + create-form hints
      welcomeTitle: 'Добро пожаловать в «Счастливый турист»',
      welcomeBody:
        'В нашем путешествии ты узнаешь много нового! Коротко покажем, как начать партию в лобби.',
      explain: 'Объяснить правила',
      alreadyKnow: 'Уже умею играть',
      createHint: 'Начать можно, создав игру.',
      roomsHint: 'Или войдите в одну из уже созданных игр.',
      mapHint: 'Необходимо выбрать карту, на которой будут путешествовать ваши туристы.',
      packHint:
        'Необходимо выбрать набор карточек с заданиями, которые нужно будет проходить во время путешествия.',
      seatsHint:
        'Каждая карта рассчитана на определенное количество мест. Вы можете выбрать 1 место, и тогда будете играть один. А можете выбрать несколько, чтобы играть с друзьями или с компьютером.',
      opponentHint:
        'Вы можете выбрать играть с реальными игроками или с компьютером.<br/><br/>Если выберете играть с людьми, то ваша созданная игра появится в общем списке и ваши друзья смогут к ней подключиться.<br/><br/>Если выберете играть с компьютером, то ваша игра в общем списке не появится. Все свободные места для игры займет компьютер.',
      taskSetsHint:
        'У каждого набора карточек может быть несколько наборов заданий. Вы можете выбрать с каким набором играть.',
      repeat: 'Повторить обучение',
      /** Complete training — replaces Repeat while game catalog incomplete (SC-ONBOARD-22…24). */
      complete: 'Завершить обучение',
      /** People create/join gate while game training incomplete (SC-LOBBY-60). */
      trainingPeopleOnlyBody: 'В режиме обучения вы можете играть только с компьютером.',
      trainingPeopleOnlyOk: 'Понятно',
      next: 'Далее',
      prev: 'Назад',
      done: 'Готово',
    },
    grilleDensity: 'Плотность решёток',
    grilleDensityFew: 'мало',
    grilleDensityMedium: 'средне',
    grilleDensityMany: 'много',
    catapultDensity: 'Плотность катапульт',
    catapultDensityFew: 'мало',
    catapultDensityMedium: 'средне',
    catapultDensityMany: 'много',
  },
  game: {
    say: {
      affordance: 'Сказать',
      hello: 'Всем привет',
      luck: 'Удачи',
      ready: 'Готов начать!',
    },
    readyButton: 'Готов начать',
    countdownSoon: 'Игра скоро начнётся',
    leave: 'Выход из игры',
    leaveConfirm: 'Вы уверены? Если выйдете, прогресс будет сброшен.',
    leaveCancel: 'Отмена',
    leaveExit: 'Выйти',
    finishPlaceModal: 'Вы {n}-й!',
    finishPlaceModalOk: 'ОК',
    timeExpiredModal: 'Вы не успели довести туристов до финиша вовремя.',
    timeExpiredModalOk: 'ОК',
    // no stepsExhaustedModal* — solo end is timer-only (SC-PRESENCE-21/35)
    finishStripAria: 'Финиш',
    finishPlaceBadgeAria: 'Место {n}',
    stepsCounterAria: 'Шаги',
    peeksCounterAria: 'Просмотры',
    budgetInfinity: '∞',
    endTurn: 'Завершить ход', // aria-only for end-turn affordance on own avatar
    focusActionable: 'Выбрать ближайшего туриста',
    peekDifficulty: 'Сложность: {n}', // legacy digit — badge uses content.difficultyWord.{n} directly (no peekDifficultyBadge)
    peekQuestionFallback: 'Вопрос',
    peekSlotEmpty: 'Слот', // legacy — portrait empty slots are unlabeled
    peekSubmit: 'Ответить',
    peekSpectatorHint: 'Игрок отвечает на вопрос…',
    peekAffordance: 'Посмотреть под плиткой',
    // Shared Q&A — not stub Correct/Wrong
    soloUnlimitedModal: 'Вы один. Ходы и просмотры безлимитны. У вас 1 минута.',
    soloUnlimitedModalOk: 'ОК',
    rescueAffordance: 'Освободить туриста',
    pushAffordance: 'Толкнуть туриста',
    returnAffordance: 'Вернуть на поле',
    allJailWarningModal: 'Все туристы попали в решётки. Они отправлены на стартовые клетки.',
    allJailWarningModalOk: 'ОК',
    allJailSkipToast: 'Все туристы в решётке — ход пропущен',
    /**
     * Game training hint bodies — verbatim canon (design D7 / SC-GAMEON).
     * Tour chrome Далее/Назад/Готово reuses lobby.onboarding.next|prev|done.
     * Full tree: intro/moves/task/answer/correct/wrong/jail/rescue/catapult/finish.*
     */
    onboarding: {
      /* … see src/i18n/en-US/index.ts — do not invent alternate copy … */
    },
    presenceAi: 'AI', // SC-PRESENCE-60 bot caption under avatar
    knowledgeDeliveredModal:
      'Все ваши туристы дошли до финиша и доставили {n} очков знаний', // SC-FINISH-42
    knowledgeDeliveredModalCut:
      'Соперники финишировали. Ваши туристы, которые успели, доставили {n} очков знаний',
    standingsOpenAria: 'Таблица мест', // header list — SC-PRESENCE-72/75 (beside status)
    knowledgeStandingsProvisional:
      'Пока {place}-е место — доставлено {n} очков знаний', // multi finish modal — D6 / SC-FINISH-42
    knowledgeStandingsFinal: '{place}-е место — доставлено {n} очков знаний',
  },
  support: {
    title: 'Поддержка',
    guestWarning: '…', // anonymous: no mail notify + session-loss risk
    filterTopic: '…',
    filterTopicAll: '…',
    filterStatus: '…',
    filterStatuses: { open: '…', closed: '…', all: '…' },
    emailUnverified: '…', // AdminUsersPage badge
    topics: { problem: '…', suggestion: '…', /* … */ },
    statuses: { under_review: '…', in_progress: '…', awaiting_response: '…', closed: '…' },
    roles: { user: 'Игрок', moderator: 'Модератор', admin: 'Админ' },
    errors: {
      rate_limit_creates_per_day: '…',
      rate_limit_open_tickets: '…',
      rate_limit_messages_per_hour: '…',
      ticket_closed: '…',
      // map API codes → support.errors.* in stores/support
    },
  },
};
```

**Template:**

```vue
{{ $t('failed') }}
```

**Composition API (`<script setup>`):**

```ts
import { useI18n } from 'vue-i18n';

const { t } = useI18n();
// t('failed')
```

Named placeholders use `{name}` in the message and a params object: `t('key', { name: value })`.

## Checklist

- [ ] New user-facing string lives in `src/i18n/en-US/`
- [ ] UI uses `$t` or `useI18n().t` (not a new hardcoded string for fresh copy)
- [ ] No second `createI18n` / no Options-API-only assumptions
- [ ] No country / phone / brand localization scaffolding unless requested
