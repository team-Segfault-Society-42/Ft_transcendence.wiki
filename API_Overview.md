# API Overview

## TL;DR

- Browser-facing API prefix is `/api/...`.
- `proxy/nginx*.conf` removes `/api/` before forwarding to NestJS.
- Auth is cookie-based with `access_token`.
- Most routes require a valid JWT cookie because `JwtAuthGuard` is global.
- Public routes are explicitly marked with `@Public()`.

## Request Flow

```mermaid
flowchart LR
    Browser["Browser / curl"] --> Proxy["Nginx /api/*"]
    Proxy --> Nest["NestJS controller"]
    Nest --> Service
    Service --> Prisma
    Prisma --> Postgres
```

## Public Routes

| Browser route | Method | Backend file | Notes |
|---|---|---|---|
| `/api/hello` | `GET` | `backend/src/app.controller.ts` | Simple backend reachability check |
| `/api/auth/register` | `POST` | `backend/src/auth/auth.controller.ts` | Creates user and sets `access_token` |
| `/api/auth/login` | `POST` | `backend/src/auth/auth.controller.ts` | Sets `access_token` or `2fa_pending` |
| `/api/auth/logout` | `POST` | `backend/src/auth/auth.controller.ts` | Clears auth cookies and disconnects presence sockets |
| `/api/auth/session` | `GET` | `backend/src/auth/auth.controller.ts` | Silent session check, no expected 401 before login |
| `/api/auth/2fa/login` | `POST` | `backend/src/auth/auth.controller.ts` | Completes pending 2FA login |
| `/api/auth/oauth/42` | `GET` | `backend/src/auth/oauth.controller.ts` | Starts 42 OAuth |
| `/api/auth/oauth/42/callback` | `GET` | `backend/src/auth/oauth.controller.ts` | Validates state, creates session, redirects |
| `/api/api-docs` | `GET` | `backend/src/main.ts` | Swagger UI through proxy |

## Protected Auth Routes

| Browser route | Method | Backend file | Notes |
|---|---|---|---|
| `/api/auth/me` | `GET` | `backend/src/auth/auth.controller.ts` | Returns current authenticated user |
| `/api/auth/2fa/enable` | `POST` | `backend/src/auth/auth.controller.ts` | Generates QR code data URL |
| `/api/auth/2fa/verify` | `POST` | `backend/src/auth/auth.controller.ts` | Enables 2FA after code verification |
| `/api/auth/2fa/disable` | `POST` | `backend/src/auth/auth.controller.ts` | Disables 2FA after code verification |
| `/api/auth/me/password` | `PATCH` | `backend/src/auth/auth.controller.ts` | Updates or sets password |
| `/api/auth/me/email` | `PATCH` | `backend/src/auth/auth.controller.ts` | Updates email |

## Users And Friends Routes

| Browser route | Method | Backend file | Notes |
|---|---|---|---|
| `/api/users` | `GET` | `backend/src/users/users.controller.ts` | Paginated public users, optional `search` |
| `/api/users/leaderboard?sortBy=xp|wins|totalGames` | `GET` | `backend/src/users/users.controller.ts` | Top 10 leaderboard |
| `/api/users/allAchievements` | `GET` | `backend/src/users/users.controller.ts` | Static achievement definitions |
| `/api/users/me/avatar` | `POST` | `backend/src/users/users.controller.ts` | Multipart avatar upload |
| `/api/users/by-username/:username` | `GET` | `backend/src/users/users.controller.ts` | Public profile by exact username |
| `/api/users/:id/rank` | `GET` | `backend/src/users/users.controller.ts` | Global XP rank |
| `/api/users/:id/achievements` | `GET` | `backend/src/users/users.controller.ts` | Unlocked achievements |
| `/api/users/:id/history` | `GET` | `backend/src/users/users.controller.ts` | Finished persisted match history |
| `/api/users/:id` | `GET` | `backend/src/users/users.controller.ts` | Public profile by id |
| `/api/users/:id` | `PATCH` | `backend/src/users/users.controller.ts` | Self-only public profile update |
| `/api/friends/requests/:userId` | `POST` | `backend/src/friends/friends.controller.ts` | Send friend request |
| `/api/friends/requests/incoming` | `GET` | `backend/src/friends/friends.controller.ts` | Incoming pending requests |
| `/api/friends/requests/outgoing` | `GET` | `backend/src/friends/friends.controller.ts` | Outgoing pending requests |
| `/api/friends/requests/:requestId` | `PATCH` | `backend/src/friends/friends.controller.ts` | Accept or decline |
| `/api/friends` | `GET` | `backend/src/friends/friends.controller.ts` | Accepted friends |
| `/api/friends/status` | `GET` | `backend/src/friends/friends.controller.ts` | Friend online/game status |
| `/api/friends/:friendshipId` | `DELETE` | `backend/src/friends/friends.controller.ts` | Remove accepted friend |

## Game Routes

| Browser route | Method | Backend file | Notes |
|---|---|---|---|
| `/api/game/create` | `POST` | `backend/src/modules/game/game.controller.ts` | Creates waiting game and reserves X |
| `/api/game/active` | `GET` | `backend/src/modules/game/game.controller.ts` | Current user's active game or `null` |
| `/api/game/liveGames` | `GET` | `backend/src/modules/game/game.controller.ts` | Waiting games to join and playing games to spectate |
| `/api/game/:id` | `GET` | `backend/src/modules/game/game.controller.ts` | In-memory game state |
| `/api/game/:id/leave` | `POST` | `backend/src/modules/game/game.controller.ts` | Cancel waiting game or mark finished game as left |
| `/api/game/:id/history` | `GET` | `backend/src/modules/game/game.controller.ts` | Runtime history for finished in-memory game |

## Current Limits

- Socket events are not listed as REST routes. See `Socket.IO-Architecture.md`.
- `/api/game/:id/history` reads the active in-memory game, not the persisted `Game` table.
- `/api/users/:id/history` reads persisted finished games from PostgreSQL.

## Examples

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123"}'
```

```bash
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/session
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=xp"
curl -i -b cookies.txt http://127.0.0.1:1024/api/friends/status
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/game/create
curl -i -b cookies.txt http://127.0.0.1:1024/api/game/liveGames
```
