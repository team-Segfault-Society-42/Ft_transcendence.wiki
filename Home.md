# ft_transcendence

## TL;DR

- Start here on a fresh clone:
  - `make setup`
  - `make up`
  - open `http://127.0.0.1:1024`
- Main runtime path:
  - browser -> `proxy/nginx.dev.conf` or `proxy/nginx.conf`
  - frontend routes -> `frontend/src/App.tsx`
  - shared shell -> `frontend/src/components/layout/Dashboard.tsx`
  - backend modules -> `backend/src/app.module.ts`
  - DB access -> `backend/src/prisma/prisma.service.ts`
- Auth is cookie-based:
  - backend sets `access_token`
  - frontend uses `withCredentials: true`
  - global guard is `backend/src/auth/jwt-auth.guard.ts`
- Current gaps you should know before coding:
  - `frontend/src/components/layout/Sidebar.tsx` links to `/friends` and `/chat`, but `frontend/src/App.tsx` has no such routes
  - frontend history screens call `GET /api/users/:id/history`, but `backend/src/users/users.controller.ts` does not expose that route

## Technical Contract

```mermaid
flowchart LR
    Browser --> Proxy["proxy/nginx*.conf"]
    Proxy --> Frontend["frontend/src/App.tsx"]
    Proxy --> Backend["backend/src/app.module.ts"]
    Backend --> Prisma["backend/src/prisma/prisma.service.ts"]
    Prisma --> Postgres["backend/prisma/schema.prisma"]
```

| Task | Open this first | What you get |
|---|---|---|
| Run the project | `Makefile`, `make/setup.mk`, `compose.dev.yaml` | Exact dev/prod commands and generated files |
| Understand routing | `frontend/src/App.tsx`, `frontend/src/components/layout/Dashboard.tsx` | Real mounted routes and shared layout |
| Understand auth | `backend/src/auth/auth.controller.ts`, `backend/src/auth/oauth.controller.ts`, `backend/src/auth/jwt-auth.guard.ts` | Public routes, cookie contract, global guard |
| Use users API | `backend/src/users/users.controller.ts`, `backend/src/users/users.service.ts` | Real HTTP routes and allowed update fields |
| Use game REST + socket | `backend/src/modules/game/` | Current game implementation |
| Change DB schema | `backend/prisma/schema.prisma`, `backend/docker-entrypoint.sh`, `database/init.sh` | Models, bootstrap, runtime connection |

| Current page | Use it for |
|---|---|
| `Architecture_Overview.md` | Full stack map with real file ownership |
| `Authentication.md` | Real auth routes, cookie options, OAuth variables |
| `API_Overview.md` | Exact REST route list behind `/api/` |
| `Backend_Users_API.md` | Users endpoints and known history gap |
| `Frontend-Routing,-Layout,-and-Page-Responsibilities.md` | Real mounted pages and layout rules |
| `Initial-Setup.md` | Fresh clone setup without guessing values |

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
  -d '{"email":"nico@example.com","password":"secret123","username":"nico42"}'
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret123"}'
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/me
```
