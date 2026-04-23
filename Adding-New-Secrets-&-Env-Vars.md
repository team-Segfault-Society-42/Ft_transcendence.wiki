# Adding New Secrets & Env Vars

## TL;DR

- Choose one of these paths:
  - shared non-sensitive value -> `.env.example` + `make/setup.mk`
  - dev-only value -> `make/setup.mk` + `compose.dev.yaml`
  - runtime secret file -> `make/setup.mk` + `compose.yaml` + service secret mount
- If backend code needs `process.env.MY_KEY`, make sure the backend container really receives it
- If backend code should read a Docker secret as an env var at runtime, also update `backend/docker-entrypoint.sh`

## Technical Contract

| You need | Edit these files | Notes |
|---|---|---|
| Shared non-sensitive env var used in dev and prod | `.env.example`, `make/setup.mk`, maybe `compose.dev.yaml` and `compose.prod.yaml` | put placeholder in `.env.example`, default in `DEFAULT_ENV_VARS` |
| Dev-only env var | `make/setup.mk`, `compose.dev.yaml` | add to `DEV_ONLY_ENV_VARS`, then pass to the right service in dev compose |
| Secret file mounted into container | `make/setup.mk`, `compose.yaml` | add to `DEFAULT_SECRETS`, `REQUIRED_FILES`, top-level `secrets`, and service `secrets:` block |
| Backend code needs secret as `process.env.X` | `backend/docker-entrypoint.sh` too | read `/run/secrets/<name>` and export it before app start |

| Current project pattern | Real file |
|---|---|
| generated env defaults | `make/setup.mk` |
| generated secret files | `make/setup.mk` |
| shared secret declarations | `compose.yaml` |
| dev service env injection | `compose.dev.yaml` |
| prod service env injection | `compose.prod.yaml` |
| backend runtime export from secrets | `backend/docker-entrypoint.sh` |

## Examples

```text
Goal: add GOOGLE_CLIENT_ID as a shared non-sensitive env var
1. Add placeholder to .env.example
2. Add default to DEFAULT_ENV_VARS in make/setup.mk if you want one
3. Pass it to backend in compose.dev.yaml and compose.prod.yaml
4. Read process.env.GOOGLE_CLIENT_ID in backend code
```

```text
Goal: add GOOGLE_CLIENT_SECRET as a secret file
1. Add google_client_secret.txt=changeme to DEFAULT_SECRETS in make/setup.mk
2. Add $(SECRETS_DIR)google_client_secret.txt to REQUIRED_FILES
3. Add secret declaration to compose.yaml
4. Mount that secret on backend in compose.yaml
5. Export GOOGLE_CLIENT_SECRET from backend/docker-entrypoint.sh
6. Read process.env.GOOGLE_CLIENT_SECRET in backend code
```

```bash
rg -n "DEFAULT_ENV_VARS|DEV_ONLY_ENV_VARS|DEFAULT_SECRETS|REQUIRED_FILES" make/setup.mk
rg -n "secrets:|environment:" compose.yaml compose.dev.yaml compose.prod.yaml
```
