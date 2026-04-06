```mermaid
flowchart TD
    User([User / Browser])

    User -- "HTTP :1024 (dev)<br/>HTTP :8080 / HTTPS :8443 (prod)" --> Nginx

    subgraph ClientSide [Docker Network: client-side]
        direction TB
        Nginx{NGINX Reverse Proxy}
        Frontend[React Frontend<br/>Vite dev server]
    end

    Backend[NestJS Backend<br/>REST API + Socket.IO<br/>Bridge: client-side & server-side]

    subgraph ServerSide [Docker Network: server-side]
        direction TB
        Postgres[(PostgreSQL Database)]
    end

    Nginx -->|"Route /<br/>(frontend app)"| Frontend
    Nginx -->|"Route /api/<br/>rewrite then proxy to backend:3000"| Backend
    Nginx -->|"Route /socket.io/<br/>WebSocket upgrade to backend:3000"| Backend
    Backend -->|"Prisma / SQL queries"| Postgres

    style ClientSide fill:transparent,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5
    style ServerSide fill:transparent,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5

    style Nginx fill:transparent,stroke:#f5a623,stroke-width:2px
    style Frontend fill:transparent,stroke:#61dafb,stroke-width:2px
    style Backend fill:transparent,stroke:#ea2845,stroke-width:2px
    style Postgres fill:transparent,stroke:#336791,stroke-width:2px
```
