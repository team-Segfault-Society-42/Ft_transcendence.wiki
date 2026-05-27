# Troubleshooting

## TL;DR

- Start with:
  - `make ps`
  - `make logs-back`
  - `make logs-proxy`
  - `make logs-db`
- Dev URL:
  - `http://127.0.0.1:1024`
- Swagger URL:
  - `http://127.0.0.1:1024/api/api-docs`
- If config files are missing, run:
  - `make setup`

## Common Checks

| Problem | Check |
|---|---|
| site does not open | `make ps`, `make logs-proxy`, check port `1024` |
| API returns 404 | check `/api/` proxy rewrite and controller route |
| API returns 401 | check login/session cookies |
| socket does not connect | check `/socket.io/`, namespace, cookies, CORS |
| DB connection fails | check `make logs-db`, `make logs-back`, secrets |
| OAuth fails | check 42 redirect URI and `secrets/fortytwo_*` |
| prod HTTPS warning | expected with self-signed certificate |
| frontend route blank | check browser console and Vite logs |

## Logs

```bash
make ps
make logs
make logs-back
make logs-front
make logs-proxy
make logs-db
```

For prod-like stack:

```bash
make p-logs-back
make p-logs-front
make p-logs-proxy
make p-logs-db
```

## Reset Commands

| Command | What it does |
|---|---|
| `make down` | stops dev containers |
| `make downv` | stops dev and removes dev volumes |
| `make reset` | wipes dev volumes, rebuilds no-cache, starts dev |
| `make clean` | Docker prune for stopped/dangling resources |
| `make nuke` | removes stacks, volumes, images, env files, and secrets |

## Manual API Test

```bash
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
curl -i http://127.0.0.1:1024/api/hello
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"dummy0@mail.com","password":"Dummy123"}'
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/session
curl -i -b cookies.txt http://127.0.0.1:1024/api/users
```

## Common Questions

| Question | Answer |
|---|---|
| Why does `/api/auth/session` return `authenticated: false` instead of 401? | It is public by design so the frontend can check session silently. |
| Why does `/api/auth/me` return 401 before login? | It is protected and requires `access_token`. |
| Why does the frontend use `/api/...` instead of backend port `3000`? | Nginx is the public entry point and proxies `/api/` to backend. |
| Why does socket code use `/socket.io/` and `/game`? | `/socket.io/` is the transport path; `/game` is the namespace. |
| Why does live game vanish after restart? | Active games are stored in backend memory. |
| Why is HTTPS warning shown in prod-like mode? | The proxy generates a self-signed certificate. |

## To Verify After UI Changes

- Open the app in Chrome.
- Check browser console for errors.
- Test mobile width and desktop width.
- Login and logout.
- Open `/privacy` and `/terms`.
- Start a game from `/play`.
- Open a second browser/profile to join.
- Open `/spectate` as a third user.
- Test friends page and chat drawer.

## Current Limits

- No automated browser smoke test is documented here yet.
- Some checks need multiple users or browser profiles because cookies identify the logged-in user.
