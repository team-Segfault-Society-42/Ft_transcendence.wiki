```mermaid
graph TD
    %% -- User Entry --
    User([User / Browser])
    
    %% -- Routing & Connections --
    User -- "Port 1024 (HTTP)" --> Nginx
    Nginx -->|"Route /<br/>(client-side)"| React
    Nginx -->|"Route /api<br/>(client-side)"| NestJS
    NestJS -->|"SQL Queries<br/>(server-side)"| Postgres

    %% -- Exposed Network Zone --
    subgraph ClientSide [Docker Network: client-side]
        direction TB
        Nginx{NGINX Reverse Proxy}
        React[React Frontend]
    end

    %% -- Backend Bridge --
    NestJS[NestJS Backend<br/>🌐 Bridge: client & server]

    %% -- Protected Network Zone --
    subgraph ServerSide [Docker Network: server-side]
        Postgres[(PostgreSQL Database)]
    end

    %% -- Dark Mode GitHub Styling --
    style ClientSide fill:transparent,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5
    style ServerSide fill:transparent,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5
    
    style Nginx fill:transparent,stroke:#f5a623,stroke-width:2px
    style React fill:transparent,stroke:#61dafb,stroke-width:2px
    style NestJS fill:transparent,stroke:#ea2845,stroke-width:2px
    style Postgres fill:transparent,stroke:#336791,stroke-width:2px
```