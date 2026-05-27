# ft_transcendence

## TL;DR

- `ft_transcendence` is a full-stack multiplayer web app.
- Main stack:
  - frontend: React, Vite, React Router, Tailwind CSS
  - backend: NestJS, REST controllers, Socket.IO gateways
  - database: PostgreSQL with Prisma
  - proxy/runtime: Nginx, Docker Compose, Makefile targets
- Start locally:
  - `make setup`
  - `make up`
  - open `http://127.0.0.1:1024`
- Main runtime path:
  - browser -> `proxy/nginx.dev.conf` or `proxy/nginx.conf`
  - frontend routes -> `frontend/src/App.tsx`
  - frontend shell -> `frontend/src/components/layout/Dashboard.tsx`
  - backend modules -> `backend/src/app.module.ts`
  - DB schema -> `backend/prisma/schema.prisma`

## Quick Architecture

```mermaid
flowchart LR
    Browser["Browser"] --> Proxy["Nginx proxy"]
    Proxy --> Frontend["React/Vite frontend"]
    Proxy --> Backend["NestJS backend"]
    Backend --> Prisma["PrismaService"]
    Prisma --> Postgres["PostgreSQL"]

    Backend --> GameSocket["/game socket"]
    Backend --> ChatSocket["/chat socket"]
    Backend --> PresenceSocket["/presence socket"]
```

| Layer | Main files | What to read first |
|---|---|---|
| Startup | `Makefile`, `make/setup.mk`, `compose.yaml`, `compose.dev.yaml`, `compose.prod.yaml` | How containers are started and configured |
| Proxy | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | How `/`, `/api/`, and `/socket.io/` are routed |
| Frontend routes | `frontend/src/App.tsx` | Real mounted pages |
| Frontend shell | `frontend/src/components/layout/Dashboard.tsx` | Session load, presence socket, sidebar, chat drawer |
| Backend modules | `backend/src/app.module.ts` | Imported Nest modules and global auth guard |
| Auth | `backend/src/auth/*` | Register, login, session, logout, OAuth, 2FA |
| Users/friends | `backend/src/users/*`, `backend/src/friends/*`, `backend/src/presence/*` | Profile, avatar, friend requests, realtime status |
| Game | `backend/src/modules/game/*` | REST game creation, game socket, match persistence |
| Chat | `backend/src/modules/chat/*`, `frontend/src/components/BasicChat.tsx` | Realtime global chat |
| Database | `backend/prisma/schema.prisma`, `backend/src/prisma/prisma.service.ts` | Models, relations, runtime DB connection |

## Start Here

| Need | Page |
|---|---|
| Fresh local setup | `Initial-Setup.md` |
| Full stack map | `Architecture_Overview.md` |
| Docker, Makefile, dev/prod | `DevOps_Environment.md` |
| Nginx and request routing | `Routing-&-Connections.md` |
| REST routes | `API_Overview.md` |
| Auth and sessions | `Authentication.md` |
| Game flow | `Real‐Time-Game-Flow.md` |
| Socket.IO namespaces | `Socket.IO-Architecture.md` |
| Users, profile, friends, presence | `User-Profile-Friends-and-Presence.md` |
| Chat | `Chat-System.md` |
| Database schema | `Database_Architecture.md` |
| Frontend structure and UI | `Frontend-Architecture-Overview.md` |
| Security and errors | `Security-and-Error-Handling.md` |
| Common debugging | `Troubleshooting.md` |

## Project Organization

- The project README lists the contributors and the high-level stack.
- Implementation is split by runtime ownership:
  - `frontend/` owns React pages, UI, services, stores, and translations.
  - `backend/` owns NestJS controllers, gateways, services, Prisma, and auth.
  - `database/` owns Postgres bootstrap.
  - `proxy/` owns Nginx routing and HTTPS config.
  - `make/` owns setup, clean, help, and stack commands.

## Important Current Limits

- Live game state is in memory in `backend/src/modules/game/game.service.ts`.
- Finished games are persisted in PostgreSQL through `MatchesService.recordMatch()`.
- Chat messages are broadcast live but are not persisted in the database.
- Presence is in memory and resets when the backend process restarts.
- Prisma startup uses `npx prisma db push` in `backend/docker-entrypoint.sh`.
- A Prisma migrations folder exists, but the container startup path is currently `db push`.
- The runtime has routes and UI for 42 OAuth, not Google OAuth.

## Examples

```bash
make setup
make up
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
curl -i -X POST http://127.0.0.1:1024/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123","username":"nico42"}'
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123"}'
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/session
```
