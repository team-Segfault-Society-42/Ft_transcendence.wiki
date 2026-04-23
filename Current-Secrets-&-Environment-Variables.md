# Current Secrets & Environment Variables

## TL;DR

- Local config is created by `make setup`
- Two runtime paths exist:
  - plain values in `.env`
  - secret files in `secrets/*`
- Backend does not read `DATABASE_URL` and `JWT_SECRET` directly from `.env` in the container
  - `backend/docker-entrypoint.sh` reads `/run/secrets/database_url`
  - `backend/docker-entrypoint.sh` reads `/run/secrets/jwt_secret`

## Technical Contract

| Local file | Created by | Used by | Notes |
|---|---|---|---|
| `.env` | `make setup` from `make/setup.mk` + `.env.example` | Compose interpolation | shared + dev-only vars |
| `secrets/backend_pw.txt` | `make setup` | `database/init.sh` through `/run/secrets/backend_pw` | DB user password |
| `secrets/postgres_root_pw.txt` | `make setup` | Postgres official image through `/run/secrets/postgres_root_pw` | DB superuser password |
| `secrets/jwt_secret.txt` | `make setup` | `backend/docker-entrypoint.sh` -> `JWT_SECRET` | JWT signing secret |
| `secrets/database_url.txt` | `make setup` | `backend/docker-entrypoint.sh` -> `DATABASE_URL` | Prisma connection string |

| Variable | Current source | Current consumer |
|---|---|---|
| `DOMAIN` | `.env` | proxy build args, setup URLs, docs |
| `POSTGRES_VERSION` | `.env` | `compose.yaml` db image tag |
| `POSTGRES_DB` | `.env` | db container env |
| `POSTGRES_USER` | `.env` | db container env |
| `BACKEND_USER` | `.env` | db container env, `database/init.sh` |
| `BACKEND_PW` | `.env` dev-only | mostly setup reference; runtime DB password comes from secret file |
| `JWT_SECRET` | `.env` dev-only | setup reference; runtime backend value comes from secret file export |
| `FORTYTWO_CLIENT_ID` | `.env` | backend OAuth |
| `FORTYTWO_CLIENT_SECRET` | `.env` | backend OAuth |
| `FORTYTWO_REDIRECT_URI` | `.env` | backend OAuth |
| `FRONTEND_OAUTH_SUCCESS_URL` | `.env` | backend OAuth callback redirect |
| `VITE_OAUTH_42_START_URL` | `.env` | intended for frontend OAuth button |

| Exists in backend code but not wired by setup | Real source |
|---|---|
| `GOOGLE_CLIENT_ID` | `backend/src/auth/oauth.controller.ts`, `backend/src/auth/oauth.service.ts` |
| `GOOGLE_CLIENT_SECRET` | `backend/src/auth/oauth.service.ts` |
| `GOOGLE_REDIRECT_URI` | `backend/src/auth/oauth.controller.ts`, `backend/src/auth/oauth.service.ts` |

## Examples

```bash
sed -n '1,200p' .env.example
sed -n '1,220p' make/setup.mk
```

```bash
cat secrets/jwt_secret.txt
cat secrets/database_url.txt
```

```bash
rg -n "DATABASE_URL|JWT_SECRET|FORTYTWO_|GOOGLE_" backend docker-entrypoint.sh compose*.yaml backend/src/auth
```
