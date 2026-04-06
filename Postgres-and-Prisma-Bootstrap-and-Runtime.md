# Postgres and Prisma Bootstrap and Runtime

## Purpose

This page explains how the database starts, how access is granted, how Prisma connects, and how the new finished-match persistence path runs at runtime.

This is the page to read before changing infra or persistence execution flow.

---

## Docker-Level Setup

The database service is defined in Docker Compose.

At a high level:

* Postgres runs in the `server-side` Docker network
* the backend also joins `server-side`
* the backend waits for the database healthcheck
* Docker secrets are used for credentials

---

## Startup Flow

```mermaid
flowchart TD
    A[Docker starts db]
    B[Postgres container boots]
    C[database/init.sh runs]
    D[backend DB user created and granted privileges]
    E[db healthcheck becomes healthy]
    F[Docker starts backend]
    G[backend runs prisma db push]
    H[NestJS starts]
    I[PrismaService connects with DATABASE_URL]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

---

## What `database/init.sh` Does

The init script currently:

* reads the backend password from a Docker secret
* creates the backend database user
* grants privileges on the application database
* grants schema usage and create permissions
* grants privileges on existing tables, sequences, and functions
* sets default privileges for future objects

This matters because Prisma needs the backend DB user to create and modify schema objects.

---

## How Prisma Is Configured

Prisma is configured through:

* `backend/prisma/schema.prisma`
* `backend/prisma.config.ts`
* `DATABASE_URL`

The datasource is PostgreSQL, and the runtime URL comes from the environment.

---

## How Prisma Connects in NestJS

`PrismaService`:

* extends `PrismaClient`
* creates a `pg` `Pool`
* wraps that pool with `PrismaPg`
* passes the adapter into `PrismaClient`
* connects on module init
* disconnects and closes the pool on module destroy

This means the project is already using Prisma with the Postgres adapter instead of the most minimal default setup.

---

## Important Current Schema Application Choice

The backend Dockerfile still starts with:

* `npx prisma db push`
* then NestJS startup

That means:

* the schema is pushed directly to the database
* there is still no Prisma migrations history directory

This is still a fast-iteration setup, not a migration-disciplined workflow.

---

## Runtime Write Path for Finished Matches

The new runtime persistence flow looks like this:

```mermaid
flowchart TD
    A[GameGateway async handler]
    B[GameService]
    C[saveGameToDB]
    D[MatchesService.recordMatch]
    E[Prisma transaction]
    F[Create Game row]
    G[Create Move rows]
    H[Update User stats and XP]

    A --> B --> C --> D --> E
    E --> F
    E --> G
    E --> H
```

This runtime path now exists for:

* finished games after normal play
* timeout finishes
* forfeit finishes on disconnect

---

## Why Gateway Handlers Became Async

The persistence branch makes some gateway handlers async because `GameService` now performs awaited DB writes in some terminal-state paths.

In practice, this affects:

* disconnect handling
* play move handling

This is a direct consequence of connecting the game engine to the persistence layer.

---

## What `MatchesService` Does Transactionally

Inside a Prisma transaction, `MatchesService` now:

1. creates the persisted `Game`
2. creates all persisted `Move` rows
3. updates both involved users

User updates now include:

* win/loss/draw counters
* XP increments

This is the strongest new consistency improvement in the branch.

---

## Current Secrets and Credentials Model

The repository currently uses Docker secrets for:

* Postgres root password
* backend DB user password
* JWT secret

This is still a good separation for the current project scope.

---

## Final Note

The current runtime setup is now stronger than before:

* Postgres is bootstrapped explicitly
* Prisma is connected properly
* finished games are written transactionally
* schema evolution is still in the `db push` phase, not the migration phase
