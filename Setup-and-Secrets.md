# Setup and Secrets

## Fresh setup

For a clean start, run:

    make nuke

## Create the secrets files

Inside the `secrets/` folder, create the following files:

- `backend_pw.txt`
- `postgres_root_pw.txt`

### Important rules

- put only the password inside each file
- do not add spaces
- do not add extra text
- do not leave empty lines

### Example

File: `secrets/backend_pw.txt`

    mybackendpassword

File: `secrets/postgres_root_pw.txt`

    mypostgresrootpassword

## Create the `.env` file

Create a `.env` file at the root of the project.

### Important rules

- do not add spaces around `=`
- values must stay on one line
- keep the hostname as `db` in `DATABASE_URL`

### Example

    POSTGRES_VERSION=18-alpine
    POSTGRES_DB=postgresql
    POSTGRES_USER=postgresql_superuser
    BACKEND_USER=backend_user
    DATABASE_URL=postgresql://backend_user:your_backend_password@db:5432/postgresql?schema=public

## Variable details

- `POSTGRES_VERSION`: PostgreSQL image tag
- `POSTGRES_DB`: database name
- `POSTGRES_USER`: database superuser
- `BACKEND_USER`: restricted backend user
- `DATABASE_URL`: connection string used by the backend

## Build and start the project

You can use the Makefile:

    make build
    make up

Or directly with Docker Compose:

    docker compose up -d --build --force-recreate db backend proxy

## Notes

- the backend connects to PostgreSQL through the Docker network
- the hostname in `DATABASE_URL` must be `db`
- Prisma client generation is ensured at container startup
- fresh database initialization uses `prisma db push`