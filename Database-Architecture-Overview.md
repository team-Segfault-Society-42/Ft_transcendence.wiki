# Database Architecture Overview

## Purpose

This page explains how the database layer is organized after the persistence branch that adds match storage.

It focuses on the real target architecture described by the branch, not on the older user-only schema.

## Scope

This document describes the **runtime and persistence architecture** of the database layer.
For schema and model definitions, see:
→ Database Architecture

---

## Main Stack

The project currently uses:

* PostgreSQL as the database
* Prisma as the ORM / query layer
* NestJS services as the application boundary
* Docker secrets and init scripts for DB bootstrapping

---

## High-Level Data Flow

```mermaid
flowchart TD
    A[Browser / Frontend]
    B[NestJS Controllers / Gateway]
    C[AuthService / UsersService]
    D[GameService activeGame Map]
    E[MatchesService]
    F[PrismaService]
    G[PostgreSQL]

    A --> B
    B --> C --> F --> G
    B --> D
    D -->|"finished match only"| E -->|"Prisma transaction"| F --> G
```

---

## The Two Data Lifecycles

### Direct persistent lifecycle

This is already straightforward:

* auth writes `User`
* auth reads `User`
* profile reads `User`
* profile updates `User`

This path goes directly through Prisma into Postgres.

### Live game then persist lifecycle

This is now the more interesting path:

1. `GameService` owns the live runtime game in memory.
2. The game plays in the `activeGame` map.
3. When the match reaches a terminal state, `GameService` calls `saveGameToDB(...)`.
4. `MatchesService` persists the result in a Prisma transaction.

That means the project now has a real write-side bridge from gameplay to persistence.

---

## Main Ownership Model

### Postgres

Postgres is now the durable storage layer for:

* users
* stats
* XP
* finished games
* move history

### Prisma

Prisma is the typed access layer between NestJS and Postgres.

It is responsible for:

* model access
* transactions
* row creation and updates
* relation writes

### GameService

`GameService` is still the runtime orchestrator.

It decides:

* who can play
* when a game ends
* when a finished game should be persisted

### MatchesService

`MatchesService` is the new persistence bridge for finished games.

It is responsible for:

* creating the persisted `Game` row
* creating all persisted `Move` rows
* updating user wins, losses, draws, and XP
* keeping that whole write sequence transactional

---

## Important Architectural Truth

The database layer is no longer only about users.

But it is also not fully database-driven yet.

The current architecture is:

* runtime source of truth during the match = in-memory `activeGame`
* durable source of truth after successful terminal-state save = Postgres

That is the key boundary to understand before changing anything.

---

## Current Strengths

The persistence branch improves the architecture in meaningful ways:

* the game finally has durable finished-match storage
* full move history is stored
* stats and XP are updated transactionally
* the persistence bridge is centralized instead of spread everywhere

---

## Current Structural Limits

Even after this branch, some limits remain:

* active live matches are still not DB-backed
* the current history endpoint is still tied to runtime memory
* the runtime room UUID is still separate from the persisted DB game id
* there is still no broader read-side history/query layer

---

## Final Note

If you remember only one thing from this page, remember this:

the project now has real finished-match persistence, but live gameplay is still runtime-first.
