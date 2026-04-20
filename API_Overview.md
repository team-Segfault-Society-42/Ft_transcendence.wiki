# API Overview

## 1. Introduction

This document provides an overview of the backend API surface.

It describes:

- how API routes are structured
- how requests are routed through nginx
- how authentication affects endpoints
- how to reason about protected vs public routes

This is a **high-level API map**, not a replacement for Swagger or detailed endpoint specs.

---

## 2. Base Routing

All backend routes are exposed under the `/api` prefix.

```mermaid
flowchart LR
	client["Client"] --> nginx["nginx"]
	nginx --> api["/api/*"]
	api --> backend["NestJS Backend"]
```

### Notes

- The frontend never talks directly to the backend container
- nginx is responsible for routing `/api` to the backend
- This allows a clean separation between frontend and backend paths

---

## 3. API Domains

The API is logically divided into domains:

- Authentication (`/auth`)
- Users (`/users`)
- Game (`/game`) — if implemented

```mermaid
flowchart LR
	api["/api"] --> auth["/auth"]
	api --> users["/users"]
	api --> game["/game"]
```

---

## 4. Authentication Routes

### Public Routes

These routes do **not require authentication**:

- `POST /api/auth/register`
- `POST /api/auth/login`
- OAuth entry and callback routes

These are typically marked with `@Public()` in the backend.

---

### Protected Routes

These routes require a valid JWT:

- `GET /api/auth/me`

Flow:

```mermaid
sequenceDiagram
	participant C as Client
	participant N as nginx
	participant G as JwtAuthGuard
	participant CTRL as Controller

	C->>N: GET /api/auth/me
	N->>G: Forward request
	G->>G: Validate JWT (cookie)
	G-->>CTRL: Attach user
	CTRL-->>C: User data
```

---

## 5. User Routes

User-related endpoints:

- `GET /api/users`
- `GET /api/users/:id`
- `PATCH /api/users/:id`

### Responsibilities

- retrieving user data
- updating user profiles
- exposing safe user information

These routes are typically **protected**, depending on implementation.

---

## 6. Game Routes (High-Level)

Game routes depend on implementation stage.

Typical examples:

- `POST /api/game/create`
- `GET /api/game/:id`

### Purpose

- create game sessions
- retrieve game state
- synchronize gameplay

This layer connects frontend gameplay with backend logic.

---

## 7. Authentication Behavior in API

The API does **not require manual token handling**.

### Important Concept

- JWT is stored in an HttpOnly cookie
- Browser automatically sends it
- Backend guard validates it

```mermaid
flowchart LR
	client --> cookie["HttpOnly Cookie"]
	cookie --> guard["JwtAuthGuard"]
	guard --> controller["Controller"]
```

### Result

- frontend does not manage tokens manually
- authentication is transparent at request level

---

## 8. Request Lifecycle (API Perspective)

```mermaid
sequenceDiagram
	participant C as Client
	participant N as nginx
	participant G as Guard
	participant CTRL as Controller
	participant S as Service
	participant DB as Database

	C->>N: HTTP request
	N->>G: Route to backend
	G->>G: Validate auth (if needed)
	G-->>CTRL: Pass request
	CTRL->>S: Execute logic
	S->>DB: Query
	DB-->>S: Result
	S-->>CTRL: Processed data
	CTRL-->>C: Response
```

---

## 9. Error Handling

Typical HTTP responses:

- 200 → success
- 400 → bad request
- 401 → unauthorized
- 404 → not found

Errors are returned as structured JSON responses.

---

## 10. Validation

Incoming requests are validated using DTOs.

This ensures:

- required fields exist
- data types are correct
- invalid input is rejected early

---

## 11. Swagger Documentation

If enabled, API documentation is available via:

```
/api/api-docs
```

Swagger provides:

- endpoint descriptions
- request/response formats
- testing interface

---

## 12. Design Decisions

### Centralized Authentication

- handled via guard
- not repeated in controllers

### Route Grouping

- `/auth`, `/users`, `/game`
- keeps API structured and predictable

### nginx Routing

- separates frontend and backend concerns
- enables production-ready deployment

---

## 13. Summary

The API layer:

- exposes backend functionality via REST endpoints
- is grouped by domain (auth, users, game)
- relies on guards for authentication
- uses nginx for routing
- integrates with Prisma and PostgreSQL for data

This structure ensures a clean and maintainable interface between frontend and backend.

---

## 14. Sources

### HTTP & REST
- MDN HTTP Overview: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- REST API Concepts (Microsoft): https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design

### NestJS Routing & Controllers
- NestJS Controllers: https://docs.nestjs.com/controllers
- NestJS Routing: https://docs.nestjs.com/controllers#routing

### Authentication Integration
- NestJS Guards: https://docs.nestjs.com/guards

### Reverse Proxy (nginx)
- nginx Reverse Proxy Guide: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

### Swagger / OpenAPI
- NestJS Swagger: https://docs.nestjs.com/openapi/introduction
- OpenAPI Specification: https://swagger.io/specification/

---

## 15. Notes on Sources

- MDN and Microsoft docs were used to define HTTP and REST API structure.
- NestJS documentation was used for routing, controllers, and guards.
- nginx documentation was used to understand request routing through a reverse proxy.
- Swagger/OpenAPI was used for API documentation and testing interface.
