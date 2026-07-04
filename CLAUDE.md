# CLAUDE.md

Guidance for AI assistants working in this repository. Keep this file in sync when the
architecture, conventions, or workflows below change.

## What this is

**Brighte Eats** collects customer expressions of interest for food services (`delivery`,
`pick-up`, `payment` — extensible at runtime) and shows leads in an admin dashboard.

- **Backend** (`server/`): TypeScript + Apollo Server (standalone) + Prisma + PostgreSQL.
  A GraphQL API — `register` mutation, `leads`/`lead`/`services` queries, plus admin
  mutations for the service catalog and lead-interest editing.
- **Frontend** (`web/`): React 18 + Vite + Apollo Client + React Router + Tailwind. Runs
  against the **real** API (no mock backend).

`README.md` is the canonical narrative doc — it explains design rationale, trade-offs, and
stretch goals in depth. Read it when you need the "why". This file covers the "how to work
here".

## Repository layout

Root is an **npm workspaces** monorepo (`server`, `web`). Node **20** (pinned in `.nvmrc`).

```
server/
  prisma/
    schema.prisma            # Lead, Service, LeadService, ServiceInterestChange
    migrations/              # Prisma migrations (do not hand-edit applied ones)
    seed.ts                  # seeds the three base service types
  src/
    index.ts                 # Apollo standalone bootstrap + context wiring
    schema.ts                # GraphQL SDL (typeDefs) — single source of truth for the API
    resolvers.ts             # all resolvers + exported registerLead/setLeadServices logic
    validation.ts            # zod schema for register input (server-authoritative)
    auth.ts                  # isAdminToken (timing-safe) + requireAdmin guard
    context.ts               # Context type + buildContext (prisma, ip, isAdmin, loaders)
    loaders.ts               # DataLoader batching services-by-lead (avoids N+1)
    rateLimit.ts             # in-memory fixed-window rate limiter
    prisma.ts                # shared PrismaClient singleton
    __tests__/               # Vitest integration tests (real DB) + testDb.ts helpers
  docker/initdb/             # auto-creates the test DB on fresh docker volume
web/
  src/
    main.tsx                 # ApolloProvider + BrowserRouter root
    App.tsx                  # routes: /register (public), /admin*, /admin/services
    apollo.ts                # Apollo Client + auth link (reads adminToken from localStorage)
    graphql.ts               # hand-written gql operations + TS interfaces (kept in sync)
    validation.ts            # zod form schema mirroring the server
    components/              # RegistrationForm, LeadsDashboard, LeadDetail, AdminGate, ServiceManager
    __tests__/               # Vitest + Testing Library component tests
docker-compose.yml           # Postgres 16
.env.example                 # copy to server/.env
```

## Commands

Run from the repo root unless noted. Root scripts delegate to workspaces.

```bash
npm install            # installs both workspaces
npm run db:up          # docker compose up -d (Postgres on :5432)
npm run db:migrate     # prisma migrate dev (server workspace)
npm run db:seed        # seed the three service types
npm run dev            # server (:4000) + web (Vite) concurrently
npm test               # server (Vitest, real DB) + web (Vitest + Testing Library)
```

Workspace-scoped commands:

```bash
npm --workspace server run <dev|build|migrate|migrate:deploy|generate|seed|test>
npm --workspace web    run <dev|build|preview|test>
```

**Prisma workflow:** edit `server/prisma/schema.prisma`, then
`npm --workspace server run migrate` to create a migration + regenerate the client. After
pulling migrations, run `migrate` (or `migrate:deploy` for a non-dev DB) then `generate`.

## Environment

Copy `.env.example` to **`server/.env`** (Prisma and the server read from `server/`):

- `DATABASE_URL` — dev DB (`brighte_eats`).
- `TEST_DATABASE_URL` — separate DB (`brighte_eats_test`); tests never touch dev data.
- `PORT` — server port (default 4000).
- `ADMIN_TOKEN` — shared bearer secret for admin queries/mutations (default `dev-admin-token`).
- `RATE_LIMIT_MAX` / `RATE_LIMIT_WINDOW_MS` — register rate limiter.

Frontend env goes in **`web/.env`**: `VITE_GRAPHQL_URL` (defaults to `http://localhost:4000/`).

## Data model (Prisma)

- **`Lead`** — one per email (`email @unique` → idempotency). Has `services` (join) and
  `changes` (audit).
