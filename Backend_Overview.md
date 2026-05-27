# Backend Overview

## TL;DR

- Backend framework: NestJS.
- Main files:
  - bootstrap -> `backend/src/main.ts`
  - module map -> `backend/src/app.module.ts`
  - global guard -> `backend/src/auth/jwt-auth.guard.ts`
- Backend uses:
  - REST controllers for HTTP API
  - Socket.IO gateways for realtime game/chat/presence
  - Prisma for PostgreSQL access
- Auth is global. Routes are protected unless marked with `@Public()`.

## Technical Contract

```mermaid
flowchart LR
    Request --> Guard["JwtAuthGuard"]
    Guard --> Controller["Controller or Gateway"]
    Controller --> Service
    Service --> Prisma["PrismaService"]
    Prisma --> Postgres
```

| Backend rule | Real file | Current behavior |
|---|---|---|
| Global validation | `backend/src/main.ts` | `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true` |
| CORS | `backend/src/main.ts` | Origins come from `CORS_ORIGINS`, credentials enabled |
| Cookie parsing | `backend/src/main.ts` | `cookie-parser` reads `access_token` and other cookies |
| Global auth guard | `backend/src/app.module.ts` | `APP_GUARD` uses `JwtAuthGuard` |
| Swagger | `backend/src/main.ts` | Backend path `/api-docs`, browser path `/api/api-docs` |
| REST auth | `backend/src/auth/jwt-auth.guard.ts` | Reads `request.cookies.access_token` |
| Socket auth | `backend/src/auth/jwt-auth.guard.ts` | Reads `access_token` from handshake cookies |

## Modules

| Module | Controller / gateway | Service | Main behavior |
|---|---|---|---|
| App | `backend/src/app.controller.ts` | `backend/src/app.service.ts` | Public `GET /hello` check |
| Auth | `backend/src/auth/auth.controller.ts` | `backend/src/auth/auth.service.ts`, `twofa.service.ts` | Local auth, session, logout, 2FA, account security |
| OAuth 42 | `backend/src/auth/oauth.controller.ts` | `backend/src/auth/oauth.service.ts` | 42 OAuth login and callback |
| Users | `backend/src/users/users.controller.ts` | `backend/src/users/users.service.ts` | Profiles, avatars, rank, leaderboard, achievements, history |
| Friends | `backend/src/friends/friends.controller.ts` | `backend/src/friends/friends.service.ts` | Friend requests and accepted friendships |
| Game | `backend/src/modules/game/game.controller.ts`, `game.gateway.ts` | `game.service.ts`, `matches.service.ts` | Live games and finished match persistence |
| Chat | `backend/src/modules/chat/chat.gateway.ts` | gateway only | Realtime global chat |
| Presence | `backend/src/presence/presence.gateway.ts` | `presence.service.ts` | Online users, friend status, active game events |
| Prisma | none | `backend/src/prisma/prisma.service.ts` | Database client lifecycle |

## HTTP Route Groups

| Group | Browser prefix | Auth |
|---|---|---|
| App check | `/api/hello` | Public |
| Auth | `/api/auth/*` | Mixed public/protected |
| OAuth 42 | `/api/auth/oauth/*` | Public |
| Users | `/api/users/*` | JWT cookie required |
| Friends | `/api/friends/*` | JWT cookie required |
| Game REST | `/api/game/*` | JWT cookie required |
| Swagger | `/api/api-docs` | Public UI |

## Socket Namespaces

| Namespace | Real file | Auth | Main events |
|---|---|---|---|
| `/game` | `backend/src/modules/game/game.gateway.ts` | JWT cookie | `join_game`, `play_move`, `request_replay`, `leave_game` |
| `/chat` | `backend/src/modules/chat/chat.gateway.ts` | JWT cookie | `chat_send`, `chat_message` |
| `/presence` | `backend/src/presence/presence.gateway.ts` | Manual JWT cookie check | `friend_status_changed`, `active_game_updated`, friend request events |

## Current Limits

- There is no central HTTP exception filter. Error responses are mostly standard NestJS exceptions with stable message keys.
- Chat is realtime only and has no DB table.
- Presence is in memory.
- Game gateway errors emit `game_error` with `{ code }`, not standard HTTP error JSON.

## Examples

```bash
curl -i http://127.0.0.1:1024/api/hello
curl -i http://127.0.0.1:1024/api/api-docs
```

```bash
rg -n "@Controller|@Get|@Post|@Patch|@Delete" backend/src
rg -n "@WebSocketGateway|@SubscribeMessage" backend/src
```
