# DevOps & Environment

## TL;DR

- Use Make targets for normal work.
- Dev stack:
  - `make up`
  - files: `compose.yaml` + `compose.dev.yaml`
  - env file: `.env.dev`
  - browser URL: `http://127.0.0.1:1024`
- Prod-like stack:
  - `make prod`
  - files: `compose.yaml` + `compose.prod.yaml`
  - env file: `.env.prod`
  - browser URL: `https://127.0.0.1:8443`
- `make setup` creates `.env.dev`, `.env.prod`, and `secrets/*`.

## Docker Startup Flow

```mermaid
flowchart TD
    Setup["make setup"] --> Env[".env.dev / .env.prod + secrets/*"]
    Env --> Make["make up or make prod"]
    Make --> Compose["compose.yaml + mode override"]
    Compose --> DB["db container"]
    DB --> Healthy["Postgres healthcheck"]
    Healthy --> Backend["backend container"]
    Backend --> Proxy["proxy container"]
    Proxy --> Browser["Browser"]
```

## Compose Files

| File | Role |
|---|---|
| `compose.yaml` | Base services, networks, shared secrets, db healthcheck |
| `compose.dev.yaml` | Dev container names, bind mounts, Vite dev server, port `1024:80` |
| `compose.prod.yaml` | Prod container names, built frontend, backend `NODE_ENV=production`, ports `8080:80` and `8443:443` |

## Services

| Service | Base file | Dev behavior | Prod behavior |
|---|---|---|---|
| `frontend` | `compose.yaml` | Vite dev server on container port `5173` | Static build served by frontend Nginx on port `80` |
| `backend` | `compose.yaml` | Nest watch mode, bind mount source | Compiled Nest app from `dist` |
| `proxy` | `compose.yaml` | Nginx dev config, host port `1024` | Nginx HTTPS config, host ports `8080` and `8443` |
| `db` | `compose.yaml` | PostgreSQL with named volume | Same base DB service |

## Backend Startup

`backend/docker-entrypoint.sh` does this on container start:

1. reads `/run/secrets/backend_pw`
2. builds `DATABASE_URL`
3. exports `DATABASE_URL`
4. exports `JWT_SECRET`
5. exports `FORTYTWO_CLIENT_ID`
6. exports `FORTYTWO_CLIENT_SECRET`
7. runs `npx prisma db push`
8. runs Prisma seed
9. starts NestJS

## Dev vs Prod

| Concern | Dev | Prod-like |
|---|---|---|
| Start command | `make up` | `make prod` |
| Compose project | `dev` | `prod` |
| Env file | `.env.dev` | `.env.prod` |
| Browser URL | `http://<DOMAIN>:1024` | `https://<DOMAIN>:8443` |
| Frontend | Vite with HMR | Built static files |
| Backend | `npm run start:dev` | `npm run start:prod` |
| Cookie secure flag | false | true |
| Proxy TLS | no | self-signed cert |

## Common Commands

| Command | Use |
|---|---|
| `make setup` | Create local env and secret files |
| `make up` | Start dev stack |
| `make prod` | Start prod-like stack |
| `make ps` | Show dev and prod service status |
| `make logs-back` | Follow backend logs |
| `make logs-front` | Follow frontend logs |
| `make logs-proxy` | Follow proxy logs |
| `make logs-db` | Follow database logs |
| `make reset` | Wipe dev volumes and rebuild with no cache |
| `make nuke` | Remove stacks, volumes, local images, env files, and secrets |
| `make seed` | Run Prisma seed in running dev/prod containers |
| `make prisma` | Start Prisma Studio in the dev backend container |

## Current Limits

- `make setup` may overwrite generated env and secret files.
- The production certificate is self-signed, so browsers may show a certificate warning.
- The backend runs `prisma db push` on startup, so schema changes are applied from `schema.prisma`.
- The Makefile uses `docker compose`. Podman compatibility was not verified in the current scripts.

## Examples

```bash
make setup
make up
make ps
make logs-back
```

```bash
make prod
curl -I http://127.0.0.1:8080
curl -Ik https://127.0.0.1:8443
```
