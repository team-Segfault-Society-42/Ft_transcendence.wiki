# Useful Make Commands

## TL;DR

- Normal dev start: `make setup`, then `make up`
- Normal prod start: `make prod`
- Inspect state: `make ps`, `make logs-back`, `make logs-proxy`
- Full reset without deleting `.env` manually: `make reset`
- Full wipe including `.env`, secrets, and DB data: `make nuke`

## Technical Contract

| Command | Real effect | Safe moment to use |
|---|---|---|
| `make setup` | generates `.env` and `secrets/*` from `make/setup.mk` | first clone or broken local config |
| `make up` | `docker compose -p dev -f compose.yaml -f compose.dev.yaml up -d` | normal dev run |
| `make build` | builds dev images only | before `make up` if you want build feedback |
| `make no-cache` | rebuilds dev images without cache | Docker cache issues |
| `make re` | `down` -> `build` -> `up` | restart dev stack cleanly |
| `make reset` | `down -v` -> no-cache build -> `up` | reset dev DB volume and images |
| `make prod` | `docker compose -p prod -f compose.yaml -f compose.prod.yaml up -d` | prod-like local run |
| `make down` / `make p-down` | stops containers | stop stack only |
| `make downv` / `make p-downv` | stops containers and removes volumes | when you want to erase DB volume |
| `make ps` / `make p-ps` | shows running services | quick status |
| `make logs-back` | backend logs | API/auth/game debugging |
| `make logs-db` | DB logs | bootstrap or Postgres issues |
| `make clean` | prunes stopped containers, dangling images, networks, build cache | disk cleanup |
| `make nuke` | removes dev+prod containers, volumes, local images, `.env`, secret files | start from zero |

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
make p-ps
make p-logs-back
```
