# Database Architecture Overview

## TL;DR

- PostgreSQL stores users, OAuth links, finished games, moves, achievements, and friendships.
- Prisma schema is the main source of truth: `backend/prisma/schema.prisma`.
- Runtime DB connection is created by `backend/src/prisma/prisma.service.ts`.
- DB bootstrap is split:
  - Postgres init -> `database/init.sh`
  - backend runtime -> `backend/docker-entrypoint.sh`

## Runtime Flow

```mermaid
flowchart TD
    DB["Postgres container"] --> Init["database/init.sh"]
    Init --> Backend["backend container"]
    Backend --> Entrypoint["backend/docker-entrypoint.sh"]
    Entrypoint --> Push["npx prisma db push"]
    Push --> Nest["NestJS app"]
    Nest --> Prisma["PrismaService"]
    Prisma --> DB
```

## Main Read/Write Owners

| Area | Reads | Writes |
|---|---|---|
| Auth | `User`, `OAuthAccount` | `User`, `OAuthAccount`, auth fields |
| Users/profile | `User`, `UserAchievement`, `Game` history | public profile fields, avatar |
| Friends | `Friend`, `User` | `Friend` |
| Game persistence | `User`, `Game`, `Move`, `UserAchievement` | finished `Game`, `Move`, stats, achievements |
| Chat | none | none |
| Presence | none | none |

## Data Boundaries

| Data | DB-backed? | Source of truth |
|---|---|---|
| Registered user | Yes | `User` |
| OAuth account link | Yes | `OAuthAccount` |
| Friend relationship | Yes | `Friend` |
| Finished match | Yes | `Game` and `Move` |
| Leaderboard stats | Yes | denormalized fields on `User` |
| Live game board | No | in-memory `GameService.activeGame` |
| Presence online state | No | in-memory `PresenceService` maps |
| Chat history | No | frontend memory while chat drawer is open |

## Current Limits

- If the backend restarts, live game rooms and presence are lost.
- Finished match history survives because it is saved to PostgreSQL.
- Seed data is inserted on backend startup by `backend/docker-entrypoint.sh`.

## Examples

```bash
sed -n '1,240p' backend/prisma/schema.prisma
sed -n '1,140p' backend/docker-entrypoint.sh
sed -n '1,220p' database/init.sh
```
