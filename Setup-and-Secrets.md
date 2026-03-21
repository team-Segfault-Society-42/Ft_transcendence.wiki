# Setup and Secrets

## Quick start

The project provides a helper target to initialize the files required to run the stack:

    make setup

This command creates the necessary local configuration files using default values.

## Manual setup

If you prefer to prepare everything manually, follow the steps below.

## Fresh setup

For a fully clean restart, run:

    make nuke

## Secrets

Inside the `secrets/` folder, create the following files:

- `backend_pw.txt`
- `postgres_root_pw.txt`

### Important rules

- each file must contain only the password
- do not add spaces
- do not add extra text
- do not leave empty lines

### Example

File: `secrets/backend_pw.txt`

    mybackendpassword

File: `secrets/postgres_root_pw.txt`

    mypostgresrootpassword

## Environment file

Create a `.env` file at the root of the project.

### Important rules

- do not add spaces around `=`
- keep one value per line
- keep `db` as the hostname in `DATABASE_URL`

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
- `DATABASE_URL`: backend connection string to PostgreSQL

## Build and start

You can start the stack with:

    make up

If you only want to build images first:

    make build
    make up

## Useful stack commands

| Command | Description |
|---|---|
| `make up` | Build and run all containers |
| `make build` | Build all containers |
| `make down` | Stop all running containers |
| `make down-v` | Remove volumes and stop running containers |
| `make no-cache` | Rebuild all containers in no-cache mode |
| `make re` | Stop, rebuild, and restart the full stack |
| `make reset` | Stop, remove volumes, full rebuild with no cache, and restart containers |

## Notes

- the backend connects to PostgreSQL through the Docker network
- the hostname in `DATABASE_URL` must be `db`
- Prisma client generation is handled at container startup
- fresh database initialization currently uses `prisma db push`