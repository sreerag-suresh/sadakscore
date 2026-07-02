---
name: new-api-route
description: Pattern for adding a new API route handler under app/api/. Use when creating or substantially modifying an endpoint so it stays consistent with the existing routes.
---

# New API route pattern

All handlers live in `app/api/<name>/route.ts` and follow this shape
(reference implementation: `app/api/ratings/route.ts`):

1. **Force dynamic rendering** for any handler that reads the DB and doesn't
   already use a dynamic API (searchParams, headers):
   ```ts
   export const dynamic = "force-dynamic";
   ```
   Without this, Next.js freezes the response at build time.

2. **Validate input with Zod** — define a `bodySchema` at module scope, use
   `safeParse`, and return 422 with the issues on failure:
   ```ts
   if (!parsed.success) {
     return NextResponse.json(
       { error: "Validation failed", issues: parsed.error.issues },
       { status: 422 }
     );
   }
   ```
   Malformed JSON/form data returns 400 with `{ error: "..." }`.

3. **Auth for protected endpoints** — check the session first and return 401:
   ```ts
   const session = await getServerSession(authOptions);
   if (!session?.user) {
     return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
   }
   const userId = (session.user as { id: string }).id;
   ```

4. **Database access** via `db` from `@/lib/db`. Multi-write operations that
   must stay consistent (e.g. anything touching `RoadSection.avgScore` /
   `totalRatings`) go in a `db.$transaction`.

5. **Cache invalidation** — after writes, call `revalidatePath()` for every
   server-rendered page whose data changed (`/browse`, `/browse/[id]`,
   `/leaderboard`).

6. **Responses** — return the created/fetched entity as JSON; 201 for
   creations. Location values (state/district/roadType) must validate against
   the canonical lists in `lib/constants.ts`.
