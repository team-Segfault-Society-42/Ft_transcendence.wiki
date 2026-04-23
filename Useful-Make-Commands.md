# Make Command Magic

## Useful commands

| Command | Description | Prod variant? |
| --- | --- | --- |
| `make` | Lists all commands, a description of what they do and their scope (dev/prod) | — |
| `make setup` | Create/overwrite `.env` and secrets with defaults | ✗ |
| `make up` | Build and start the dev stack | (use `make prod`) |
| `make prod` | Build and start the prod stack | — |
| `make down` | Stop the stack | ✓ |
| `make re` | Stop → rebuild → restart | ✗ |
| `make reset` | Stop + remove volumes → full no-cache rebuild → restart | ✗ |
| `make build` | Build images without starting | ✗ |
| `make no-cache` | Rebuild images with `--no-cache` | ✗ |
| `make clean` | Remove stopped containers, dangling images, build cache | — |
| `make nuke` | Full wipe: containers, volumes, images, `.env`, secrets | — |
| `make logs` | Stream logs for all containers | ✓ |
| `make ps` | Show running containers | ✓ |
| `make info` | Docker disk usage | — |

> Prod variants follow the `p-` prefix convention — e.g. `make down` → `make p-down`, `make logs` → `make p-logs`.