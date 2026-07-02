---
name: db-schema-change
description: Workflow for changing the Prisma schema (adding/modifying models, fields, enums). Use whenever editing prisma/schema.prisma or when a feature needs a database change.
---

# Database schema changes

Follow these steps in order whenever `prisma/schema.prisma` changes:

1. **Edit the schema** in `prisma/schema.prisma`. Keep the existing section
   layout: NextAuth models at the top, app models below.

2. **Regenerate the client** so TypeScript sees the new types:
   ```bash
   pnpm prisma generate
   ```

3. **Push to the database** (never run bare `prisma db push` — env vars live
   in `.env.local`):
   ```bash
   pnpm db:push
   ```
   Skip this step in CI/cloud environments without a database; note it in the
   final summary so the user runs it locally.

4. **Update everything downstream of the schema:**
   - Zod schemas in the affected `app/api/*/route.ts` handlers
   - TypeScript interfaces in client pages that mirror API responses
     (e.g. `app/browse/page.tsx`, `app/leaderboard/page.tsx` define their own
     response interfaces — they are not generated)
   - If the change touches `Rating` or `RoadSection`: the denormalized
     aggregates `RoadSection.avgScore` / `totalRatings` are recomputed inside
     the transaction in `app/api/ratings/route.ts` — keep that consistent.

5. **Verify:** `pnpm typecheck && pnpm lint`.

## Notes

- This project uses `prisma db push` (no migration files). Destructive schema
  changes will prompt for data loss — flag this to the user instead of forcing.
- The Prisma client is instantiated through `@prisma/adapter-pg` in
  `lib/db.ts`; datasource URL comes from `prisma.config.ts` via
  `env("DATABASE_URL")`.
