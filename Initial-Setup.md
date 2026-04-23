# Initial Setup

## TL;DR

- Fresh clone, dev:
  - `make setup`
  - fill 42 OAuth values in `.env`
  - `make up`
  - open `http://<DOMAIN>:1024`
- Fresh clone, prod:
  - `make setup`
  - switch OAuth URLs in `.env` to `https://<DOMAIN>:8443/...`
  - `make prod`
  - open `https://<DOMAIN>:8443`
- Files created by `make setup` come from `make/setup.mk`

```mermaid
flowchart LR
    A[git clone] --> B[make setup]
    B --> C[Fill .env\nFORTYTWO_CLIENT_ID\nFORTYTWO_CLIENT_SECRET]
    C --> D[make up]
    D --> E[open browser\nhttp://DOMAIN:1024]
```

> Get your 42 OAuth credentials at: **https://profile.intra.42.fr/oauth/applications**
> Create a new application, set the redirect URI to `http://127.0.0.1:1024/api/auth/42/callback`.

## Technical Contract

| Step | Real file | What happens |
|---|---|---|
| Generate local config | `make/setup.mk` | Creates `.env` and `secrets/*` if missing |
| Shared defaults | `.env.example` + `make/setup.mk` | `.env.example` is copied, then defaults are replaced |
| Dev-only values | `make/setup.mk` `DEV_ONLY_ENV_VARS` | Prepended to `.env` |
| Secret files | `make/setup.mk` `DEFAULT_SECRETS` | `secrets/backend_pw.txt`, `secrets/postgres_root_pw.txt`, `secrets/jwt_secret.txt`, `secrets/database_url.txt` |
| LAN prompt | `make/setup.mk` | Replaces `DOMAIN` with your LAN IP if you answer `y` |

| Generated file | Current default after `make setup` |
|---|---|
| `.env` | contains `BACKEND_PW`, `JWT_SECRET`, `DOMAIN`, `POSTGRES_VERSION`, `POSTGRES_DB`, `POSTGRES_USER`, `BACKEND_USER`, `FORTYTWO_*` placeholders |
| `secrets/backend_pw.txt` | `changeme` |
| `secrets/postgres_root_pw.txt` | `changeme` |
| `secrets/jwt_secret.txt` | `jwt-changeme` |
| `secrets/database_url.txt` | `postgresql://backend_user:changeme@db:5432/transcendence?schema=public` |

| Mode | Values you must fix manually in `.env` |
|---|---|
| Dev | `FORTYTWO_CLIENT_ID`, `FORTYTWO_CLIENT_SECRET` |
| Dev with custom `DOMAIN` | `FORTYTWO_REDIRECT_URI`, `FRONTEND_OAUTH_SUCCESS_URL`, `VITE_OAUTH_42_START_URL` |
| Prod | same 42 values, but URLs must use `https://<DOMAIN>:8443/...` |

## Examples

```bash
make setup
```

```env
FORTYTWO_CLIENT_ID=your-42-client-id
FORTYTWO_CLIENT_SECRET=your-42-client-secret
FORTYTWO_REDIRECT_URI=http://127.0.0.1:1024/api/auth/42/callback
FRONTEND_OAUTH_SUCCESS_URL=http://127.0.0.1:1024/
VITE_OAUTH_42_START_URL=http://127.0.0.1:1024/api/auth/42
```

```bash
make up
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```env
FORTYTWO_REDIRECT_URI=https://127.0.0.1:8443/api/auth/42/callback
FRONTEND_OAUTH_SUCCESS_URL=https://127.0.0.1:8443/
VITE_OAUTH_42_START_URL=https://127.0.0.1:8443/api/auth/42
```
