# Files at a Glance

## TL;DR

- If you want to change behavior, open the real source file first instead of guessing from the folder name
- This page maps common tasks to exact files in the repo

## Technical Contract

| If you want to... | Open these files first |
|---|---|
| Start or reset the stack | `Makefile`, `make/setup.mk`, `make/clean.mk` |
| Change proxy routing | `proxy/nginx.dev.conf`, `proxy/nginx.conf` |
| Change frontend routes | `frontend/src/App.tsx` |
| Change shared frontend shell | `frontend/src/components/layout/Dashboard.tsx` |
| Change sidebar links | `frontend/src/components/layout/Sidebar.tsx` |
| Change top bar auth buttons | `frontend/src/components/layout/Topbar.tsx` |
| Change login/signup form | `frontend/src/components/auth/AuthForm.tsx`, `frontend/src/components/auth/AuthModal.tsx` |
| Change HTTP client | `frontend/src/services/api.ts` |
| Change users requests | `frontend/src/services/userService.ts` |
| Change game creation request | `frontend/src/services/gameApi.ts`, `frontend/src/pages/Home.tsx` |
| Change auth routes | `backend/src/auth/auth.controller.ts`, `backend/src/auth/oauth.controller.ts` |
| Change auth logic | `backend/src/auth/auth.service.ts`, `backend/src/auth/jwt-auth.guard.ts` |
| Change users routes | `backend/src/users/users.controller.ts`, `backend/src/users/users.service.ts` |
| Change game REST routes | `backend/src/modules/game/game.controller.ts` |
| Change game socket logic | `backend/src/modules/game/game.gateway.ts`, `backend/src/modules/game/game.service.ts` |
| Change DB schema | `backend/prisma/schema.prisma` |
| Change DB connection | `backend/src/prisma/prisma.service.ts`, `backend/docker-entrypoint.sh` |
| Change DB bootstrap permissions | `database/init.sh` |
| Change Docker secrets or generated files | `make/setup.mk`, `compose.yaml` |

| Current file you should treat carefully | Why |
|---|---|
| `frontend/src/components/layout/MainLayout.tsx` | file exists, but `frontend/src/App.tsx` mounts `Dashboard.tsx`, not `MainLayout.tsx` |
| `frontend/src/services/userService.ts` | contains `getUserHistory(id)` calling a backend route that is not exposed today |
| `frontend/src/components/layout/Sidebar.tsx` | contains `/friends` and `/chat` links that are not mounted in `App.tsx` |

## Examples

```bash
rg -n "Routes|Dashboard|MainLayout" frontend/src/App.tsx frontend/src/components/layout
```

```bash
rg -n "@Controller|@Get|@Post|@Patch" backend/src/auth backend/src/users backend/src/modules/game
```

```bash
rg -n "DATABASE_URL|JWT_SECRET|/run/secrets" backend/docker-entrypoint.sh backend/src/prisma/prisma.service.ts make/setup.mk
```
