# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Commands

```bash
bun dev                    # Start Next.js dev server (http://localhost:3000)
bun run build && bun start # Production build and start
bun run lint               # Run eslint
bun run test               # Run Vitest once
bun run test:watch         # Watch mode for tests
bun run db:seed            # Run prisma/seed.ts
bun run db:reset           # Drop and recreate DB (force)
bunx prisma migrate dev    # Create new migration after schema changes
```

## Project Overview

**spk/coffee** — a decision support system (MFEP method) for ranking coffee shops in Yogyakarta. **Read AGENTS.md** for architecture rules, conventions, and detailed guidance on boundaries between MFEP logic, Server Actions, and API routes.

Stack: Next.js 16.2 (App Router), React 19, Prisma 6 + PostgreSQL, Zod validation, Jose JWT, Tailwind v4, Vitest. Runtime: **Bun**. Database URLs: `DATABASE_URL` (pooled) for runtime, `DIRECT_URL` (direct) for migrations.

## Architecture

- **`lib/mfep/`** — Pure MFEP ranking engine (no DB, no HTTP). `rankShops` deterministic, stable tie-breaking by `id`. Do NOT import Prisma/Next here.
- **`app/actions/`** — Server Actions (`"use server"`). Always validate session with `getSession()`, redirect to `/login` if null.
- **`app/api/`** — Public REST endpoints (Route Handlers): `coffee-shops`, `criteria`, `recommendations`, `openapi`. Read-only; mutations go in Server Actions only.
- **`app/docs/`** — Scalar UI for OpenAPI docs, rendered from `lib/openapi.ts`. Keep `lib/openapi.ts` in sync with actual API routes.
- **`lib/session.ts`** — Session management: httpOnly cookie (7 days). Guards at `proxy.ts` (Next 16 convention, not `middleware.ts`) for `/admin /dashboard /rekomendasi /riwayat`. Admin route requires `role === "admin"`.
- **`lib/db.ts`** — Prisma singleton; use it everywhere.
- **`lib/datetime.ts`** — `formatWIB` renders timestamps in UTC+7 (WIB).
- Path alias: `@/` → repository root.

## Key Conventions

- **Input validation**: All user input validated via Zod schemas in `lib/validation.ts`. Categorical enums use Indonesian: noise `Rendah|Sedang|Tinggi`, comfort `Kurang|Cukup|Nyaman`, access `Sulit|Sedang|Mudah`.
- **Weights constraint**: Criteria weights (C1..C7) are integers; **must sum to exactly 100**. Use `validateWeights` / `weightsSchema`.
- **Styling**: Follow `brand.md` (Stark Minimal, one accent `--color-coffee`, borders not shadows). Use component classes from `globals.css`: `.panel .btn-primary .btn-ghost .input .label .badge .eyebrow .navlink`.
- **Typography**: Geist sans (headings tight tracking), Geist Mono for numbers/codes/labels (always `tabular-nums`). No pure `#000`, no second accent.
- **Testing**: Vitest. Non-trivial logic requires tests; see `lib/mfep/engine.test.ts`. Run `bun run test` before finishing.

## Don'ts (from AGENTS.md)

- Don't bypass Zod or auth checks in Server Actions.
- Don't put DB/HTTP into `lib/mfep/`.
- Don't rename `proxy.ts` to `middleware.ts`.
- Don't let `lib/openapi.ts` drift from `app/api/` routes.
- Don't add a dependency for what a few lines solve.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
