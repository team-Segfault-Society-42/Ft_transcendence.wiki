# ft_transcendence

> *This project has been created as part of the 42 curriculum by ameechan, nryser, nadhman, mbendidi, and jdecarro.*

---

## Description

`ft_transcendence` is a multiplayer web application developed as the final project of the 42 curriculum.

The project focuses on:

- Real-time multiplayer game architecture
- Authenticated user flows
- A full-stack system (frontend, backend, database)
- Extensibility for additional games, persistence, and matchmaking

The application is built around a modern architecture using a reverse proxy to connect frontend and backend services.

---

## System Overview (Start Here)

To understand how the system works internally:

- [Architecture Overview](Architecture-Overview)
- [Backend Overview](Backend-Overview)
- [Authentication](Authentication)
- [API Overview](API-Overview)
- [Database Architecture](Database-Architecture)
- [DevOps & Environment](DevOps-&-Environment)

These pages explain the **core system design and backend logic**.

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

You must have installed:

- Docker
- Docker Compose

---

### Run the Project

```bash
make up
```

---

## Available Make Commands

### START STACK

| Command | Description |
|--------|------------|
| `make up` | Build and run all containers (DEV) |
| `make build` | Build all containers (DEV) |
| `make no-cache` | Rebuild all containers without cache (DEV) |
| `make re` | Stop, rebuild, and restart full stack (DEV) |
| `make reset` | Full reset: remove volumes, rebuild, restart (DEV) |
| `make prod` | Build and run containers (PROD) |

---

### STOP STACK

| Command | Description |
|--------|------------|
| `make down` | Stop all containers (DEV) |
| `make downv` | Stop and remove volumes (DEV) |
| `make p-down` | Stop all containers (PROD) |
| `make p-downv` | Stop and remove volumes (PROD) |

---

### UTILITY

| Command | Description |
|--------|------------|
| `make ps` | Show running containers (DEV) |
| `make p-ps` | Show running containers (PROD) |
| `make ls` | Show Docker images |
| `make info` | Show Docker system info |

---

### LOGS

| Command | Description |
|--------|------------|
| `make logs` | Show logs (DEV) |
| `make logs-proxy` | Proxy logs |
| `make logs-front` | Frontend logs |
| `make logs-back` | Backend logs |
| `make logs-db` | Database logs |
| `make p-logs` | Show logs (PROD) |

---

### CLEAN

| Command | Description |
|--------|------------|
| `make clean` | Remove unused Docker resources |
| `make nuke` | Full wipe: containers, volumes, images, env |

---

## Project Documentation

### Core Architecture

- [Architecture Overview](Architecture-Overview)
- [Backend Overview](Backend-Overview)
- [Authentication](Authentication)
- [API Overview](API-Overview)
- [Database Architecture](Database-Architecture)
- [DevOps & Environment](DevOps-&-Environment)

---

### Game Module

- [Game Module Index](Game-Module-Index)
- [Where to Start in the Code](Where-to-Start-in-the-Code)
- [Real-Time Game Flow](Real‐Time-Game-Flow)
- [Current State, Gaps, and Extension Points](Current-State,-Gaps,-and-Extension-Points)
- [The Actionable Architecture Map](The-Actionable-Architecture-Map)
- [Bridging Game Identity with Real Users](Bridging-Game-Identity-with-Real-Users)
- [Persistence, Match History, and Stats](Persistence,-Match-History,-and-Stats)
- [Design Guide for Three Men's Morris](Design-Guide-for-Three-Men's-Morris)
- [Vacation Handoff Suggested Work Order](Vacation-Handoff-Suggested-Work-Order)
- [Game API and Socket Events Quick Reference](Game-API-and-Socket-Events-Quick-Reference)

---

### Backend / Users & Testing

- [Backend Users API](Backend-Users-API)
- [API Testing](API-Testing)

---

### Frontend

- [Routing & Connections](Routing-&-Connections)

---

### Infrastructure

- [Setup and Secrets](Setup-and-Secrets)
- [Environment Variables & Secrets](Environment-Variables-&-Secrets)

---

### Roadmap

- [Next Steps](Next-Steps)

---

### References

- [Sources](Sources)

---

## Notes

The project currently includes:

- a working real-time game flow
- authentication system (JWT + cookies + OAuth)
- structured backend architecture

The wiki documents both:

- current implementation
- planned extension points

Key ongoing topics include:

- identity bridging
- persistence and match history
- additional games
- matchmaking
