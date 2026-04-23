# Infra Files and their Roles

| File | Purpose |
|---|---|
| `make/setup.mk` | Declares all defaults — edit this to add/change vars and secrets |
| `.env.example` | Template for prod `.env` — only non-sensitive, shared vars |
| `compose.yaml` | Base config for all environments — secrets declarations and mounts |
| `compose.dev.yaml` | Dev overrides — dev-only env vars go here |
| `compose.prod.yaml` | Prod overrides — prod-only config goes here |
| `secrets/` | Secret files on disk — never commit these |
| `docs/oauth-credentials.conf` | **Coming soon** — never commit this |