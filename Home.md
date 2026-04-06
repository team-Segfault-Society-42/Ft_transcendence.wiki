# ft_transcendence

> *This project has been created as part of the 42 curriculum by ameechan, nryser, nadhman, mbendidi, and jdecarro.*

## Description

`ft_transcendence` is a multiplayer web application developed as the final project of the 42 curriculum.

The current project direction focuses on:
- A real-time multiplayer game architecture.
- Authenticated user flows.
- A robust frontend/backend/database stack.
- Extensibility toward additional games, persistence, and matchmaking.

The application is built around a modern web architecture using a reverse proxy to bridge the frontend and backend services.

---

## Technical Stack

- **Frontend:** React, Vite, React Router, Tailwind CSS
- **Backend:** NestJS
- **Infrastructure:** NGINX (reverse proxy), Docker, Docker Compose
- **Database:** PostgreSQL
- **ORM:** Prisma

---

## Instructions

### Requirements
You must have the following installed:
- Docker
- Docker Compose

### Run the Project
To initialize and start the full stack in development mode:

```bash
make up
```

### Available Make Commands

| Command | Description |
| :--- | :--- |
| `make help` | List all available make targets |
| `make setup` | Initialize required local files with default values for development |
| `make up` | Run setup if needed, then build and run all containers in development mode |
| `make build` | Build all containers in development mode |
| `make no-cache` | Rebuild all containers in development mode without using cache |
| `make re` | Stop, rebuild, and restart the full development stack |
| `make reset` | Stop containers, remove volumes, rebuild with no cache, and restart the development stack |
| `make prod` | Build and run all containers in production mode |
| `make down` | Stop all running containers |
| `make down-v` | Stop containers and remove volumes |
| `make ps` | Display all running containers |
| `make ls` | Display all Docker images |
| `make info` | Display Docker system and build cache information |
| `make logs` | Display logs for all containers |
| `make logs-proxy` | Display logs for the proxy container |
| `make logs-front` | Display logs for the frontend container |
| `make logs-back` | Display logs for the backend container |
| `make logs-db` | Display logs for the database container |
| `make clean` | Remove dangling images, stopped containers, unused networks, and build cache |
| `make nuke` | Fully wipe the stack by stopping containers, removing volumes, images, and local setup files |

---

## Project Documentation

Detailed documentation is available in the sections below.

### Backend / Game Module
* [[Game Module Index]]
* [[Where to Start in the Code]]
* [[Real‐Time Game Flow]]
* [[Current State, Gaps, and Extension Points]]
* [[The Actionable Architecture Map]]
* [[Bridging Game Identity with Real Users]]
* [[Persistence, Match History, and Stats]]
* [[Design Guide for Three Men's Morris]]
* [[Vacation Handoff Suggested Work Order]]
* [[Game API and Socket Events Quick Reference]]

### Backend / Users & Testing
* [[Backend Users API]]
* [[API Testing]]

### Frontend
* [[Routing & Connections]]

### Infrastructure
* [[Setup and Secrets]]
* [[Environment Variables & Secrets — Where Does It Go?]]

### Roadmap
* [[Next Steps]]

---

## Notes
The current project includes a working real-time game flow on the backend. The wiki documents both the current implementation and the planned extension points. The most important ongoing topics are identity bridging, persistence/history, the second game, and matchmaking.
