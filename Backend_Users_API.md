# Backend Users API

## TL;DR

- Real users routes from `backend/src/users/users.controller.ts`:
  - `GET /api/users/leaderboard?sortBy=wins|xp`
  - `GET /api/users`
  - `GET /api/users/:id`
  - `PATCH /api/users/:id`
- There is no `POST /api/users` route in the current backend
- All users routes are protected because `JwtAuthGuard` is global in `backend/src/app.module.ts`
- Allowed `PATCH` fields from `backend/src/users/dto/update-user.dto.ts`:
  - `username`
  - `bio`
  - `avatar`
- Important gap:
  - frontend calls `GET /api/users/:id/history`
  - backend does not expose that route today

## Technical Contract

| Route | Method | Auth | Params / body | Real file | Response shape |
|---|---|---|---|---|---|
| `/api/users/leaderboard?sortBy=wins|xp` | `GET` | JWT cookie required | optional `sortBy` query | `backend/src/users/users.controller.ts` | array of `{ id, username, xp, wins }` |
| `/api/users` | `GET` | JWT cookie required | none | `backend/src/users/users.controller.ts` | array of safe user objects |
| `/api/users/:id` | `GET` | JWT cookie required | numeric `id` | `backend/src/users/users.controller.ts` | one safe user object |
| `/api/users/:id` | `PATCH` | JWT cookie required | `username?`, `bio?`, `avatar?` | `backend/src/users/users.controller.ts` | updated safe user object |

| Safe user fields | Real source |
|---|---|
| `id`, `email`, `username`, `bio`, `avatar`, `wins`, `losses`, `draws` | `safeUserSelect` in `backend/src/users/users.service.ts` |

| Known mismatch | Real source |
|---|---|
| `frontend/src/services/userService.ts` calls `users/:id/history` | frontend only |
| `backend/src/users/users.controller.ts` has no `:id/history` route | backend only |
| `backend/src/modules/game/matches.service.ts` already has `getFinishedGamesHistory(userId)` | service exists but is not wired to HTTP |

```mermaid
flowchart LR
    Client --> Proxy["/api/users/*"]
    Proxy --> Guard["JwtAuthGuard"]
    Guard --> UsersController
    UsersController --> UsersService
    UsersService --> Prisma
```

## Examples

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret123"}'
```

```bash
curl -i -b cookies.txt http://127.0.0.1:1024/api/users
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=xp"
```

```bash
curl -i -b cookies.txt -X PATCH http://127.0.0.1:1024/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"username":"nico_2","bio":"updated bio","avatar":"/default.png"}'
```
