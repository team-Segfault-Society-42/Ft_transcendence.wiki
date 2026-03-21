# API Testing

## Recommended test flow

### 1. Fresh setup

Run:

    make nuke

### 2. Create secrets and `.env`

Create:

- `secrets/backend_pw.txt`
- `secrets/postgres_root_pw.txt`
- `.env`

Make sure there are no spaces in secret files or around `=` in `.env`.

### 3. Build and start containers

Using the Makefile:

    make build
    make up

Or with Docker Compose:

    docker compose up -d --build --force-recreate db backend proxy

### 4. Run endpoint tests

Use the commands below to validate:

- request validation
- duplicate protection
- missing resource handling
- successful create and update flows

## Endpoint tests

### Get all users

    curl http://localhost:1024/api/users

### Get invalid id

    curl http://localhost:1024/api/users/asda

Expected result:

    400

### Get non-existing user

    curl http://localhost:1024/api/users/2

Expected result:

    404

### POST valid user

    curl -X POST http://localhost:1024/api/users \
    -H "Content-Type: application/json" \
    -d '{"username":"alex","bio":"hola","avatar":"default.png"}'

### POST with forbidden field

    curl -X POST http://localhost:1024/api/users \
    -H "Content-Type: application/json" \
    -d '{"username":"alex","wins":999}'

Expected result:

    400

### POST missing username

    curl -X POST http://localhost:1024/api/users \
    -H "Content-Type: application/json" \
    -d '{"bio":"hola"}'

Expected result:

    400

### POST duplicate username

    curl -X POST http://localhost:1024/api/users \
    -H "Content-Type: application/json" \
    -d '{"username":"alex"}'

Expected result:

    409

### PATCH valid update

    curl -X PATCH http://localhost:1024/api/users/1 \
    -H "Content-Type: application/json" \
    -d '{"bio":"updated"}'

### PATCH with forbidden field

    curl -X PATCH http://localhost:1024/api/users/1 \
    -H "Content-Type: application/json" \
    -d '{"wins":10}'

Expected result:

    400