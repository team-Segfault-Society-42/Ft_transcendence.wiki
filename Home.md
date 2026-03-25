# ft_transcendence

> This project has been created as part of the 42 curriculum by ameechan, nryser, nadhman, mbendidi, and jdecarro.


## Description

This project is a web application developed as the final project of the 42 curriculum.

The goal is to create a multiplayer web application where users can interact and play games online.

Our project is based on a modern web architecture using a frontend, backend, and database.

## Technical Stack

- **Frontend:** React, Vite, React Router, Tailwind CSS
- **Backend:** NestJS
- **Infrastructure:** NGINX (reverse proxy), Docker, Docker Compose
- **Database:** PostgreSQL
- **ORM:** Prisma

## Instructions

### Requirements

You must have the following installed:

- Docker
- Docker Compose

Check installation:

    docker --version
    docker compose version

### Available Make Commands

To display all available targets:

    make help

## Run the project

### Start Stack

| Command | Description | Scope |
|---|---|---|
| `make up` | Build and run all containers | Dev |
| `make build` | Build all containers | Dev |
| `make no-cache` | Rebuild all containers in no-cache mode | Dev |
| `make re` | Stop, rebuild, and restart the full stack | Dev |
| `make reset` | Stop, remove volumes, full rebuild with no cache, and restart containers | Dev |
| `make prod` | Build and run all containers | Prod |

### Stop Stack
| Command | Description | Scope |
|---|---|---|
| `make down` | Stop all running containers | Dev & Prod |
| `make down-v` | Remove volumes and stop running containers | Dev & Prod |

### Utility

| Command | Description |
|---|---|
| `make help` | Lists all make targets wit ha description of what they do |
| `make ps` | Display all running containers |
| `make ls` | Display all images |
| `make info` | Display Docker system information and build cache details |

### Logs
| Command | Description |
|---|---|
| `make logs` | Display logs for all containers |
| `make logs-proxy` | Display logs for the proxy container |
| `make logs-front` | Display logs for the frontend container |
| `make logs-back` | Display logs for the backend container |
| `make logs-db` | Display logs for the database container |

### Clean
| Command | Description | Scope |
|---|---|---|
| `make clean` | Remove dangling images, stopped containers, unused networks, and build cache | Dev & Prod |
| `make nuke` | Full wipe: stop stack, remove volumes and images | Dev & Prod |

### Dev Tools

| Command | Description | Scope |
|---|---|---|
| `make setup` | Initialize all files needed to run the project using default values | Dev |

## Project Documentation

Detailed documentation is available in the following wiki pages:

- [[Setup and Secrets]]
- [[Backend Users API]]
- [[API Testing]]
- [[Next Steps]]