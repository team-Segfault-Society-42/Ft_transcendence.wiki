# Backend Users API

## TL;DR

- Real controller: `backend/src/users/users.controller.ts`.
- All users routes require JWT cookie auth.
- Public profile response never exposes email, password hash, or 2FA secrets.
- Editable public profile fields:
  - `username`
  - `bio`
- Avatar upload has a dedicated route:
  - `POST /api/users/me/avatar`

## Technical Contract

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

| Route | Method | Params / body | Response |
|---|---|---|---|
| `/api/users` | `GET` | optional `limit`, `offset`, `search` | public user list |
| `/api/users/leaderboard?sortBy=xp|wins|totalGames` | `GET` | optional sort | top 10 leaderboard |
| `/api/users/allAchievements` | `GET` | none | all achievement definitions |
| `/api/users/me/avatar` | `POST` | multipart field `avatar` | updated public user |
| `/api/users/by-username/:username` | `GET` | exact username | public user |
| `/api/users/:id/rank` | `GET` | numeric id | `{ rank, xp }` |
| `/api/users/:id/achievements` | `GET` | numeric id | unlocked achievements |
| `/api/users/:id/history` | `GET` | numeric id | persisted match history |
| `/api/users/:id` | `GET` | numeric id | public user |
| `/api/users/:id` | `PATCH` | `username?`, `bio?` | updated public user |

## Response Shapes

| Shape | Fields |
|---|---|
| Public user | `id`, `username`, `bio`, `avatar`, `wins`, `losses`, `draws`, `xp` |
| Authenticated user | public fields plus `email`, `isTwoFactorEnabled`, `hasPassword` |
| Leaderboard item | `id`, `username`, `xp`, `wins`, `totalGames` |
| History item | `id`, `date`, `result`, `myScore`, `oppScore`, `opponent` |

## Validation Rules

| Field | Rule | Real file |
|---|---|---|
| `username` | 3..20 chars, letters/numbers/underscore only | `backend/src/users/dto/update-user.dto.ts` |
| `bio` | max 180 chars | `backend/src/users/dto/update-user.dto.ts` |
| `limit` | integer, min 0, capped to 100 in service | `backend/src/users/dto/get-users-query.dto.ts` |
| `offset` | integer, min 0 | `backend/src/users/dto/get-users-query.dto.ts` |
| `search` | 1..50 chars, trimmed in service | `backend/src/users/dto/get-users-query.dto.ts` |
| avatar | PNG/JPEG/WebP, max 200 KB | `backend/src/users/avatar.constants.ts` |

## Authorization Rules

- `PATCH /api/users/:id` is self-only.
- The controller checks `req.user.sub !== id` and throws `ERR_USER_UPDATE_FORBIDDEN`.
- Avatar upload always uses the authenticated user id from the JWT.

## Current Limits

- Avatar data is stored as a base64 data URL in the `User.avatar` field.
- Avatar upload rate limit is in memory.
- `getUserByUsername()` uses exact username matching.

## Examples

```bash
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users?search=dummy&limit=10&offset=0"
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=totalGames"
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1/history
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
