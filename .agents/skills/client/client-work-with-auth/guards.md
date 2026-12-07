# Router guards (`authGuard.ts`)

Read with the [core auth skill](SKILL.md) when changing navigation auth,
silent guest entry, Login upgrade bounce, or staff/admin route meta.

## Files

| Path | Role |
|------|------|
| `src/router/authGuard.ts` | `authBeforeEach`; shared `silentGuestInFlight`; `resetSilentGuestInFlightForTests` (tests only) |
| `src/router/index.ts` | `Router.beforeEach(authBeforeEach)` |
| `src/router/routes.ts` | `meta.requiresAuth` / `guest` / `requiresStaff` / `requiresAdmin` |

## Pattern

```ts
// Shared in-flight silentGuestInFlight dedupes concurrent navigations.
export async function authBeforeEach(to: RouteLocationNormalized) {
  const auth = useAuthStore();
  await auth.whenReady();

  if (to.meta.requiresAuth && !auth.isAuthenticated) {
    if (to.meta.requiresStaff || to.meta.requiresAdmin) {
      return '/lobby'; // no anonymous on this hop (SC-AUTH-12)
    }
    try {
      await auth.loginAnonymously(); // via shared in-flight promise
      if (!auth.isAuthenticated) {
        return isLobbyTarget(to) ? true : '/lobby'; // never Login (SC-AUTH-11b)
      }
    } catch {
      // error already in store (SC-AUTH-11b)
      return isLobbyTarget(to) ? true : '/lobby';
    }
  }

  if (to.meta.guest && auth.isAuthenticated) {
    const allowAnonymousOnLogin = to.name === 'login' && Boolean(auth.user?.anonymous);
    if (!allowAnonymousOnLogin) {
      return '/lobby';
    }
  }

  // Client nav gating only — server still enforces (SC-ROLE-08).
  if (to.meta.requiresAdmin && !auth.isAdmin) {
    return '/support';
  }

  if (to.meta.requiresStaff && !auth.isStaff) {
    return '/support';
  }
}
```

## Cases

| Case | Behavior |
|------|----------|
| Ordinary `requiresAuth`, no session | Silent `loginAnonymously` (shared in-flight); stay on `to` (SC-AUTH-11). Fail / no session after resolve → `/lobby` once, or **stay** if `to` is already Lobby (no Lobby-only redirect); store error; **never** `/login` (SC-AUTH-11b). Includes `/account` / `/support` — page-level rules unchanged; do not special-case in the guard. |
| `requiresStaff` / `requiresAdmin`, no session | `/lobby`; **no** anonymous on that hop; **not** Login (SC-AUTH-12). A later Lobby entry MAY still silent-guest. |
| Login + anonymous session | Stay (upgrade via **direct URL**; SC-AUTH-13) |
| Login + registered session | Bounce → `/lobby` |
| Other `meta.guest` (e.g. forgot-password) + any authenticated | Bounce → `/lobby` (incl. anonymous) |
| Authenticated but not staff/admin on staff/admin route | `/support` |

## Route meta

| Path | Meta |
|------|------|
| `/login`, `/forgot-password` | `guest: true` |
| `/confirm-email`, `/reset-password` | public (neither `guest` nor `requiresAuth`) |
| `/lobby`, `/account`, `/support`, `/support/:id`, `/game/:roomId`, packs/maps | `requiresAuth: true` |
| `/support/staff` | `requiresAuth` + `requiresStaff` |
| `/admin/users` | `requiresAuth` + `requiresAdmin` |

Router mode is **hash**. Always await `whenReady()` before deciding auth redirects — otherwise a restored token looks logged-out on first paint. Staff/admin meta gates **nav only** — HTTP still enforces on the server. Do **not** document ordinary `requiresAuth` → `/login` as a guard path; Login is reached only by direct URL (or explicit in-app navigation that is not this guard).

## Tests

- `src/router/__tests__/authGuard.test.ts` — silent guest stay/fail → Lobby (once / stay on Lobby), staff/admin → Lobby (no anonymous), Login anonymous stay / registered bounce, concurrent in-flight dedupe (`resetSilentGuestInFlightForTests`).
- `src/pages/__tests__/LoginPageSilentGuest.test.ts` — hide «Войти как гость» when already anonymous; upgrade submit keeps session path (SC-AUTH-14/15).
