# AGENTS.md

Decision support system (SPK) for choosing a coffee shop in Yogyakarta using the **MFEP** method (Multi-Factor Evaluation Process). UI/copy is Indonesian; code identifiers are English.

## Stack

- **Next.js 16.2** — App Router, React Compiler enabled. Route guard uses `proxy.ts` (Next 16 convention, **not** `middleware.ts`).
- **React 19**, TypeScript.
- **Prisma 6 + PostgreSQL** — `DATABASE_URL` (pooled, runtime), `DIRECT_URL` (direct, migrations).
- **Zod 4** validation, **jose** JWT, **bcryptjs** hashing.
- **Bun** runtime/package manager. **Tailwind v4**, **Vitest**.

## Commands

```bash
bun dev                  # dev server
bun run build && bun start
bun run lint             # eslint
bun run test             # vitest run
bun run test:watch
bun run db:seed          # bun prisma/seed.ts
bun run db:reset         # prisma migrate reset --force
bunx prisma migrate dev  # create a new migration
```

## Architecture & boundaries

- `lib/mfep/` — **pure** MFEP engine: no DB, no HTTP. `rankShops` is deterministic (sort shops by `id` for stable tie-breaking). WE = (W/100)·E, ranked by highest Total WE. **Do not** import Prisma/Next here.
- `app/actions/` — Server Actions (`"use server"`). Always check `getSession()` first; redirect to `/login` when null.
- `app/api/` — REST endpoints (Route Handlers): `coffee-shops`, `criteria`, `recommendations`, `openapi`. These are **public/read-only** (no auth) — keep mutations in Server Actions, not here.
- `app/docs/` — Scalar API reference UI, rendered from the OpenAPI 3.1 document in `lib/openapi.ts` (served at `/api/openapi`). Keep `lib/openapi.ts` in sync when API routes change.
- `lib/session.ts` — `server-only`, `session` cookie httpOnly (7 days). `proxy.ts` guards `/admin /dashboard /rekomendasi /riwayat`; `/admin` requires `role === "admin"`.
- `lib/db.ts` — Prisma singleton. Use it; do not call `new PrismaClient()` elsewhere.
- `lib/datetime.ts` — `formatWIB` renders timestamps in WIB (UTC+7); the server runs in UTC, so format dates through this.
- Path alias `@/` → root.

## Conventions

- **Validate all input** via Zod in `lib/validation.ts`. Categorical enums use Indonesian values: noise `Rendah|Sedang|Tinggi`, comfort `Kurang|Cukup|Nyaman`, access `Sulit|Sedang|Mudah`.
- Criteria weights (C1..C7) are integers and **must sum to exactly 100** (`validateWeights` / `weightsSchema`).
- UI follows `brand.md`: Stark Minimal, one accent `--color-coffee`, borders not shadows, mono + `tabular-nums` for numbers. **No** `#000` and no second accent.
- Use the component classes from `globals.css` (`.panel .btn-primary .input .badge .eyebrow`, etc.).

## Testing

Vitest. Non-trivial logic must have tests; see `lib/mfep/engine.test.ts`. Run `bun run test` before finishing.

## Don'ts

- Don't bypass Zod or the auth check in Server Actions.
- Don't put DB/HTTP into `lib/mfep`.
- Don't rename `proxy.ts` to `middleware.ts`.
- Don't let `lib/openapi.ts` drift from the actual `app/api/` routes.
- Don't add a dependency for something a few lines of code can solve.
