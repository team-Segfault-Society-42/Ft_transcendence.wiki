# Backend Users API

## 1. Introduction

This document describes the **Users API** of the backend.

It originally focused on database integration and CRUD operations, but it has now been updated to reflect the **current authentication-based architecture**.

---

## 2. What was implemented

### Database integration

- Integrated Prisma with PostgreSQL
- Added `PrismaService`
- Connected backend to DB via Docker network
- Added init script with restricted DB user

---

### Backend architecture

- Replaced mock data with real DB queries
- Implemented `UsersService`
- Added `User` model in Prisma
- Supported operations:
  - `findMany`
  - `findUnique`
  - `create`
  - `update`

---

### Validation and DTOs

- `CreateUserDto`
- `UpdateUserDto`
- Global `ValidationPipe`:

```
whitelist: true
forbidNonWhitelisted: true
transform: true
```

---

### Error handling

- 400 → invalid input
- 404 → user not found
- 409 → duplicate username

Mapped Prisma `P2002` → `ConflictException`

---

### Docker & startup

- PostgreSQL healthcheck
- `DATABASE_URL` uses `db` hostname
- Prisma client generated at startup
- `prisma db push` for initialization

---

## 3. Authentication Context (Updated)

⚠️ IMPORTANT: The Users API is now integrated with the authentication system.

- JWT is stored in an **HttpOnly cookie**
- Authentication is enforced using `JwtAuthGuard`
- Requests without valid authentication may return **401 Unauthorized**

```mermaid
flowchart LR
	client --> cookie["HttpOnly Cookie"]
	cookie --> guard["JwtAuthGuard"]
	guard --> controller["UsersController"]
	controller --> service["UsersService"]
```

---

## 4. Current Endpoints

### Get all users

`GET /api/users`

- Returns list of users
- May require authentication depending on route configuration

---

### Get one user

`GET /api/users/:id`

- Returns user by ID
- 400 → invalid id
- 404 → not found

---

### Create user

`POST /api/users`

- Creates a new user
- Validated by DTO
- 409 → duplicate username/email

---

### Update user

`PATCH /api/users/:id`

- Updates user fields
- Only allowed fields are accepted (whitelist)

---

## 5. Request Flow (Updated)

```mermaid
sequenceDiagram
	participant C as Client
	participant G as JwtAuthGuard
	participant CTRL as UsersController
	participant S as UsersService
	participant DB as Database

	C->>G: Request /api/users
	G->>G: Validate JWT (cookie)
	G-->>CTRL: Allow request
	CTRL->>S: Call service
	S->>DB: Query
	DB-->>S: Result
	S-->>CTRL: Data
	CTRL-->>C: Response
```

---

## 6. Design Notes

- Users API is now part of a **secured backend**
- Auth logic is handled by guards, not controllers
- DTO validation ensures safe input
- Prisma ensures structured DB access

---

## 7. Sources

### NestJS
- Controllers: https://docs.nestjs.com/controllers
- Providers: https://docs.nestjs.com/providers
- Validation: https://docs.nestjs.com/techniques/validation

### Prisma
- https://www.prisma.io/docs

### HTTP
- MDN HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview

---

## 8. Notes on Sources

- NestJS docs were used for controllers, services, and validation.
- Prisma docs were used for DB integration.
- HTTP docs used for correct API behavior.
