# Backend Users API

## TL;DR

- Real users routes from `backend/src/users/users.controller.ts`:
  - `GET /api/users/leaderboard?sortBy=xp|wins|totalGames`
  - `GET /api/users`
  - `GET /api/users/:id`
  - `PATCH /api/users/:id`
  - `GET /api/users/:id/history`
  - `GET /api/users/:id/achievements`
  - `GET /api/users/allAchievements`
  - `POST /api/users/me/avatar`
- All users routes are protected because `JwtAuthGuard` is global in `backend/src/app.module.ts`
- Allowed `PATCH` fields from `backend/src/users/dto/update-user.dto.ts`:
  - `username`
  - `bio`
  - `avatar`
- `PATCH /api/users/:id` is self-only — throws `403 ForbiddenException` if `req.user.sub !== id`

## Technical Contract

| Route | Method | Auth | Params / body | Real file | Response shape |
|---|---|---|---|---|---|
| `/api/users/leaderboard?sortBy=xp\|wins\|totalGames` | `GET` | JWT cookie required | optional `sortBy` query, defaults to `xp` | `backend/src/users/users.controller.ts` | array of user objects sorted by criteria |
| `/api/users` | `GET` | JWT cookie required | query from `GetUsersQueryDto` | `backend/src/users/users.controller.ts` | array of safe user objects |
| `/api/users/allAchievements` | `GET` | JWT cookie required | none | `backend/src/users/users.controller.ts` | array of all achievement definitions (`AchievementDto[]`) |
| `/api/users/:id` | `GET` | JWT cookie required | numeric `id` | `backend/src/users/users.controller.ts` | one safe user object |
| `/api/users/:id` | `PATCH` | JWT cookie required, self-only | `username?`, `bio?`, `avatar?` | `backend/src/users/users.controller.ts` | updated safe user object |
| `/api/users/:id/history` | `GET` | JWT cookie required | numeric `id` | `backend/src/users/users.controller.ts` | array of finished matches via `getFinishedGamesHistory(userId)` |
| `/api/users/:id/achievements` | `GET` | JWT cookie required | numeric `id` | `backend/src/users/users.controller.ts` | array of unlocked achievements with `unlockedAt` |
| `/api/users/me/avatar` | `POST` | JWT cookie required | `multipart/form-data`, field `avatar` (binary) | `backend/src/users/users.controller.ts` | updated user object with new avatar |

| Safe user fields | Real source |
|---|---|
| `id`, `email`, `username`, `bio`, `avatar`, `wins`, `losses`, `draws` | `safeUserSelect` in `backend/src/users/users.service.ts` |

```mermaid
flowchart LR
    Client --> Proxy["/api/users/*"]
    Proxy --> Guard["JwtAuthGuard"]
    Guard --> UsersController
    UsersController --> UsersService
    UsersController --> MatchesService
    UsersController --> AchievementsService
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
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=totalGames"
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1/history
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/allAchievements
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1/achievements
```

```bash
curl -i -b cookies.txt -X PATCH http://127.0.0.1:1024/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"username":"nico_2","bio":"updated bio"}'
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/users/me/avatar \
  -F "avatar=@/path/to/image.png"
```