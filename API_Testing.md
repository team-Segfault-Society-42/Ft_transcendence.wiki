# API Testing

## TL;DR

- Start the real dev stack:
  - `make setup`
  - `make up`
- Dev base URL:
  - `http://127.0.0.1:1024`
- Save cookies with:
  - `curl -c cookies.txt`
- Reuse cookies with:
  - `curl -b cookies.txt`
- Swagger UI:
  - `http://127.0.0.1:1024/api/api-docs`

## Basic Flow

| Step | Command target | Why |
|---|---|---|
| Generate local files | `make setup` | creates `.env.dev`, `.env.prod`, and `secrets/*` |
| Start dev stack | `make up` | runs `compose.yaml` + `compose.dev.yaml` |
| Check containers | `make ps` | shows current services |
| Check backend logs | `make logs-back` | backend/API errors |
| Check proxy logs | `make logs-proxy` | routing errors |

## Route Smoke Tests

| Test | Route | Auth | Expected |
|---|---|---|---|
| Backend hello | `GET /api/hello` | Public | `200` |
| Swagger | `GET /api/api-docs` | Public | Swagger UI |
| Register | `POST /api/auth/register` | Public | user + `Set-Cookie` |
| Login | `POST /api/auth/login` | Public | login result + `Set-Cookie` |
| Session | `GET /api/auth/session` | Public | `{ authenticated, user }` |
| Current user | `GET /api/auth/me` | cookie required | current user |
| Users list | `GET /api/users` | cookie required | public users |
| Friends status | `GET /api/friends/status` | cookie required | friend status list |
| Leaderboard | `GET /api/users/leaderboard?sortBy=xp` | cookie required | top 10 |
| Create game | `POST /api/game/create` | cookie required | `{ gameId }` |
| Live games | `GET /api/game/liveGames` | cookie required | waiting/playing lists |

## Examples

```bash
make setup
make up
make ps
```

```bash
curl -i http://127.0.0.1:1024/api/hello
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
curl -i -X POST http://127.0.0.1:1024/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123","username":"nico42"}'
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123"}'

curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/session
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/me
```

```bash
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users?search=dummy&limit=5"
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=wins"
curl -i -b cookies.txt http://127.0.0.1:1024/api/friends/status
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/game/create
curl -i -b cookies.txt http://127.0.0.1:1024/api/game/liveGames
```

## Current Limits

- Socket events are easier to test from the browser than with curl.
- Some flows need two logged-in users, for example joining a game or accepting a friend request.
