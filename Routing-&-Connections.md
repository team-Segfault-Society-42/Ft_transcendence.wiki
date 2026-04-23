# Routing & Connections

## TL;DR

- Dev browser URL: `http://127.0.0.1:1024`
- Prod browser URL: `https://<DOMAIN>:8443`
- Proxy rules:
  - `/` -> frontend
  - `/api/` -> backend, with `/api/` removed before NestJS sees the path
  - `/socket.io/` -> backend Socket.IO
- Frontend socket client uses:
  - `io(window.location.origin, { path: "/socket.io/", transports: ["websocket"], withCredentials: true })`

## Technical Contract

```mermaid
flowchart TD
    User([Browser])
    User --> Proxy["proxy/nginx*.conf"]
    Proxy --> Frontend["frontend container"]
    Proxy --> Backend["backend container"]
    Backend --> Postgres["db container"]
```

| Browser path | Real proxy file | Target | Notes |
|---|---|---|---|
| `/` | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | frontend | Dev -> `frontend:5173`, Prod -> `frontend:80` |
| `/api/...` | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | backend | `rewrite ^/api/(.*) /$1 break;` |
| `/socket.io/` | `proxy/nginx.dev.conf`, `proxy/nginx.conf` | backend | WebSocket upgrade enabled, `proxy_read_timeout 3600` |

| Network | Defined in | Used by |
|---|---|---|
| `client-side` | `compose.yaml` | proxy, frontend, backend |
| `server-side` | `compose.yaml` | backend, db |

| Current frontend source | Real file | Current behavior |
|---|---|---|
| HTTP client | `frontend/src/services/api.ts` | `baseURL: "/api/"`, `withCredentials: true` |
| Socket client | `frontend/src/pages/Game.tsx` | connects to `window.location.origin` and `path: "/socket.io/"` |

## Examples

```bash
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```ts
import { io } from "socket.io-client";

const client = io(window.location.origin, {
  path: "/socket.io/",
  transports: ["websocket"],
  withCredentials: true,
});
```

```bash
rg -n "location /api/|location /socket.io/" proxy/nginx.dev.conf proxy/nginx.conf
```
