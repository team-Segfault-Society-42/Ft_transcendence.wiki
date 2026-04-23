# API Testing

## TL;DR

- Use the real stack commands:
  - `make setup`
  - `make up`
- Browser-facing base URL in dev: `http://127.0.0.1:1024`
- Save cookies with `curl -c cookies.txt` before testing protected routes
- Real supported users routes:
  - `GET /api/users`
  - `GET /api/users/:id`
  - `PATCH /api/users/:id`
  - `GET /api/users/leaderboard?sortBy=wins|xp`
- Do not test removed or missing routes:
  - no `POST /api/users`
  - no `GET /api/users/:id/history`

## Technical Contract

| Step | Command target | Why |
|---|---|---|
| Generate local files | `make setup` | Creates `.env` and `secrets/*` |
| Start dev stack | `make up` | Runs `compose.yaml` + `compose.dev.yaml` |
| Check containers | `make ps` | Shows current services |
| Check logs | `make logs-back` | Backend errors first |

| Test | Route | Auth | Expected |
|---|---|---|---|
| Register | `POST /api/auth/register` | Public | `201` + safe user object |
| Login | `POST /api/auth/login` | Public | `201` + `Set-Cookie` |
| Current user | `GET /api/auth/me` | cookie required | `200` + safe user object |
| Logout | `POST /api/auth/logout` | Public | `201` + cookie cleared |
| Users list | `GET /api/users` | cookie required | `200` + array |
| User by id | `GET /api/users/:id` | cookie required | `200` or `404` |
| Update user | `PATCH /api/users/:id` | cookie required | `200` or `400/409/404` |
| Leaderboard | `GET /api/users/leaderboard?sortBy=xp` | cookie required | `200` + top 10 |
| Create game | `POST /api/game/create` | cookie required | `201` + `{ "gameId": "uuid" }` |
| Swagger | `GET /api/api-docs` | Public | `200` Swagger UI |

| Do not test this as working | Why |
|---|---|
| `POST /api/users` | Route is not in `backend/src/users/users.controller.ts` |
| `GET /api/users/:id/history` | Frontend calls it, backend does not expose it |

## Examples

```bash
make setup
make up
make ps
```

```bash
curl -i -X POST http://127.0.0.1:1024/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret123","username":"nico42"}'

curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret123"}'

curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/me
curl -i -X POST http://127.0.0.1:1024/api/auth/logout
```

```bash
curl -i -b cookies.txt http://127.0.0.1:1024/api/users
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=wins"

curl -i -b cookies.txt -X PATCH http://127.0.0.1:1024/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"bio":"updated","avatar":"/default.png"}'
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/game/create
curl -i http://127.0.0.1:1024/api/api-docs
```
