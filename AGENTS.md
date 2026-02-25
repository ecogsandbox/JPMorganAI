# AGENTS.md

## Cursor Cloud specific instructions

### Overview

World Monitor is a real-time global intelligence dashboard (TypeScript + Vite). It has no local database — all API keys are optional and features degrade gracefully without them.

### Services

| Service | Command | Port | Notes |
|---|---|---|---|
| Vite dev server | `npm run dev` | 3000 | Main development entry point. Use `VITE_E2E=1` to suppress auto-open. |

### Lint / Type-check / Test

Standard commands are in `package.json` scripts:

- **Type-check:** `npm run typecheck`
- **Markdown lint:** `npm run lint:md`
- **Unit tests:** `npm run test:data` (Node.js test runner, 92 tests)
- **Sidecar tests:** `npm run test:sidecar` (52 tests)
- **E2E tests:** `npm run test:e2e` (Playwright — requires `npx playwright install chromium` first)

The pre-push hook (`.husky/pre-push`) runs `typecheck`, `build:full`, and `version:check`.

### Non-obvious caveats

- The Vite dev server includes built-in plugins that emulate all Vercel edge functions locally (sebuf API gateway, RSS proxy, Polymarket, YouTube Live), so no separate backend process is needed.
- Playwright E2E tests use `--host 127.0.0.1 --port 4173` with `VITE_E2E=1` (configured in `playwright.config.ts`). They start their own dev server automatically.
- The `server/` directory contains sebuf RPC handlers loaded by the Vite plugin at dev time — changes to these files invalidate the cached router via HMR.
- Proto code generation (`make generate`) requires Go and buf CLI. Only needed when modifying `.proto` files in `proto/`.
- Desktop builds (Tauri) require Rust toolchain — not needed for web development.
- All environment variables in `.env.example` are optional. Copy to `.env.local` to enable specific features.
