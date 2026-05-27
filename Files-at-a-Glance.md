# Files at a Glance

## TL;DR

- Open the real source file first before guessing from folder names.
- This page maps common tasks to exact project files.

## Technical Contract

| If you want to... | Open these files first |
|---|---|
| Start or reset the stack | `Makefile`, `make/setup.mk`, `make/clean.mk` |
| Change Docker services | `compose.yaml`, `compose.dev.yaml`, `compose.prod.yaml` |
| Change proxy routing | `proxy/nginx.dev.conf`, `proxy/nginx.conf` |
| Change frontend routes | `frontend/src/App.tsx` |
| Change shared frontend shell | `frontend/src/components/layout/Dashboard.tsx` |
| Change sidebar links | `frontend/src/components/layout/Sidebar.tsx` |
| Change top bar auth buttons | `frontend/src/components/layout/Topbar.tsx` |
| Change login/signup form | `frontend/src/components/auth/AuthForm.tsx`, `frontend/src/components/auth/AuthModal.tsx` |
| Change HTTP client | `frontend/src/services/api.ts` |
| Change users requests | `frontend/src/services/userService.ts` |
| Change friends requests | `frontend/src/services/friendsService.ts`, `frontend/src/Store/friendsStore.ts` |
| Change game REST requests | `frontend/src/services/gameApi.ts` |
| Change game page/socket | `frontend/src/pages/Game.tsx`, `frontend/src/Store/gameStore.ts` |
| Change chat UI | `frontend/src/components/BasicChat.tsx`, `frontend/src/components/layout/Chatbar.tsx` |
| Change presence UI state | `frontend/src/services/presenceSocket.ts`, `frontend/src/Store/presenceStore.ts` |
| Change auth routes | `backend/src/auth/auth.controller.ts`, `backend/src/auth/oauth.controller.ts` |
| Change auth logic | `backend/src/auth/auth.service.ts`, `backend/src/auth/twofa.service.ts`, `backend/src/auth/jwt-auth.guard.ts` |
| Change users routes | `backend/src/users/users.controller.ts`, `backend/src/users/users.service.ts` |
| Change friends routes | `backend/src/friends/friends.controller.ts`, `backend/src/friends/friends.service.ts` |
| Change game REST routes | `backend/src/modules/game/game.controller.ts` |
| Change game socket logic | `backend/src/modules/game/game.gateway.ts`, `backend/src/modules/game/game.service.ts` |
| Change chat socket logic | `backend/src/modules/chat/chat.gateway.ts` |
| Change presence logic | `backend/src/presence/presence.gateway.ts`, `backend/src/presence/presence.service.ts` |
| Change DB schema | `backend/prisma/schema.prisma` |
| Change DB connection | `backend/src/prisma/prisma.service.ts`, `backend/docker-entrypoint.sh` |
| Change DB bootstrap permissions | `database/init.sh` |
| Change Docker secrets or generated files | `make/setup.mk`, `compose.yaml` |

## Current Files To Treat Carefully

| File | Why |
|---|---|
| `backend/prisma/migrations/*` | exists, but container startup currently uses `prisma db push` |
| `frontend/src/services/api.ts` | translates some backend message keys in interceptors |
| `backend/docker-entrypoint.sh` | builds `DATABASE_URL`, runs `db push`, and runs seed |

## Examples

```bash
rg -n "Route path" frontend/src/App.tsx
rg -n "@Controller|@Get|@Post|@Patch|@Delete" backend/src
rg -n "@WebSocketGateway|@SubscribeMessage" backend/src
```
