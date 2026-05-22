## Summary

Migrates the boilerplate from **Remix 2.17** to **React Router 7.15.1** and swaps `@shopify/shopify-app-remix` for `@shopify/shopify-app-react-router`.

This is primarily a **mechanical migration** - same loaders/actions/routing model, mostly package and import renames. **HN privileges, Redis sessions, and route business logic are unchanged.**

Modeled on Shopify's official template and [PR #1](https://github.com/Shopify/shopify-app-template-react-router/pull/1).

## What changed

- **Framework:** `@remix-run/*` → `react-router` + `@react-router/*` (pinned at `7.15.1`)
- **Shopify SDK:** `@shopify/shopify-app-remix` → `@shopify/shopify-app-react-router`
- **Build/dev:** `remix vite:build` → `react-router build`; `shopify.web.toml` → `react-router dev`
- **Config:** `vite.config.ts`, `tsconfig.json`, `.eslintrc.cjs`, new `react-router.config.ts`
- **SSR entry:** `RemixServer` → `ServerRouter` in `app/entry.server.tsx`
- **App layout:** `AppProvider isEmbeddedApp` → `AppProvider embedded`
- **Routes (13 files):** import path updates only - no loader/action logic changes

## What did NOT change

- HN privilege layer (GraphQL, polling, encryption, `withPrivilege`)
- Redis session storage
- Polaris React UI
- `auth.js` local OAuth proxy
- Multi-site `shopify.app.*.toml` setup

## Out of scope (follow-up PRs)

- PM2 deployment files (`server.js`, `ecosystem.config.cjs`) - removed from this PR; `pm2` package/scripts kept for later
- Polaris Web Components
- `future.expiringOfflineAccessTokens: true` (optional Shopify flag)
- `Dockerfile` change (company local-dev image - not part of framework migration)

## Review guide

Full file-by-file audit: **[MIGRATION.md](./MIGRATION.md)**

## References

- [Shopify/shopify-app-template-react-router](https://github.com/Shopify/shopify-app-template-react-router)
- [Upgrading from Remix wiki](https://github.com/Shopify/shopify-app-template-react-router/wiki/Upgrading-from-Remix)

## Test plan

- [x] `npm run typecheck`
- [x] `npm run build`
- [x] `npm run dev` - app loads in Shopify admin iframe
- [x] OAuth install / re-auth works
- [x] Privileged routes (`/app/restricted-page`) behave as before
- [x] Webhooks (`app/uninstalled`, `app/scopes_update`) still receive events
- [x] No remaining `@remix-run` imports in `app/`