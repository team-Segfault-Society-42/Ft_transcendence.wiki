# Database Architecture Overview

## TL;DR

- Database engine: PostgreSQL
- ORM layer: Prisma with the Postgres adapter
- Real DB entry files:
  - schema -> `backend/prisma/schema.prisma`
  - adapter -> `backend/src/prisma/prisma.service.ts`
  - bootstrap -> `database/init.sh`
  - runtime secret export -> `backend/docker-entrypoint.sh`
- Current write paths:
  - auth/users -> direct Prisma writes to `User`
  - finished game -> `GameService.saveGameToDB()` -> `MatchesService.recordMatch()`

## Technical Contract

```mermaid
flowchart TD
    Auth["AuthService / UsersService"] --> Prisma["PrismaService"]
    Game["GameService finished state"] --> Matches["MatchesService.recordMatch()"]
    Matches --> Prisma
    Prisma --> Postgres
```

| DB layer part | Real file | Current role |
|---|---|---|
| Schema | `backend/prisma/schema.prisma` | defines `User`, `OAuthAccount`, `Game`, `Move` |
| Prisma runtime | `backend/src/prisma/prisma.service.ts` | creates `pg` `Pool`, wraps it with `PrismaPg`, connects on module init |
| DB bootstrap | `database/init.sh` | creates restricted backend DB user and grants privileges |
| Runtime env export | `backend/docker-entrypoint.sh` | exports `DATABASE_URL`, `JWT_SECRET`, runs `prisma db push` |
| Finished match persistence | `backend/src/modules/game/matches.service.ts` | transaction for `Game`, `Move`, stats, XP |

| Write flow | Status |
|---|---|
| register/login/me | live and wired |
| user update | live and wired |
| finished match save | live and wired |
| DB-backed user history HTTP route | not wired to `UsersController` |
| DB-backed active live match | not implemented |

## Examples

```bash
sed -n '1,220p' backend/prisma/schema.prisma
sed -n '1,240p' backend/src/prisma/prisma.service.ts
```

```bash
rg -n "saveGameToDB|recordMatch|getFinishedGamesHistory" backend/src/modules/game
```

```bash
sed -n '1,220p' database/init.sh
sed -n '1,120p' backend/docker-entrypoint.sh
```
