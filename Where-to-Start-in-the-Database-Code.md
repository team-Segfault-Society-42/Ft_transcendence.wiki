# Where to Start in the Database Code

## Purpose

This page answers the practical question:

**"If I want to work on the database or persistence layer, which files should I open first?"**

This is the shortcut between:

* "I know what persistence feature we need"
* "I know where to start reading and editing"

---

## 1. Core Prisma and Connection Setup

### Open these files first

* `backend/prisma/schema.prisma`
* `backend/prisma.config.ts`
* `backend/src/prisma/prisma.service.ts`
* `backend/src/prisma/prisma.module.ts`

### Why these matter

This is the core of the persistence layer:

* schema definition
* datasource configuration
* runtime Prisma setup
* NestJS module exposure

---

## 2. Postgres Bootstrap and Permissions

### Open these files first

* `compose.yaml`
* `compose.dev.yaml`
* `database/init.sh`
* `backend/Dockerfile`
* `.env.example`

### Why these matter

This is where the database gets:

* started
* granted privileges
* connected through `DATABASE_URL`
* synchronized with Prisma on backend startup

---

## 3. User Persistence and Progression

### Open these files first

* `backend/src/auth/auth.service.ts`
* `backend/src/users/users.service.ts`
* `backend/src/auth/dto/register.dto.ts`
* `backend/src/users/dto/update-user.dto.ts`
* `backend/prisma/schema.prisma`

### Why these matter

This is where current persistent user logic lives:

* user creation
* user lookup
* profile update
* uniqueness conflict handling
* user stats and XP fields at the schema level

---

## 4. Finished Match Persistence

### Open these files first

* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/matches.service.ts`
* `backend/src/modules/game/dto/game-result.dto.ts`
* `backend/src/modules/game/game.module.ts`
* `backend/prisma/schema.prisma`

### Why these matter

This is the new write-side persistence bridge:

* `GameService` decides when a match should be saved
* `MatchesService` writes the DB rows transactionally
* `GameResultDto` defines the payload shape
* the Prisma schema defines `Game` and `Move`

---

## 5. Gateway-to-Persistence Flow

### Open these files first

* `backend/src/modules/game/game.gateway.ts`
* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/matches.service.ts`

### Why these matter

This is where the runtime game flow now becomes async because of DB writes.

If you want to understand:

* why handlers became async
* when DB writes are awaited
* how disconnects can trigger persistence

start here.

---

## 6. Best Entry Path by Task

### If you want to add or change a Prisma model

Open in this order:

1. `schema.prisma`
2. `prisma.config.ts`
3. the service that owns writes and reads
4. Docker/bootstrap files if the schema lifecycle needs changes

### If you want to improve match persistence

Open in this order:

1. `game.service.ts`
2. `matches.service.ts`
3. `game-result.dto.ts`
4. `schema.prisma`

### If you want to add DB-backed history queries

Open in this order:

1. `matches.service.ts`
2. `game.controller.ts`
3. `schema.prisma`
4. frontend consumers later

### If you want to improve startup and DB config

Open in this order:

1. `.env.example`
2. `database/init.sh`
3. `compose.yaml`
4. `backend/Dockerfile`
5. `prisma.service.ts`

---

## What Not to Assume

Before editing, do not assume that:

* the runtime room `gameId` is the same as Prisma `Game.id`
* all finished-match reads already come from the database
* active matches are already DB-backed
* the schema naming is already clean
* level still exists in the user model

Those assumptions will send you to the wrong files.

---

## Final Note

If you are completely new to the DB layer after this branch, the fastest safe reading path is:

1. `schema.prisma`
2. `prisma.service.ts`
3. `matches.service.ts`
4. `game.service.ts`
5. `auth.service.ts`
6. `users.service.ts`
7. `database/init.sh`

After that, the current persistence model becomes very clear.
