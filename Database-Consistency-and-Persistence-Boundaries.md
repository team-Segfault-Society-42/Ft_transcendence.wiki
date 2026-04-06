# Database Consistency and Persistence Boundaries

## Purpose

This page explains what is durable now, what is still temporary, and where the current persistence bridge really starts and stops.

This is the most important page if you want to understand how the new match persistence actually behaves.

---

## The Core Boundary

Today:

* `User` data is durable in Postgres
* finished games are durable in Postgres
* finished move history is durable in Postgres
* active live game state is still ephemeral in backend memory

This is a much stronger persistence model than before, but it is still not fully DB-driven.

---

## Current Persistence Map

```mermaid
flowchart TD
    A[Auth register/login]
    B[Profile read/update]
    C[Live game create/join/play]
    D[Finished terminal state]
    E[MatchesService transaction]
    F[Postgres]
    G[In-memory GameService Map]

    A --> F
    B --> F
    C --> G
    G --> D --> E --> F
```

---

## What Is Durable Today

If the backend restarts, this data survives:

* users
* emails
* hashed passwords
* usernames
* bios
* avatars
* wins
* losses
* draws
* XP
* finished persisted game rows
* finished persisted move rows

---

## What Is Not Durable Yet

If the backend restarts, this data is still lost:

* active matches that did not finish yet
* room membership
* player socket ownership
* current in-progress board state
* replay votes
* live room UUID as an external persisted key

This is because the runtime source of truth during play is still `GameService`'s in-memory `Map<string, GameState>`.

---

## How the New Persistence Bridge Works

The bridge now happens inside `GameService`.

When a terminal state occurs:

* normal finished play
* timeout
* forfeit on disconnect

`GameService` calls `saveGameToDB(...)`.

That method:

* requires both `playerProfiles.X` and `playerProfiles.O`
* extracts player ids
* extracts final scores
* computes `winnerId`
* sends result + move history to `MatchesService.recordMatch(...)`

---

## What `MatchesService` Guarantees

`MatchesService` now uses a Prisma transaction.

Inside that transaction it:

1. creates the persisted `Game`
2. persists all moves with `createMany`
3. updates both users' stats and XP

This gives the project a real multi-write consistency boundary for finished matches.

---

## How Move History Is Persisted

The move history persistence uses:

* `position`
* `moveOrder`
* derived `playerId`

The branch derives `playerId` from move order parity:

* even move index -> player 1
* odd move index -> player 2

That means the persistence logic currently assumes:

* move history is ordered correctly
* turn alternation is reliable
* player 1 always corresponds to the first move

That assumption matches the game flow, but it is still an important implementation detail to know.

---

## Stats Consistency Is Stronger Now

This is a real improvement compared to the previous state.

The schema fields:

* `wins`
* `losses`
* `draws`
* `xp`

are now updated as part of the finished-match transaction.

Current XP rules in the branch are:

* win: `+20 XP`
* loss: `+5 XP`
* draw: `+10 XP`

---

## Important Current Limits

### Read side is still incomplete

The existing `getFinishedGamesHistory(gameId)` path is still tied to the runtime in-memory game, not the persisted Prisma `Game` rows.

So the project has a write-side persistence bridge, but not yet a full DB-backed read-side history flow.

### Runtime id and DB id are still different

The live room `gameId` is a string UUID-like identifier.
The persisted Prisma `Game.id` is an integer primary key.

There is currently no persisted mapping between those two ids.

### Persistence depends on real player profiles

If both player profiles are not available, `saveGameToDB(...)` returns early and the match is not written.

### No visible idempotency guard exists yet

There is no obvious persisted deduplication key for the runtime match.

So if a finished match were saved twice by mistake, the current schema does not obviously prevent duplicate stored matches.

---

## There Is Still No Migration History

The project still uses `prisma db push`, not Prisma migrations.

So schema consistency is now better at runtime, but still lightweight in schema-process discipline.

---

## Current Safe Mental Model

Use this mental model:

* in-progress game = memory-first
* finished match = transactionally persisted
* current history endpoint = still not the same thing as DB-backed match history

This is the safest way to think about the code after the persistence branch.
