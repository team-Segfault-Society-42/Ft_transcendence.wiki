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