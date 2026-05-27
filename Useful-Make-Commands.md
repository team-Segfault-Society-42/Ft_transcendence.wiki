# Useful Make Commands

## TL;DR

- Normal dev start:
  - `make setup`
  - `make up`
- Normal prod-like start:
  - `make prod`
- Inspect state:
  - `make ps`
  - `make logs-back`
  - `make logs-proxy`
- Reset local dev stack:
  - `make reset`
- Full wipe:
  - `make nuke`

## Commands

| Command | Real effect | Use when |
|---|---|---|
| `make setup` | creates `.env.dev`, `.env.prod`, and `secrets/*` | first clone or broken local config |
| `make up` | starts dev stack with `compose.yaml` + `compose.dev.yaml` | normal dev run |
| `make build` | builds dev images | check Dockerfile/dependency changes |
| `make no-cache` | builds dev images without cache | cache looks broken |
| `make re` | `down` -> `build` -> `up` | rebuild and restart dev |
| `make reset` | `downv` -> `no-cache` -> `up` | wipe dev DB volume and rebuild |
| `make prod` | starts prod-like stack with `compose.yaml` + `compose.prod.yaml` | HTTPS/prod build check |
| `make down` | stops dev stack | stop containers |
| `make downv` | stops dev stack and removes volumes | reset dev DB data |
| `make p-down` | stops prod stack | stop prod-like containers |
| `make p-downv` | stops prod stack and removes volumes | reset prod-like DB data |
| `make down-all` | stops dev and prod stacks | clean stop |
| `make ps` | shows dev and prod service status | check what is running |
| `make logs` | dev logs for all services | general debugging |
| `make logs-back` | dev backend logs | API/auth/game debugging |
| `make logs-front` | dev frontend logs | Vite/frontend debugging |
| `make logs-proxy` | dev proxy logs | routing/debugging |
| `make logs-db` | dev DB logs | database startup/debugging |
| `make p-logs-back` | prod backend logs | prod-like debugging |
| `make swagger` | prints Swagger URLs from env files | find API docs URL |
| `make prisma` | runs Prisma Studio in dev backend | inspect DB |
| `make seed` | runs Prisma seed in running stacks | restore dummy data |
| `make clean` | prunes Docker stopped/dangling resources | disk cleanup |
| `make nuke` | removes stacks, volumes, images, env files, and secrets | start from zero |

## Examples

```bash
make setup
make up
make ps
make logs-back
```

```bash
make reset
make up
```

```bash
make prod
make p-logs-back
```
