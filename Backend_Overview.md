# Backend Overview

## 1. Introduction

This document explains the internal structure and behavior of the backend system.

The backend is built with **NestJS (TypeScript)** and follows a modular and layered architecture.

Its responsibilities include:

- Handling API requests
- Managing authentication and authorization
- Executing business logic
- Interacting with the database via Prisma

---

## 2. Backend Architecture

The backend follows a layered architecture:

```mermaid
flowchart LR
	client["Browser / Client"] --> nginx["nginx"] --> entry["Backend Entry"]

	subgraph nest_app["NestJS Application"]
		guard["Auth Guard"]
		controller["Controller"]
		service["Service"]
		prisma["Prisma"]
	end

	entry --> guard --> controller --> service --> prisma --> db[("Database")]
```

---

## 3. Core Layers

### 3.1 Guards (Security Layer)

Guards are responsible for protecting routes.

- Validate JWT tokens
- Allow or deny access
- Attach user data to request

Example:
- `JwtAuthGuard`

---

### 3.2 Controllers (Routing Layer)

Controllers define API endpoints.

Responsibilities:
- Receive HTTP requests
- Validate input (DTOs)
- Call services

Example:
- `/auth/login`
- `/users/:id`

---

### 3.3 Services (Business Logic)

Services contain core logic.

Responsibilities:
- Process data
- Apply rules
- Interact with Prisma

---

### 3.4 Prisma (Data Layer)

Prisma is used as ORM.

Responsibilities:
- Query database
- Handle relations
- Provide type-safe access

---

## 4. Request Lifecycle

Example request:

```mermaid
sequenceDiagram
	participant C as Client
	participant N as nginx
	participant G as Guard
	participant CTRL as Controller
	participant S as Service
	participant DB as Database

	C->>N: HTTP Request
	N->>CTRL: Forward /api request
	CTRL->>G: Check auth
	G-->>CTRL: User validated
	CTRL->>S: Call business logic
	S->>DB: Query
	DB-->>S: Result
	S-->>CTRL: Processed data
	CTRL-->>C: Response
```

---

## 5. Modules

The backend is divided into modules:

- Auth module
- Users module
- Game module (if implemented)

Each module contains:
- controller
- service
- DTOs

---

## 6. Authentication Integration

Authentication is integrated at the guard level.

- JWT extracted from cookie
- Verified using `JwtService`
- Attached to request (`req.user`)

All protected routes rely on this system.

---

## 7. Error Handling

The backend uses standard HTTP responses:

- 400 → Bad request
- 401 → Unauthorized
- 404 → Not found

---

## 8. Design Decisions

### Use of Guards
Avoids manual JWT handling in controllers.

### Service Layer Separation
Keeps logic reusable and clean.

### Prisma ORM
Ensures structured and type-safe DB access.

---

## 9. Summary

The backend architecture ensures:

- clear separation of concerns
- secure authentication handling
- maintainable code structure
- scalability for future modules

---

## 10. Sources

### NestJS Architecture
- NestJS Fundamentals: https://docs.nestjs.com/first-steps
- NestJS Controllers: https://docs.nestjs.com/controllers
- NestJS Providers / Services: https://docs.nestjs.com/providers

### Guards & Request Lifecycle
- NestJS Guards: https://docs.nestjs.com/guards
- Execution Context: https://docs.nestjs.com/fundamentals/execution-context

### Backend Architecture Concepts
- Layered Architecture (general concept): https://martinfowler.com/bliki/LayeredArchitecture.html

### Prisma ORM
- Prisma Documentation: https://www.prisma.io/docs

---

## 11. Notes on Sources

- NestJS documentation was used to structure controllers, services, and guards.
- The layered architecture follows common backend design principles described by Martin Fowler.
- Prisma documentation was used for database interaction and ORM design.
