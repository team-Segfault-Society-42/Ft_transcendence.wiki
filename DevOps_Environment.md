# DevOps & Environment

## 1. Introduction

This document explains how the project is run, configured, and deployed.

It focuses on:

- Docker-based infrastructure
- nginx reverse proxy behavior
- environment variables
- development vs production differences

This is important for understanding how the backend behaves outside of code.

---

## 2. Infrastructure Overview

```mermaid
flowchart LR
	client["Client"] --> nginx["nginx"]
	nginx --> frontend["Frontend (React)"]
	nginx --> backend["Backend (NestJS)"]
	backend --> db[("PostgreSQL")]
```

---

## 3. Docker Architecture

The project runs using Docker Compose.

### Services

- frontend
- backend
- nginx
- postgres

### Start the project

```bash
docker compose up --build
```

### Key idea

- Each service runs in isolation
- Communication happens via Docker network

---

## 4. nginx Reverse Proxy

nginx is responsible for routing:

```mermaid
flowchart LR
	client --> nginx
	nginx --> frontend
	nginx --> backend
```

### Behavior

- `/api/*` → backend
- everything else → frontend

### Why nginx is used

- separates frontend and backend
- allows a single entry point
- prepares for HTTPS in production

---

## 5. Environment Variables

Environment variables are stored in:

- `.env`
- `.env.example`

They control:

- database connection
- JWT configuration
- runtime behavior

---

## 6. Environment Separation (Important)

The project uses **Docker Compose override files**:

- `compose.yaml` → base configuration
- `compose.dev.yaml` → development overrides
- `compose.prod.yaml` → production overrides

### Key Idea

- Same variable names
- Different values per environment
- No need to manually switch `.env`

This allows:

- clean separation between environments
- safer configuration management
- no manual file editing


---

## 7. Cookie Security (Important)

Authentication cookies behave differently depending on environment.

### Problem

In development:

```ts
secure: false
```

is required because HTTP is used.

---

### Solution

Use environment-based configuration:

```ts
secure: process.env.NODE_ENV === 'production'
```

---

### Why this matters

| Environment | Cookie Behavior |
|------------|---------------|
| development | works over HTTP |
| production  | requires HTTPS |

This ensures:

- local development works
- production is secure

---


## 8. Database Configuration

Database connection is defined via environment variables.

Example:

```env
DATABASE_URL=postgresql://user:password@db:5432/database
```

---

## 9. Prisma Integration

Prisma reads the database configuration from environment variables.

Flow:

```mermaid
flowchart LR
	env[".env"] --> prisma["Prisma"]
	prisma --> db["PostgreSQL"]
```

---

## 10. Development vs Production

### Development

- HTTP
- hot reload
- debug logs
- insecure cookies allowed

### Production

- HTTPS required
- secure cookies
- optimized build
- stable containers

---

## 11. Future Improvements

- HTTPS with SSL certificates
- CI/CD pipeline
- automated deployments
- container health checks

---

## 12. Summary

The DevOps layer ensures:

- reproducible environment via Docker
- clear routing via nginx
- secure configuration via environment variables
- safe authentication behavior across environments

This connects infrastructure decisions with backend behavior.

---

## 13. Sources

### Docker
- Docker Docs: https://docs.docker.com/

### Docker Compose
- Compose Docs: https://docs.docker.com/compose/

### nginx
- nginx Reverse Proxy: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

### Environment Config
- Twelve-Factor App: https://12factor.net/config

---

## 14. Notes on Sources

- Docker and Compose docs used for service orchestration.
- nginx docs used for routing.
- Twelve-factor principles used for environment configuration design.
