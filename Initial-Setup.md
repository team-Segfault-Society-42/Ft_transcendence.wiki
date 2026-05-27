# Initial Setup

## TL;DR

- Fresh dev setup:
  - `make setup`
  - check `oauth-credentials.conf` if you want 42 OAuth
  - `make up`
  - open `http://127.0.0.1:1024`
- Fresh prod-like setup:
  - `make setup`
  - check `.env.prod` URLs and 42 OAuth callback
  - `make prod`
  - open `https://127.0.0.1:8443`

## Setup Flow

```mermaid
flowchart LR
    Clone["clone repo"] --> OAuth["optional: create oauth-credentials.conf"]
    OAuth --> Setup["make setup"]
    Setup --> Dev["make up"]
    Setup --> Prod["make prod"]
    Dev --> OpenDev["http://DOMAIN:1024"]
    Prod --> OpenProd["https://DOMAIN:8443"]
```

## What `make setup` Creates

| Generated file | Source |
|---|---|
| `.env.dev` | `.env.dev.example` + defaults from `make/setup.mk` |
| `.env.prod` | `.env.prod.example` + defaults from `make/setup.mk` |
| `secrets/backend_pw.txt` | `DEFAULT_SECRETS` in `make/setup.mk` |
| `secrets/postgres_root_pw.txt` | `DEFAULT_SECRETS` in `make/setup.mk` |
| `secrets/jwt_secret.txt` | `DEFAULT_SECRETS` in `make/setup.mk` |
| `secrets/fortytwo_client_id.txt` | default value or `oauth-credentials.conf` |
| `secrets/fortytwo_client_secret.txt` | default value or `oauth-credentials.conf` |

## 42 OAuth Setup

Use `oauth-credentials.conf.example` as the template:

```bash
cp oauth-credentials.conf.example oauth-credentials.conf
```

Fill:

```env
FORTYTWO_CLIENT_ID=your_client_id_here
FORTYTWO_CLIENT_SECRET=your_client_secret_here
```

Then run:

```bash
make setup
```

The Makefile copies those values into:

- `secrets/fortytwo_client_id.txt`
- `secrets/fortytwo_client_secret.txt`

## Redirect URLs

| Mode | 42 redirect URI |
|---|---|
| Dev | `http://127.0.0.1:1024/api/auth/oauth/42/callback` |
| Prod-like | `https://127.0.0.1:8443/api/auth/oauth/42/callback` |

If you choose a LAN IP as `DOMAIN`, replace `127.0.0.1` with that IP in the 42 application settings.

## Current Limits

- `make setup` can overwrite generated env and secret files.
- The OAuth credential helper only handles 42 client id and client secret.
- Production-like HTTPS uses a self-signed certificate.

## Examples

```bash
make setup
make up
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
make prod
curl -I http://127.0.0.1:8080
curl -Ik https://127.0.0.1:8443
```
