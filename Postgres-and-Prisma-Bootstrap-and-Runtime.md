# Postgres and Prisma Bootstrap and Runtime

## TL;DR

- DB container starts first
- `database/init.sh` creates the restricted backend DB user
- backend waits for DB healthcheck through `compose.yaml`
- `backend/docker-entrypoint.sh` exports `DATABASE_URL` and `JWT_SECRET`
- backend then runs `npx prisma db push`
- NestJS starts and `PrismaService` connects through the Postgres adapter

## Technical Contract

```mermaid
flowchart TD
    DBStart[db container starts]
    Init[database/init.sh]
    Healthy[db healthcheck healthy]
    BackendStart[backend container starts]
    Export[backend/docker-entrypoint.sh exports secrets]
    Push[npx prisma db push]
    Nest[NestJS boot]
    Prisma[PrismaService connects]

    DBStart --> Init --> Healthy --> BackendStart --> Export --> Push --> Nest --> Prisma
```

| Step | Real file | Current behavior |
|---|---|---|
| DB user creation | `database/init.sh` | creates `${BACKEND_USER}` using `/run/secrets/backend_pw` |
| DB permissions | `database/init.sh` | grants usage/create on schema and default privileges |
| Backend secret export | `backend/docker-entrypoint.sh` | exports `DATABASE_URL` and `JWT_SECRET` from Docker secrets |
| Schema apply | `backend/docker-entrypoint.sh` | runs `npx prisma db push` |
| Prisma runtime | `backend/src/prisma/prisma.service.ts` | creates `Pool`, wraps `PrismaPg`, connects on init |

| Current reality | Answer |
|---|---|
| Are Prisma migrations used at startup? | No |
| Is there a `backend/prisma/migrations` directory? | No |
| Does backend read DB credentials from plain env only? | No, runtime uses Docker secrets export |

## Examples

```bash
sed -n '1,220p' database/init.sh
sed -n '1,120p' backend/docker-entrypoint.sh
sed -n '1,220p' backend/src/prisma/prisma.service.ts
```

```bash
make up
make logs-db
make logs-back
```

```bash
test -d backend/prisma/migrations && echo exists || echo missing
```
