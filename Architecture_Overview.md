# Architecture Overview

## TL;DR

- Real browser entry point:
  - dev proxy -> `proxy/nginx.dev.conf`
  - prod proxy -> `proxy/nginx.conf`
- Real frontend entry point:
  - routes -> `frontend/src/App.tsx`
  - shared shell -> `frontend/src/components/layout/Dashboard.tsx`
- Real backend entry point:
  - module wiring -> `backend/src/app.module.ts`
  - global auth guard -> `backend/src/auth/jwt-auth.guard.ts`
- Real DB entry point:
  - models -> `backend/prisma/schema.prisma`
  - runtime adapter -> `backend/src/prisma/prisma.service.ts`
  - DB bootstrap -> `database/init.sh`

## Technical Contract

```mermaid
flowchart LR
    Browser --> Proxy["proxy/nginx*.conf"]
    Proxy --> Frontend["frontend/src/App.tsx"]
    Proxy --> Backend["backend/src/app.module.ts"]
    Backend --> Auth["backend/src/auth/*"]
    Backend --> Users["backend/src/users/*"]
    Backend --> Game["backend/src/modules/game/*"]
    Backend --> Prisma["backend/src/prisma/prisma.service.ts"]
    Prisma --> Postgres["backend/prisma/schema.prisma"]
```

| Layer | Real file | Role |
|---|---|---|
| Proxy | `proxy/nginx.dev.conf` | Dev: `/` -> Vite, `/api/` -> backend, `/socket.io/` -> backend |
| Proxy | `proxy/nginx.conf` | Prod: HTTP -> HTTPS redirect, same `/api/` and `/socket.io/` routing |
| Frontend routes | `frontend/src/App.tsx` | Mounts `/`, `/game`, `/game/:gameId`, `/profile`, `/history`, `/privacy`, `/terms`, `/leaderboard` |
| Shared frontend shell | `frontend/src/components/layout/Dashboard.tsx` | Loads current user, renders `Sidebar`, `Topbar`, `Footer`, `AuthModal`, `Outlet` |
| Backend root | `backend/src/app.module.ts` | Imports `UsersModule`, `AuthModule`, `GameModule`, `PrismaModule`, registers `APP_GUARD` |
| Auth | `backend/src/auth/*` | Register, login, logout, OAuth, JWT guard |
| Users | `backend/src/users/*` | `GET /users`, `GET /users/:id`, `PATCH /users/:id`, `GET /users/leaderboard` |
| Game | `backend/src/modules/game/*` | In-memory live game + DB save on finished states |
| Database | `backend/prisma/schema.prisma` | `User`, `OAuthAccount`, `Game`, `Move` |

| Request type | Path seen by browser | Proxy behavior | Backend path |
|---|---|---|---|
| Frontend page | `/profile` | Sent to frontend container | n/a |
| REST API | `/api/auth/me` | `/api/` prefix stripped | `/auth/me` |
| WebSocket | `/socket.io/` | Upgraded and proxied | Socket.IO gateway |

## Examples

```bash
make up
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
rg -n "Routes|Dashboard" frontend/src/App.tsx frontend/src/components/layout/Dashboard.tsx
rg -n "APP_GUARD|JwtAuthGuard" backend/src/app.module.ts backend/src/auth/jwt-auth.guard.ts
```

```bash
rg -n "location /api/|location /socket.io/" proxy/nginx.dev.conf proxy/nginx.conf
```
