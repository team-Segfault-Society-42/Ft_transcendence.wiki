# Setup and Secrets

## How setup works

The project uses a Makefile-driven setup. Running any build target (`make up`, `make build`, `make no-cache`) automatically checks that all required files exist. If anything is missing it runs the default setup without prompting — the stack cannot start without these files so there is nothing to decide.

Running `make setup` directly gives you the same flow on demand. Use it to reconfigure `DOMAIN` or reload credentials at any time.

---

## Dev setup — fresh clone

### 1. Run setup

```bash
make setup
```

This will:
- Create `.env` from `.env.example` with safe defaults
- Create all required secret files in `secrets/`
- Ask whether you want to configure for local LAN access — enter `y` to use your machine's LAN IP as `DOMAIN`, or `n` to keep the default `127.0.0.1`

### 2. Add your 42 OAuth credentials

Open `.env` and fill in your credentials from [api.intra.42.fr](https://api.intra.42.fr):

```bash
FORTYTWO_CLIENT_ID=your-uid-here
FORTYTWO_CLIENT_SECRET=your-secret-here
```

`make setup` copies the OAuth redirect URLs from `.env.example` as-is (`http://localhost:1024/...`).
For the OAuth flow to work, these **must match exactly** what is registered in your 42 API app.

> **Coming soon:** `make setup` will auto-compute the correct redirect URLs from your `DOMAIN`.
> For now, if you changed `DOMAIN` (e.g. to a LAN IP), update the three `FORTYTWO_*` URL vars in `.env` to match, and register the new URL in your 42 app.
> Multiple redirect URIs are allowed on a single 42 app — register one per IP/domain you use.

### 3. Start the stack

```bash
make up
```

The app is available at `http://<DOMAIN>:1024`.

---

## Prod setup — fresh clone

### 1. Run setup

```bash
make setup
```

When prompted for LAN setup, enter `y` to use your machine's LAN IP as `DOMAIN`, or `n` to keep the default `127.0.0.1`

### 2. Update OAuth URLs for HTTPS

`make setup` copies dev-default URLs (`http://localhost:1024/...`). For prod, update the three OAuth URL vars in `.env` to use HTTPS and port 8443:

```bash
FORTYTWO_REDIRECT_URI=https://<DOMAIN>:8443/api/auth/42/callback
FRONTEND_OAUTH_SUCCESS_URL=https://<DOMAIN>:8443/
VITE_OAUTH_42_START_URL=https://<DOMAIN>:8443/api/auth/42
```

> **Coming soon:** `make p-setup` will handle this automatically.

### 3. Add your 42 OAuth credentials

Same as dev — fill in `FORTYTWO_CLIENT_ID` and `FORTYTWO_CLIENT_SECRET` in `.env`.
Register the `https://` redirect URI in your 42 app if you haven't already.
>**Coming soon:** `make p-setup` will automatically grab these from `docs/oauth-credentials.conf` and generate the necessary secrets instead of passing them as environment variables.

### 4. Start the stack

```bash
make prod
```

The app is available at `https://<DOMAIN>:8443`.
The proxy generates a self-signed TLS cert at build time using `DOMAIN`. Browsers will warn on first visit — expected for a self-signed cert.

---

## Secrets

Secret files live in `secrets/` and are mounted into containers at `/run/secrets/<name>`.

| File | Used by | Default |
| --- | --- | --- |
| `secrets/backend_pw.txt` | Database (backend user password) | `changeme` |
| `secrets/postgres_root_pw.txt` | Database (superuser password) | `changeme` |
| `secrets/jwt_secret.txt` | Backend (JWT signing) | `jwt-changeme` |
| `secrets/database_url.txt` | Backend (Prisma connection string) | `postgresql://backend_user:changeme@db:5432/transcendence?schema=public` |
| `FORTYTWO_CLIENT_ID` | OAuth 2 | **Coming soon** |
| `FORTYTWO_CLIENT_SECRET` | OAuth 2 | **Coming soon** |

> **Note:** `make setup` creates all of these with defaults. Change values directly in the files.

---

## Environment variables

| Variable | Description | Set by |
| --- | --- | --- |
| `DOMAIN` | Host IP or domain for the stack | `make setup` (LAN prompt) |
| `POSTGRES_VERSION` | PostgreSQL image tag | `make setup` default |
| `POSTGRES_DB` | Database name | `make setup` default |
| `POSTGRES_USER` | Database superuser | `make setup` default |
| `BACKEND_USER` | Restricted backend user | `make setup` default |
| `JWT_SECRET` | JWT signing secret (dev only — prod uses secret file) | `make setup` default |
| `FORTYTWO_CLIENT_ID` | 42 API app UID | Manual |
| `FORTYTWO_CLIENT_SECRET` | 42 API app secret | Manual |
| `FORTYTWO_REDIRECT_URI` | OAuth callback URL sent to 42 | Copied from `.env.example` |
| `FRONTEND_OAUTH_SUCCESS_URL` | Redirect target after successful login | Copied from `.env.example` |
| `VITE_OAUTH_42_START_URL` | Frontend login button URL | Copied from `.env.example` |

---

## Useful commands

| Command | Description | Prod variant? |
| --- | --- | --- |
| `make` | Lists all commands, a description of what they do and their scope (dev/prod) | — |
| `make setup` | Create/overwrite `.env` and secrets with defaults | ✗ |
| `make up` | Build and start the dev stack | (use `make prod`) |
| `make prod` | Build and start the prod stack | — |
| `make down` | Stop the stack | ✓ |
| `make re` | Stop → rebuild → restart | ✗ |
| `make reset` | Stop + remove volumes → full no-cache rebuild → restart | ✗ |
| `make build` | Build images without starting | ✗ |
| `make no-cache` | Rebuild images with `--no-cache` | ✗ |
| `make clean` | Remove stopped containers, dangling images, build cache | — |
| `make nuke` | Full wipe: containers, volumes, images, `.env`, secrets | — |
| `make logs` | Stream logs for all containers | ✓ |
| `make ps` | Show running containers | ✓ |
| `make info` | Docker disk usage | — |

> Prod variants follow the `p-` prefix convention — e.g. `make down` → `make p-down`, `make logs` → `make p-logs`.
