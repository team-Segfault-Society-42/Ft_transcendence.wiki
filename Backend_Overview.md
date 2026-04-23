# Backend Overview

## TL;DR

- Backend framework: NestJS in `backend/src`
- Root module: `backend/src/app.module.ts`
- Global guard: `JwtAuthGuard` is registered through `APP_GUARD`
- Main runtime modules:
  - auth -> `backend/src/auth/*`
  - users -> `backend/src/users/*`
  - game -> `backend/src/modules/game/*`
- DB access is centralized in `backend/src/prisma/prisma.service.ts`

## Technical Contract

```mermaid
flowchart LR
    Request --> Guard["JwtAuthGuard"]
    Guard --> Controller
    Controller --> Service
    Service --> Prisma["PrismaService"]
    Prisma --> Postgres
```

| Module | Controller file | Service file | Public routes | Protected routes |
|---|---|---|---|---|
| Auth | `backend/src/auth/auth.controller.ts` | `backend/src/auth/auth.service.ts` | `/auth/register`, `/auth/login`, `/auth/logout` | `/auth/me` |
| OAuth | `backend/src/auth/oauth.controller.ts` | `backend/src/auth/oauth.service.ts` | `/auth/42`, `/auth/42/callback`, `/auth/google`, `/auth/google/callback` | none |
| Users | `backend/src/users/users.controller.ts` | `backend/src/users/users.service.ts` | none | `/users`, `/users/:id`, `/users/:id` `PATCH`, `/users/leaderboard` |
| Game | `backend/src/modules/game/game.controller.ts` | `backend/src/modules/game/game.service.ts` | none | `/game/create`, `/game/:id`, `/game/:id/history` |

| Backend rule | Real file | Current behavior |
|---|---|---|
| Global HTTP validation | `backend/src/main.ts` | `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true` |
| Global auth | `backend/src/app.module.ts` | All routes are protected unless marked `@Public()` |
| Cookie parsing | `backend/src/main.ts` | `cookie-parser` is enabled for HTTP auth |
| Swagger | `backend/src/main.ts` | Mounted at backend path `/api-docs`, external path `/api/api-docs` through proxy |

## Examples

```bash
curl -i http://127.0.0.1:1024/api/api-docs
```

```bash
rg -n "@Controller|@Get|@Post|@Patch" backend/src/auth backend/src/users backend/src/modules/game
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret123"}'
curl -i -b cookies.txt http://127.0.0.1:1024/api/users
```
