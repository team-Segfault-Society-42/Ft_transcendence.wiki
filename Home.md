# ft_transcendence

<video src="https://github.com/user-attachments/assets/02d759d4-f5e8-4a67-a207-f0cd7b3028b1" autoplay loop muted width="100%"></video>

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

### Stack

| Command | Description |
|---|---|
| `make up` | Build and run all containers |
| `make build` | Build all containers |
| `make down` | Stop all running containers |
| `make down-v` | Remove volumes and stop running containers |
| `make no-cache` | Rebuild all containers in no-cache mode |
| `make re` | Stop, rebuild, and restart the full stack |
| `make reset` | Stop, remove volumes, full rebuild with no cache, and restart containers |

### Utility & Logs

| Command | Description |
|---|---|
| `make ps` | Display all running containers |
| `make ls` | Display all images |
| `make logs` | Display logs for all containers |
| `make logs-proxy` | Display logs for the proxy container |
| `make logs-front` | Display logs for the frontend container |
| `make logs-back` | Display logs for the backend container |
| `make logs-db` | Display logs for the database container |

### Clean

| Command | Description |
|---|---|
| `make info` | Display Docker system information and build cache details |
| `make clean` | Remove dangling images, stopped containers, unused networks, and build cache |
| `make nuke` | Full wipe: stop stack, remove volumes and images |

### Dev Setup

| Command | Description |
|---|---|
| `make setup` | Initialize all files needed to run the project using default values |

## Project Documentation

Detailed documentation is available in the following wiki pages:

- [[Setup and Secrets]]
- [[Backend Users API]]
- [[API Testing]]
- [[Next Steps]]