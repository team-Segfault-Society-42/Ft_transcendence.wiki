# Postgres and Prisma Bootstrap and Runtime

## TL;DR

- DB container starts first.
- `database/init.sh` creates the restricted backend DB user.
- `compose.yaml` waits for the DB healthcheck before starting backend.
- `backend/docker-entrypoint.sh` builds and exports `DATABASE_URL`.
- Backend runs `npx prisma db push`.
- Backend runs Prisma seed.
- NestJS starts and `PrismaService` connects.

## Startup Flow

```mermaid
flowchart TD
    DBStart["db container starts"]
    Init["database/init.sh"]
    Healthy["db healthcheck healthy"]
    BackendStart["backend container starts"]
    Export["docker-entrypoint exports secrets"]
    Push["npx prisma db push"]
    Seed["Prisma seed"]
    Nest["NestJS boot"]
    Prisma["PrismaService connects"]

    DBStart --> Init --> Healthy --> BackendStart --> Export --> Push --> Seed --> Nest --> Prisma
```

## Real Files

| Step | Real file | Current behavior |
|---|---|---|
| DB user creation | `database/init.sh` | creates `${BACKEND_USER}` using `/run/secrets/backend_pw` |
| DB permissions | `database/init.sh` | grants schema privileges and default privileges |
| Backend secret export | `backend/docker-entrypoint.sh` | exports `DATABASE_URL`, `JWT_SECRET`, `FORTYTWO_CLIENT_ID`, `FORTYTWO_CLIENT_SECRET` |
| Schema apply | `backend/docker-entrypoint.sh` | runs `npx prisma db push` |
| Seed | `backend/docker-entrypoint.sh`, `backend/prisma/seed.ts` | seeds dummy users and games |
| Prisma runtime | `backend/src/prisma/prisma.service.ts` | creates `Pool`, wraps `PrismaPg`, connects on module init |

## Current Reality

| Question | Answer |
|---|---|
| Is `DATABASE_URL` stored as a Docker secret file? | No. It is built in `backend/docker-entrypoint.sh`. |
| Is `JWT_SECRET` loaded from Docker secrets? | Yes, from `/run/secrets/jwt_secret`. |
| Are Prisma migrations used on container startup? | No. Startup uses `prisma db push`. |
| Does a migrations folder exist? | Yes, but it is not the current startup path. |
| Does seed run automatically? | Yes, from `backend/docker-entrypoint.sh`. |

## Current Limits

- Automatic seed on every backend start can affect local test data.
- `db push` is convenient for local development but is less explicit than migration-based deploys.
- The migration SQL is not the best source for current schema details; read `schema.prisma` first.

## Examples

```bash
sed -n '1,120p' backend/docker-entrypoint.sh
sed -n '1,220p' database/init.sh
sed -n '1,220p' backend/src/prisma/prisma.service.ts
```

```bash
make up
make logs-db
make logs-back
```
