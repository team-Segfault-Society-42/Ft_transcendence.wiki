# Architecture Overview

## 1. Introduction

This document provides a high-level overview of the system architecture of the ft_transcendence project.

The goal is to give a clear understanding of:

- How the different components interact
- How requests flow through the system
- How the backend, database, and frontend are connected
- Where each subsystem (authentication, game, API) fits

This page serves as the **entry point for technical understanding** of the project.

---

## 2. High-Level Architecture

The application follows a standard web architecture with a reverse proxy and containerized services:

```mermaid
flowchart LR
	Client["Browser / Client"]
	nginx["nginx Reverse Proxy"]
	frontend["Frontend (React)"]
	backend["Backend (NestJS)"]
	db[("PostgreSQL Database")]

	Client --> nginx
	nginx --> frontend
	nginx --> backend
	backend --> db
```

### Explanation

- **Client (Browser)**  
  The user interacts with the application through a web browser.

- **nginx (Reverse Proxy)**  
  - Routes incoming traffic
  - Handles `/api` requests → backend
  - Serves frontend application
  - Prepares the system for HTTPS in production

- **Frontend (React)**  
  - Handles UI and user interaction
  - Sends HTTP requests to backend API
  - Displays game, user data, and state

- **Backend (NestJS)**  
  - Core application logic
  - Authentication system (JWT, OAuth)
  - API endpoints (users, auth, game)
  - Communicates with database via Prisma

- **Database (PostgreSQL)**  
  - Stores persistent data (users, game data, etc.)

---

## 3. Containerized Infrastructure

The project uses Docker Compose to orchestrate services.

```mermaid
flowchart TB
	subgraph docker_stack["Docker"]
		nginx["nginx"]
		frontend["frontend"]
		backend["backend"]
		db[("PostgreSQL")]
	end

	Client["Browser / Client"] --> nginx
	nginx --> frontend
	nginx --> backend
	backend --> db
```

### Key Points

- Each service runs in its own container
- The system can be started with:

```bash
docker compose up --build
```

- Environment variables are managed via `.env`

---

## 4. Backend Request Flow

All backend requests follow a structured flow:

```mermaid
flowchart LR
	Client["Browser / Client"] --> nginx["nginx"] --> backend["Backend"]

	subgraph nest_backend["Backend (NestJS)"]
		guard["Auth Guard"]
		controller["Controller"]
		service["Service"]
		prisma["Prisma"]
	end

	backend --> guard --> controller --> service --> prisma --> db[("Database")]
```

### Flow Explanation

1. Request arrives at nginx
2. Routed to backend (`/api`)
3. **Guard** checks authentication (JWT)
4. **Controller** receives request
5. **Service** processes logic
6. **Prisma** queries database
7. Response sent back to client

---

## 5. Authentication Placement

Authentication is handled entirely in the backend layer.

```mermaid
flowchart LR
	Client["Browser / Client"] --> nginx["nginx"] --> backend["Backend"]

	subgraph auth_flow["Auth Flow"]
		cookie["HttpOnly Cookie"]
		guard["JwtAuthGuard"]
		controller["Controller"]
	end

	backend --> cookie --> guard --> controller
```

### Key Concepts

- JWT is stored in an **HttpOnly cookie**
- Browser automatically sends cookie
- `JwtAuthGuard` validates user
- Protected routes require valid authentication

Detailed implementation is described in:

👉 `Authentication.md`

---

## 6. API Layer

The backend exposes REST endpoints:

- `/auth/*` → authentication
- `/users/*` → user management
- `/game/*` → game logic

All API routes are accessed via:

```
/api/...
```

Handled through nginx routing.

---

## 7. Database Layer

- PostgreSQL is used as the main database
- Prisma is used as ORM
- Structured schema (User, Game, etc.)

Detailed schema and relations are described in:

👉 `Database Architecture.md`

---

## 8. Game System (High-Level)

The game system is part of the backend + frontend interaction.

At a high level:

```mermaid
flowchart LR
	player1["Player 1"] --> frontend["Frontend"]
	player2["Player 2"] --> frontend
	frontend --> backend["Backend"]
	backend --> game_state[("Game State")]
```

### Notes

- Game logic is progressively being moved to backend
- Frontend handles rendering and interaction
- Backend ensures game integrity and rules

Detailed implementation is documented in the game-specific wiki pages.

---

## 9. Environment & Configuration

The system behavior depends on environment variables:

- `.env` (local development)
- `.env.example` (reference)

Example:

```env
NODE_ENV=development
```

Used for:
- cookie security (`secure`)
- runtime configuration
- service behavior

Detailed explanation:

👉 `Environment Variables & Secrets.md`

---

## 10. Design Principles

The architecture follows these principles:

### Separation of Concerns
- Frontend ≠ Backend ≠ Database
- Each layer has a clear responsibility

### Security First
- JWT validation via guards
- HttpOnly cookies
- OAuth integration

### Modularity
- NestJS modules (auth, users, game)
- Extendable system

### Containerization
- Full system reproducible via Docker
- Consistent dev environment

---

## 11. Related Documentation

For deeper understanding, refer to:

- `Backend Overview.md` → backend structure
- `Authentication.md` → auth system (JWT, OAuth, cookies)
- `API.md` → endpoints and usage
- `Database Architecture.md` → schema and relations
- Game-related pages → gameplay and real-time logic

---

## 12. Summary

This architecture enables:

- scalable backend development
- secure authentication
- modular feature growth
- clear separation between systems

It serves as the foundation for all modules and future extensions.
