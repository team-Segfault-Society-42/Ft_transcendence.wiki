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

## Run the project

### Basic Utility Commands

| Alias | Description |
|---|---|
| `make up` | Builds and starts all containers |
| `make build` | Builds all containers without starting them |
| `make down` | Stops all containers |
| `make clean` | Removes containers and unused build cache |
| `make fclean` | Removes containers, images, volumes, and build cache |
| `make nuke` | Full cleanup for a fresh restart |

### Container Specific Commands

| Alias | Description |
|---|---|
| `make db` | Builds and starts only the database container |
| `make backend` | Builds and starts only the backend container |
| `make frontend` | Builds and starts only the frontend container |
| `make proxy` | Builds and starts only the proxy container |

## Project Documentation

Detailed documentation is available in the following wiki pages:

- [[Setup and Secrets]]
- [[Backend Users API]]
- [[API Testing]]
- [[Next Steps]]