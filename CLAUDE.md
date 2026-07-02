# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

SadakScore — a citizen-powered platform for rating road quality across India
(0–10 scale), tracking road contractor performance. Live at
projects.sreeragsuresh.com.

## Commands

Package manager is **pnpm** (not npm/yarn).

```bash
pnpm dev          # dev server at http://localhost:3000
pnpm build        # production build
pnpm lint         # ESLint (next lint)
pnpm typecheck    # tsc --noEmit
pnpm db:push      # push Prisma schema to DB (wraps dotenv -e .env.local)
pnpm db:studio    # Prisma Studio (wraps dotenv -e .env.local)
```

Quirks:
- Prisma CLI commands need env vars from `.env.local`. Never run bare
  `npx prisma db push` — use the `db:*` scripts, or wrap with
  `dotenv -e .env.local -- prisma <cmd>`.
- `prisma generate` must run after schema changes or a fresh install before
  typecheck/build will pass.
- There is no test suite yet. Verify changes with `pnpm lint && pnpm typecheck`
  and by exercising the affected page/route in `pnpm dev`.

## Architecture

Next.js 14 App Router, TypeScript, Tailwind CSS 3, PostgreSQL via Prisma 7
(`@prisma/adapter-pg` driver adapter), NextAuth v4 with JWT sessions.

- `app/` — pages and API route handlers
- `app/api/*/route.ts` — REST-ish endpoints (ratings, browse, contractors, leaderboard, auth)
- `components/` — `ui/` (badges), `layout/` (header/footer/nav), `forms/`
- `lib/db.ts` — Prisma client singleton (global-cached in dev)
- `lib/auth.ts` — NextAuth config; Google/GitHub providers activate only when
  their env vars are set, credentials provider always available
- `lib/upload.ts` — photo upload pipeline: extract GPS from EXIF (exifr),
  compress with sharp (max 1200px, q80, EXIF stripped), save to `public/uploads/`
- `lib/constants.ts` — STATES / DISTRICTS / ROAD_TYPES canonical lists
- `lib/utils.ts` — score formatting and category helpers
- `prisma/schema.prisma` — single source of truth for models

## Domain rules

- Scores are integers **0–10** (0 = terrible, 10 = excellent).
  Categories: >=7 good, >=4 fair, else poor (`lib/utils.ts`).
- `RoadSection.avgScore` / `totalRatings` are denormalized aggregates —
  any code that creates/deletes ratings must recompute them in the same
  transaction (see `app/api/ratings/route.ts` POST for the pattern).
- Road sections are deduplicated by case-insensitive name match.
- Users have roles: CITIZEN / CONTRACTOR / ADMIN. Role is carried in the JWT
  and session via callbacks in `lib/auth.ts`.
- Contractors can dispute ratings (Dispute model, PENDING/RESOLVED/REJECTED).

## Conventions

- API route handlers: validate input with Zod (`safeParse`, return 422 with
  `issues` on failure), check `getServerSession(authOptions)` for protected
  endpoints (401 on missing), use `db` from `@/lib/db`, call `revalidatePath`
  for affected server-rendered pages.
- Any route handler or server page that reads the DB must export
  `export const dynamic = "force-dynamic"` unless it already uses a dynamic
  API (searchParams, headers) — otherwise Next.js freezes its output at
  build time.
- Location inputs must come from `lib/constants.ts` lists, not free text.
- Styling: Tailwind with the stone palette; score colors via the
  `score-good/fair/poor` theme colors in `tailwind.config.ts`.

## Environment

Copy `.env.example` to `.env.local`. Required: `DATABASE_URL`,
`NEXTAUTH_SECRET`, `NEXTAUTH_URL`. Optional OAuth: `GOOGLE_CLIENT_ID/SECRET`,
`GITHUB_CLIENT_ID/SECRET`.
