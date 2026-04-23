# API Overview

## TL;DR

- Browser-facing API prefix is always `/api/...`
- `proxy/nginx*.conf` strips `/api/` before forwarding to NestJS
- Auth is global because `JwtAuthGuard` is registered in `backend/src/app.module.ts`
- Public HTTP routes are only the ones marked `@Public()` in `backend/src/auth/*.ts`
- Current REST routes are real routes from the code below, not guesses

## Technical Contract

```mermaid
flowchart LR
    Browser["Browser / curl"] --> Proxy["/api/* on nginx"]
    Proxy --> Nest["NestJS controller path"]
    Nest --> Service
    Service --> Prisma
```

| Browser route | Method | Auth | Backend file | Notes |
|---|---|---|---|---|
| `/api/auth/register` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Create user |
| `/api/auth/login` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Sets `access_token` cookie |
| `/api/auth/logout` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Clears `access_token` cookie |
| `/api/auth/me` | `GET` | JWT cookie required | `backend/src/auth/auth.controller.ts` | Returns current user |
| `/api/auth/42` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Start 42 OAuth |
| `/api/auth/42/callback` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Validates `state`, sets cookie, redirects |
| `/api/auth/google` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Route exists in code |
| `/api/auth/google/callback` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Route exists in code |
| `/api/users/leaderboard?sortBy=wins|xp` | `GET` | JWT cookie required | `backend/src/users/users.controller.ts` | Top 10 users |
| `/api/users` | `GET` | JWT cookie required | `backend/src/users/users.controller.ts` | Safe user list |
| `/api/users/:id` | `GET` | JWT cookie required | `backend/src/users/users.controller.ts` | Safe user by numeric id |
| `/api/users/:id` | `PATCH` | JWT cookie required | `backend/src/users/users.controller.ts` | Allowed fields: `username`, `bio`, `avatar` |
| `/api/game/create` | `POST` | JWT cookie required | `backend/src/modules/game/game.controller.ts` | Returns `{ "gameId": "uuid" }` |
| `/api/game/:id` | `GET` | JWT cookie required | `backend/src/modules/game/game.controller.ts` | Returns current game state |
| `/api/game/:id/history` | `GET` | JWT cookie required | `backend/src/modules/game/game.controller.ts` | Returns finished runtime history for one game id |
| `/api/api-docs` | `GET` | Public | `backend/src/main.ts` | Swagger UI through proxy |

| Important missing route | Why it matters |
|---|---|
| `/api/users/:id/history` | Frontend `userService.getUserHistory()` calls this route, but `backend/src/users/users.controller.ts` does not expose it |

## Examples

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
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=xp"
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/game/create
curl -i http://127.0.0.1:1024/api/api-docs
```
