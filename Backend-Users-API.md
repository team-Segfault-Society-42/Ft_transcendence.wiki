# Backend Users API

## What was done

### Database integration

- Integrated Prisma with PostgreSQL
- Added `PrismaService` using the PostgreSQL adapter
- Connected the backend to the database through the Docker network
- Added a database init script with a restricted backend user

### Backend architecture

- Replaced mock data with real database queries
- Implemented `UsersService` with Prisma
- Added the `User` model in the Prisma schema
- Added support for:
  - `findMany`
  - `findUnique`
  - `create`
  - `update`

### Validation and DTOs

- Created `CreateUserDto`
- Improved `UpdateUserDto`
- Enabled global `ValidationPipe` with the following options:

    whitelist: true
    forbidNonWhitelisted: true
    transform: true

### Error handling

Added proper HTTP error handling:

- `400` → invalid input
- `404` → user not found
- `409` → duplicate username

Mapped Prisma error `P2002` to `ConflictException`.

### Docker and startup fixes

- Added PostgreSQL healthcheck
- Fixed `DATABASE_URL` to use the `db` hostname
- Ensured Prisma client generation at container startup
- Added `prisma db push` for fresh database initialization

## Result

The backend now supports:

- a persistent database
- validated API input
- clean error handling
- user CRUD foundations with:
  - `GET`
  - `POST`
  - `PATCH`

## Current endpoints

### Get all users

`GET /api/users`

### Get one user by id

`GET /api/users/:id`

### Create a user

`POST /api/users`

### Update a user

`PATCH /api/users/:id`