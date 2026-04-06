# Database Current State, Gaps, and Roadmap

## Purpose

This page gives an honest status of the database layer after the match persistence branch.

It is meant for teammates who need to know:

* what already works
* what is only partial
* what is still missing
* what should probably happen next

---

## What Already Works

### Postgres integration

The project already has:

* a real Postgres container
* a dedicated backend DB user
* Docker secret-based credentials
* DB healthchecks
* backend startup ordered after DB readiness

### Prisma integration

The project already has:

* a Prisma schema with three models
* generated Prisma client usage
* a NestJS `PrismaService`
* runtime transactions through Prisma

### Real user persistence

The database already supports:

* user registration
* user lookup by email or id
* profile update
* unique email enforcement
* unique username enforcement

### Finished match persistence

The persistence branch now adds:

* finished `Game` row creation
* full `Move` history persistence
* transactional user outcome updates
* transactional XP updates

This is the biggest new capability in the DB layer.

---

## What Is Partial

### Persistence is write-side stronger than read-side

The branch adds a real DB write path for finished matches.

But the project still does not yet have a clean DB-backed read layer for:

* profile match history
* global match listing
* leaderboard views
* queryable move history by persisted match id

### Live game remains runtime-first

The match is still played from the in-memory game engine first.

Only terminal states are persisted.

### Schema management is still lightweight

The project still uses `prisma db push`, not migrations.

That is workable now, but still partial from a long-term database process perspective.

### Progression system is only XP-based

The branch kept `xp` and removed `level`.

So progression exists, but only in its simpler stored form.

---

## What Is Still Missing

These database features still do not exist yet:

* persisted mapping between runtime room id and DB match id
* DB-backed match history endpoints
* user-centric history queries
* leaderboard queries
* second-game persistence model
* friendship persistence
* chat/message persistence
* tournament persistence
* migration history

---

## Important Current Risks

### Finished match writes do not complete the product by themselves

Persisting data is only one side of the problem.
The current read-side experience is still incomplete.

### Runtime room id and DB match id are disconnected

That makes later querying and linking harder unless a mapping strategy is added.

### Persistence still depends on player profiles being present

If the runtime match does not have both real player profiles attached, the write is skipped.

### Schema naming still needs cleanup

The current relation field `wonGamees` is a real naming smell that should be normalized later.

### `.env.example` on that branch still needs cleanup

The branch history shows environment-template churn around `DATABASE_URL`.
That is not the core persistence design, but it is still worth resolving cleanly before merge.

---

## Practical Roadmap

If the goal is to strengthen the DB layer safely, this is a sensible order:

1. Add a persisted mapping strategy between runtime room ids and DB matches.

2. Add a read-side service for persisted matches and moves.

3. Expose DB-backed history for profiles and future game pages.

4. Clean schema naming and add any useful indexes or constraints.

5. Decide whether to move from `db push` to migration-based schema management.

6. Only after that, extend to larger product domains:
   second game, leaderboards, social features, tournaments.

---

## Best Next Improvement

The best next improvement is probably not another write feature.

It is a read-side feature:

* query persisted games
* query moves
* query per-user history
* expose that data safely to frontend pages

That is what turns “we save finished matches” into a real user-facing product capability.

---

## Project Reality Check

The database layer is now meaningfully stronger than before:

* users are persisted
* finished matches are persisted
* move history is persisted
* stats and XP are updated transactionally

The main missing step now is to make that stored data queryable and useful to the rest of the app.