- **`Service`** — reference table of service types. `code @unique` is the stable identifier;
  `active` toggles visibility. **Adding a service is a data insert, not a migration.**
- **`LeadService`** — join table, composite PK `(leadId, serviceId)`.
- **`ServiceInterestChange`** — append-only audit log. Stores `serviceCode` as a **snapshot**
  (survives service deletion), `action` (`ADDED`/`REMOVED`), `source`
  (`registration`/`admin_edit`).

## Key conventions

**GraphQL / server**
- `server/src/schema.ts` (SDL) is the single source of truth for the API shape. The
  frontend's `web/src/graphql.ts` operations + interfaces are **hand-written** and must be
  kept in sync manually — there is no codegen.
- Errors are thrown as `GraphQLError` with a typed `extensions.code`
  (`BAD_USER_INPUT`, `EMAIL_TAKEN`, `CODE_TAKEN`, `NOT_FOUND`, `UNAUTHENTICATED`,
  `TOO_MANY_REQUESTS`, `SERVICE_UNAVAILABLE`). Reuse these codes; the frontend and tests
  branch on them.
- **Never trust client input.** All mutations validate with **zod** server-side; the client
  validation is convenience only. Service codes are always checked for existence in the DB.
- **Admin boundary is server-side.** Any resolver exposing PII or catalog writes calls
  `requireAdmin(ctx)` first (`leads`, `lead`, `allServices`, `Lead.history`,
  `setLeadServices`, `createService`, `updateService`, `setServiceActive`). `register`,
  `services` are public. Token comparison is timing-safe (`auth.ts`).
- **Multi-row writes use transactions.** `registerLead` logs audit rows atomically with the
  lead; `setLeadServices` runs the read-diff-write under a **Serializable** transaction so
  concurrent edits can't compute a stale diff.
- **N+1 is handled by DataLoader** (`loaders.ts`); `Lead.services` resolves through the
  per-request loader. Preserve this when adding list resolvers.
- Business logic (`registerLead`, `setLeadServices`) is exported decoupled from GraphQL args
  so it can be unit-tested directly against a `PrismaClient`.
- ESM everywhere: `"type": "module"`, and **relative imports use `.js` specifiers**
  (e.g. `import { prisma } from "./prisma.js"`) even though the source is `.ts`.

**Frontend**
- Admin token is stored in `localStorage` (`adminToken`) and attached via the Apollo auth
  link. `AdminGate` gates `/admin*` routes; "log out" clears the token and Apollo cache.
- The registration form reads the live `services` query, so newly added/retired service
  types reflect immediately without a deploy.
- Tailwind utility classes for styling; no component library.

## Testing

- **Server tests are integration tests against a real Postgres** (`brighte_eats_test`), not
  mocks. They run serially (`fileParallelism: false`) and share one DB; use `resetDb()` /
  `seedServices()` from `__tests__/testDb.ts` in setup. The client points at
  `TEST_DATABASE_URL`. `vitest.setup.ts` loads `dotenv/config`.
- First-time test DB setup:
  ```bash
  DATABASE_URL="postgresql://brighte:brighte@localhost:5432/brighte_eats_test?schema=public" \
    npm --workspace server run migrate:deploy
  ```
  (The DB itself is auto-created on a fresh docker volume via `server/docker/initdb`; if the
  volume predates that, create `brighte_eats_test` manually — see README.)
- **Web tests** use Vitest + Testing Library (jsdom); global test APIs enabled.
- When you change a resolver, add/adjust a test in `server/src/__tests__/`. When you change a
  component or its GraphQL contract, update `web/src/__tests__/`. Run `npm test` before
  committing.

## Git workflow

- Work on the designated feature branch; create it locally if absent. Commit with clear
  messages and push with `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.
- Do not hand-edit already-applied Prisma migrations; create a new migration instead.

## Gotchas

- Prisma/server read `.env` from **`server/`**, not repo root — put backend env there.
- Rate limiter and `services` cache are **in-memory / per-process** — correct only for a
  single instance.
- Pagination is **offset-based** (`leads` query), capped at 100 per page.
- No GraphQL codegen — keep `web/src/graphql.ts` types aligned with `server/src/schema.ts` by
  hand.
- Run production with `NODE_ENV=production` so Apollo omits stack traces from error responses.
