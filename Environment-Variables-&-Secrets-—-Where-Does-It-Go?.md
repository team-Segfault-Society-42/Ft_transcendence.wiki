# Environment Variables & Secrets — Where Does It Go?

There are three places a variable or secret can live, and the rule for choosing is simple:

> **Is it sensitive, or only needed in dev?** → dev-only env var or secret file.
> **Does prod need it, and is it safe to commit a placeholder?** → `.env.example`.

---

## The Three Categories

### 1. Shared `.env` Variables — `DEFAULT_ENV_VARS` in `make/setup.mk`

Non-sensitive variables that are needed in **both dev and prod**. A placeholder with a sensible default lives in `.env.example` so that prod can override it at deploy time.

Examples: `POSTGRES_VERSION`, `POSTGRES_DB`, `POSTGRES_USER`, `BACKEND_USER`

To add one:
1. Add the variable to `.env.example` with a descriptive placeholder/example value
2. Add a `KEY=default_value` entry to `DEFAULT_ENV_VARS` in `make/setup.mk` — this is the value `make setup` will apply automatically for dev

---

### 2. Dev-Only `.env` Variables — `DEV_ONLY_ENV_VARS` in `make/setup.mk`

Variables that are **sensitive or dev-specific** and must never appear in `.env.example` (and therefore never in prod's environment unless explicitly set there). They are prepended to `.env` by `make setup` but have no entry in `.env.example`.

Examples: `JWT_SECRET`, `DATABASE_URL`, `BACKEND_PW`

To add one:
1. Add a `KEY=default_value` entry to `DEV_ONLY_ENV_VARS` in `make/setup.mk`
2. Add it to the `environment:` block of the relevant service in `compose.dev.yaml`
3. **Do not** add it to `.env.example` or `compose.yaml`

---

### 3. Secret Files — `DEFAULT_SECRETS` in `make/setup.mk`

Passwords and tokens that the backend reads from `/run/secrets/<name>` at runtime rather than from env vars. Docker mounts these from `secrets/<name>.txt` on the host. This is the most secure option — the value is never exposed as a plain environment variable in prod.

Examples: `backend_pw.txt`, `postgres_root_pw.txt`, `jwt_secret.txt`

To add one:
1. Add a `filename.txt=default_value` entry to `DEFAULT_SECRETS` in `make/setup.mk`
2. Add `$(SECRETS_DIR)filename.txt` to `REQUIRED_FILES` in `make/setup.mk`
3. Declare it in the top-level `secrets:` block of `compose.yaml`:
   ```yaml
   secrets:
     my_secret:
       file: ./secrets/my_secret.txt
   ```
4. Mount it in the relevant service(s) in `compose.yaml`:
   ```yaml
   services:
     backend:
       secrets:
         - my_secret
   ```
   The service can then read it at `/run/secrets/my_secret`.

---

## Quick Decision Table

| Question | Yes → | No → |
|---|---|---|
| Is it sensitive (password, token, key)? | Secret file | Keep going |
| Is it only needed in dev / would expose internals in prod? | Dev-only env var + `compose.dev.yaml` | Keep going |
| Does prod need it and is a placeholder safe to commit? | `DEFAULT_ENV_VARS` + `.env.example` | Re-examine |

---

## Files at a Glance

| File | Purpose |
|---|---|
| `make/setup.mk` | Declares all defaults — edit this to add/change vars and secrets |
| `.env.example` | Template for prod `.env` — only non-sensitive, shared vars |
| `compose.yaml` | Base config for all environments — secrets declarations and mounts |
| `compose.dev.yaml` | Dev overrides — dev-only env vars go here |
| `compose.prod.yaml` | Prod overrides — prod-only config goes here |
| `secrets/` | Secret files on disk — never commit these |
