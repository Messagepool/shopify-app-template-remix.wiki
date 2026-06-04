# Remix to React Router v7

**PR:** `feature/migration-rr-to-remix` into `feature/upgrade-to-react-router`

**References:** [Shopify RR template](https://github.com/Shopify/shopify-app-template-react-router), [upgrade wiki](https://github.com/Shopify/shopify-app-template-react-router/wiki/Upgrading-from-Remix), [Shopify PR #1](https://github.com/Shopify/shopify-app-template-react-router/pull/1)

---

## Summary

Remix and React Router v7 use the same ideas (loaders, actions, SSR). Most of this PR is package and import updates. HN privileges, Redis sessions, and route logic stay the same.

**What changed**

- `@remix-run/*` replaced with `react-router` and `@react-router/*` (pinned to 7.15.1)
- `@shopify/shopify-app-remix` replaced with `@shopify/shopify-app-react-router`
- Build/dev scripts, Vite plugin, ESLint config
- `boundary.headers` on routes that call `authenticate.admin()`
- Webhook handlers updated to use Redis `sessionStorage`

**What did not change**

- Loader and action logic
- Redis session storage and `useOnlineTokens: true`
- HN GraphQL and privilege layer
- Polaris React (Web Components left for a later PR)
- `auth.js` local OAuth proxy

---

## Why we are migrating

Remix is in maintenance mode. Shopify’s current path is `@shopify/shopify-app-react-router` and their [official RR template](https://github.com/Shopify/shopify-app-template-react-router).

---

## Packages and scripts

**Removed:** all `@remix-run/*` packages, `@shopify/shopify-app-remix`, `@remix-run/eslint-config`, and the `resolutions` / `overrides` block.

**Added:** `react-router`, `@react-router/*` at 7.15.1, `@shopify/shopify-app-react-router@^1.2.0`, and individual ESLint plugins. There is no `@react-router/eslint-config`; we follow the same approach as [Shopify PR #1](https://github.com/Shopify/shopify-app-template-react-router/pull/1).

**Upgraded (selected):** Redis session storage to ^6, Polaris to ^13.9, api-codegen to ^2, React 18.3, Vite 6.4. Node engines are now `>=20.19 <22 || >=22.12`.

**Scripts**

| Before | After |
|--------|-------|
| `remix vite:build` | `react-router build` |
| `remix-serve ./build/server/index.js` | `react-router-serve ./build/server/index.js` |
| (none) | `react-router typegen && tsc --noEmit` |

`@react-router/dev` stays in `dependencies` (not `devDependencies`) so Docker builds with `npm ci --omit=dev` still work. Same as our old Remix setup and the Shopify template.

**PM2:** the `pm2` package and scripts remain. `server.js` and `ecosystem.config.cjs` were removed from this PR and will come back in a deployment follow-up.

---

## Config and entry

| File | Change |
|------|--------|
| `vite.config.ts` | `remix()` to `reactRouter()`; dropped `installGlobals` and Remix future flags |
| `tsconfig.json` | added `.react-router/types`, `@react-router/node` types, `rootDirs` |
| `react-router.config.ts` | new file, `ssr: true` |
| `shopify.web.toml` | dev command uses `react-router dev` |
| `.eslintrc.cjs` | manual React/TS/import plugins instead of `@remix-run/eslint-config` |
| `app/entry.server.tsx` | `RemixServer` to `ServerRouter`; streaming logic unchanged |

---

## Application code

### Route imports (13 files)

| Before | After |
|--------|-------|
| `@remix-run/node` | `react-router` |
| `@remix-run/react` | `react-router` |
| `@shopify/shopify-app-remix/server` | `@shopify/shopify-app-react-router/server` |
| `@shopify/shopify-app-remix/react` | `@shopify/shopify-app-react-router/react` |

### Other code changes

**`app/routes/app.tsx`:** `AppProvider isEmbeddedApp` changed to `AppProvider embedded`. `ErrorBoundary` and `boundary.headers` were already there.

**`boundary.headers`:** Required on route files whose loader or action calls `authenticate.admin()`. See [Shopify PR #1](https://github.com/Shopify/shopify-app-template-react-router/pull/1). The old Remix template only had this on `app.tsx`.

| Route | In this PR? |
|-------|-------------|
| `app.tsx`, `auth.$.tsx`, `app._index.tsx`, `app.restricted-page.tsx` | Yes. `auth.$.tsx` matters most because it has no parent layout. |
| `/api/user*` | No. Auth goes through a service with try/catch JSON. Follow-up. |
| Webhooks | No. They use `authenticate.webhook()`. |

**`app/shopify.server.ts`:** SDK import swap. Removed Remix-only `future` flags. Kept Redis, `useOnlineTokens`, `ApiVersion.January25`, and `future: {}`.

**Webhooks:** The official template uses Prisma (`db.server`). We use Redis via `sessionStorage` from `shopify.server.ts`.

| Webhook | What it does |
|---------|--------------|
| `app/uninstalled` | `findSessionsByShop`, then `deleteSessions` |
| `app/scopes_update` | update `session.scope`, then `storeSession` |

---

## Other changes in this branch

These are not part of the framework migration:

| File | Note |
|------|------|
| `Dockerfile` | local dev image update |
| `shopify.app.toml` | removed; we use per-env `shopify.app.*.toml` files |

---

## Follow-up PRs (out of scope here)

| Item | Notes |
|------|-------|
| Polaris Web Components | Shopify did UI in a separate commit in PR #1 |
| PM2 `server.js` / `ecosystem.config.cjs` | deployment PR |
| API route auth UX | re-throw plus `boundary` alone does not fix `fetch` callers; needs client-side reload |
| `expiringOfflineAccessTokens: true` | not needed for RR7. Required for new public apps from [Apr 1, 2026](https://shopify.dev/changelog/expiring-offline-access-tokens-required-for-public-apps-april-1-2026). Redis ^6 supports refresh tokens. |
| Prettier / `eslint-config-prettier` | in package.json but not wired in `.eslintrc.cjs` |
| Existing lint violations | config is done; fixes can be separate |
| `lang="en"` on `<html>` | small a11y tweak from the official template |

---

## How this compares to Shopify PR #1

We followed the same core steps: RR7 package swap, Shopify SDK, ESLint plugins, `shopify.web.toml`, `AppProvider embedded`, and `boundary.headers` on admin routes.

Intentional differences: Redis instead of Prisma (no `db.server`), Polaris React instead of Web Components, `v3_singleFetch` still off, PM2 files excluded, `useOnlineTokens: true`, and our custom HN/API routes.

---

## Verification

```bash
find app -type f \( -name "*.ts" -o -name "*.tsx" \) -exec grep -H "@remix-run" {} +
npm run typecheck
npm run build
npm run dev
```

No `@remix-run` imports should remain. Typecheck, build, and dev (OAuth, embedded app, webhooks) passed during migration.
