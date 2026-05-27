# Routing & Connections

## TL;DR

- Dev browser URL: `http://127.0.0.1:1024`
- Prod-like browser URL: `https://<DOMAIN>:8443`
- Nginx routes:
  - `/` -> frontend
  - `/api/` -> backend, with `/api/` removed
  - `/socket.io/` -> backend Socket.IO
- Socket namespaces:
  - `/game`
  - `/chat`
  - `/presence`

## HTTP Request Flow

```mermaid
sequenceDiagram
    participant Browser
    participant Nginx
    participant Frontend
    participant Backend

    Browser->>Nginx: GET /profile
    Nginx->>Frontend: proxy /
    Frontend-->>Browser: React route

    Browser->>Nginx: GET /api/users
    Nginx->>Backend: GET /users
    Backend-->>Browser: JSON
```

## Proxy Rules

| Browser path | Real proxy file | Target | Notes |
|---|---|---|---|
| `/` | `proxy/nginx.dev.conf` | `frontend:5173` | Vite dev server |
| `/` | `proxy/nginx.conf` | `frontend:80` | Built frontend served by frontend Nginx |
| `/api/...` | both proxy files | `backend:3000` | `rewrite ^/api/(.*) /$1 break;` |
| `/socket.io/` | both proxy files | `backend:3000` | WebSocket upgrade headers enabled |

## Socket Connection Flow

```mermaid
flowchart LR
    Browser["Socket.IO client"] --> Proxy["/socket.io/"]
    Proxy --> Backend["backend:3000"]
    Backend --> Game["namespace /game"]
    Backend --> Chat["namespace /chat"]
    Backend --> Presence["namespace /presence"]
```

| Frontend file | Namespace | Connection |
|---|---|---|
| `frontend/src/pages/Game.tsx` | `/game` | `io(window.location.origin + "/game", { path: "/socket.io/", withCredentials: true })` |
| `frontend/src/components/BasicChat.tsx` | `/chat` | `io(window.location.origin + "/chat", { path: "/socket.io/", withCredentials: true })` |
| `frontend/src/services/presenceSocket.ts` | `/presence` | singleton presence socket |

## Networks

| Network | Defined in | Used by |
|---|---|---|
| `client-side` | `compose.yaml` | proxy, frontend, backend |
| `server-side` | `compose.yaml` | backend, db |

## CORS

| Mode | Real file | Allowed origins |
|---|---|---|
| Dev | `compose.dev.yaml` | `http://localhost:1024`, `http://${DOMAIN}:1024` |
| Prod | `compose.prod.yaml` | `https://127.0.0.1:8443`, `https://${DOMAIN}:8443` |

`backend/src/main.ts` reads `CORS_ORIGINS`, splits it by comma, and enables credentials.

## Current Limits

- Dev mode is HTTP only.
- Prod-like mode uses HTTPS with a self-signed certificate.
- If `DOMAIN` changes, OAuth URLs and CORS origins must match the new domain.

## Examples

```bash
curl -I http://127.0.0.1:1024
curl -I http://127.0.0.1:1024/api/api-docs
```

```bash
rg -n "location /api/|location /socket.io/" proxy/nginx.dev.conf proxy/nginx.conf
rg -n "namespace: '/game'|namespace: '/chat'|namespace: '/presence'" backend/src
```
