# DevOps & Environment

## TL;DR

- Use Make targets, not raw `docker compose` commands, unless you know exactly which files to combine
- Dev stack:
  - `make up`
  - `compose.yaml` + `compose.dev.yaml`
  - proxy port `1024`
- Prod stack:
  - `make prod`
  - `compose.yaml` + `compose.prod.yaml`
  - proxy ports `8080` and `8443`
- Backend runtime secrets:
  - `backend/docker-entrypoint.sh` exports `DATABASE_URL` from `/run/secrets/database_url`
  - `backend/docker-entrypoint.sh` exports `JWT_SECRET` from `/run/secrets/jwt_secret`
- DB bootstrap:
  - `database/init.sh` creates `BACKEND_USER` and grants schema permissions

## Technical Contract

```mermaid
flowchart LR
    Browser --> Proxy["proxy container"]
    Proxy --> Frontend["frontend container"]
    Proxy --> Backend["backend container"]
    Backend --> DB["db container"]
```

| Concern | Real file | Current behavior |
|---|---|---|
| Dev stack | `compose.dev.yaml` | frontend on Vite dev server, proxy host port `1024:80` |
| Prod stack | `compose.prod.yaml` | proxy ports `8080:80` and `8443:443`, backend `NODE_ENV=production` |
| Base services | `compose.yaml` | declares `frontend`, `backend`, `proxy`, `db`, networks, secrets |
| Dev proxy | `proxy/nginx.dev.conf` | `/` -> `frontend:5173`, `/api/` -> `backend:3000`, `/socket.io/` -> `backend:3000` |
| Prod proxy | `proxy/nginx.conf` | HTTP redirect to HTTPS, `/` -> `frontend:80`, `/api/` -> `backend:3000`, `/socket.io/` -> `backend:3000` |
| Backend startup | `backend/docker-entrypoint.sh` | loads secrets, runs `npx prisma db push`, then starts NestJS |
| DB init | `database/init.sh` | creates backend DB user and default privileges |

| Mode | Browser URL | Proxy port | Frontend target | Cookie mode |
|---|---|---|---|---|
| Dev | `http://127.0.0.1:1024` | `1024` | `frontend:5173` | `secure: false` |
| Prod | `https://<DOMAIN>:8443` | `8443` | `frontend:80` | `secure: true` |

| Secret or env | Source | Consumer |
|---|---|---|
| `JWT_SECRET` | `secrets/jwt_secret.txt` -> `/run/secrets/jwt_secret` | backend auth + game JWT config |
| `DATABASE_URL` | `secrets/database_url.txt` -> `/run/secrets/database_url` | `PrismaService` |
| `FORTYTWO_*` vars | `.env` and compose env blocks | backend OAuth |
| `DOMAIN` | `.env` | proxy build arg in prod, URLs in docs/setup |

## Examples

```bash
make setup
make up
make ps
make logs-back
```

```bash
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
make prod
curl -I http://127.0.0.1:8080
curl -Ik https://127.0.0.1:8443
```
