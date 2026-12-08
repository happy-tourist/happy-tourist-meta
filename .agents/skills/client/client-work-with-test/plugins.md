# Work With Plugins Tests

Use with the [core test skill](SKILL.md) when tests need vue-i18n, vue-router,
or Quasar globals/stubs.

## i18n (`$t` / `useI18n`)

Handle i18n in the **global** Vitest setup (pass-through that returns the key,
or a minimal `createI18n` with the locales under `src/i18n`). Do **not** add
per-file `global.mocks.$t = vi.fn()` or `i18n.global.t = vi.fn(...)` unless the
setup is missing and you are fixing setup in the same change.

Assert either:

- the **message key** (if setup returns keys), or
- the **fixture string** from the real locale object you loaded in setup.

Product copy conventions: `work-with-localization`.

## vue-router

When the SUT calls `useRouter().push` / reads `useRoute().query`:

- Prefer mocking `vue-router` composables with `vi.mock('vue-router', …)` and
  hoisted `push` / `replace` / `query` fixtures, **or**
- Pass `global.mocks` / a lightweight plugin if the project setup already does.

```typescript
const { mockPush } = vi.hoisted(() => ({
  mockPush: vi.fn(),
}));

vi.mock('vue-router', async (importOriginal) => {
  const actual = await importOriginal<typeof import('vue-router')>();
  return {
    ...actual,
    useRouter: () => ({ push: mockPush }),
    useRoute: () => ({ query: {}, params: {}, path: '/' }),
  };
});
```

Prefer asserting `mockPush` args over full router installation for unit tests.
Hash-mode details matter for e2e, not for most unit assertions.

## Quasar

- `shallowMount` auto-stubs child Quasar components — usually enough.
- For `mount` + real `q-form` / `q-input`, either install Quasar in setup
  (`app.use(Quasar, { … })` / official Vitest AE) or stub only unrelated heavy
  widgets → [forms.md](forms.md).
- Do not assert Quasar-internal class soup (`.q-btn__content`) as behavior.
- **Notify** (peek outcomes SC-BOARD-88): `quasar.config.ts` must keep
  `framework.plugins: ['Dark', 'Notify']`. When the SUT imports `Notify` from
  `quasar` (e.g. `stores/game` `_setPeekStatusFlash`), mock
  `Notify.create` via `vi.mock('quasar', …)` and assert
  `position: 'top'` + RU copy from `game.peekStatusFlash.*`.

## Dark / theme

Theme preference lives in `stores/theme` + Quasar `Dark`. Unit-test via the
store and HTTP spies ([colyseus.md](colyseus.md)); do not require a full Quasar
boot file (`src/boot/theme.ts`) unless the SUT imports it directly.

## Driver.js / vue3-driver (lobby + game onboarding)

Real Driver.js overlay is flaky in jsdom. Keep a **global** mock in
`test/setup.ts` (do not re-mock per file unless asserting a different shape):

```typescript
const driverMocks = vi.hoisted(() => ({
  start: vi.fn(),
  refresh: vi.fn(),
  clear: vi.fn(),
}));

vi.mock('@gfmois/vue3-driver', () => ({
  useDriver: () => driverMocks,
  Vue3DriverPlugin: { install: () => undefined },
}));

config.global.directives = {
  ...config.global.directives,
  'driver-step': {
    mounted() {},
    updated() {},
    unmounted() {},
  },
};
```

Also in the global `beforeEach`: `vi.unstubAllGlobals()` then
`localStorage.clear()` so game tests that stub `localStorage` without
`Storage.clear` do not break theme / `ht-lobby-onboarding` `{ doneHints }` /
`ht-game-onboarding` `{ doneBundles }` isolation. Assert `useDriver().start` /
`refresh` / `clear` (or the hoisted spies) — never mount a live tour. Assert
`start('lobby')` vs `start('game')` by page. Product:
`work-with-lobby/onboarding.md` (SC-ONBOARD-01…25) +
`work-with-pages/game-onboarding.md` (SC-GAMEON). Explicit lobby dismiss →
current hint done only; game mid-dismiss → **not** `markBundleDone`. Assert
SC-ONBOARD-10/11/12 via i18n catalog + `boot/driver.ts` / `quasar.config.ts` /
`app.scss` contract reads (setup stubs `$t` → key); boot routes `onDestroyed` by
`activeDriverScope`.

## Checklist

- `$t` / `useI18n` come from global setup; no ad-hoc per-file i18n mocks.
- Router navigation asserted via mocked `push` / query fixtures.
- Quasar: prefer shallow stubs; real install only when validation mount needs it.
- vue3-driver + `v-driver-step` mocked in `test/setup.ts`; `vi.unstubAllGlobals()`
  + clear `localStorage` each test; assert `start`/`refresh`/`clear`, not real
  Driver.js.

## Anti-Patterns

```typescript
// Per-file $t mock while global setup already provides i18n
const getWrapper = () =>
  shallowMount(Page, {
    global: { mocks: { $t: (k: string) => k } },
  });

// Asserting Quasar internal DOM structure as the contract
expect(wrapper.find('.q-btn__content').text()).toBe('OK');
```
