# Game Architecture Overview

## Purpose

This page explains how the current real-time game architecture works across:

- infrastructure / reverse proxy
- frontend
- backend
- authentication
- database preparation
- REST API and WebSocket communication

It is intended as a handoff page so the team can quickly understand the current system before extending it.

---

## High-Level Summary

The current game implementation is **backend-driven**.

The frontend does **not** own the authoritative game state anymore.  
Instead:

- the frontend opens a Socket.IO connection
- the client joins a specific game room
- the backend assigns a role (`X`, `O`, or `spectator`)
- the backend validates moves and updates the game state
- the backend broadcasts the updated state to all connected clients in the same room
- the frontend only re-renders from the server state

This design is the foundation for:
- real-time multiplayer
- replay flow
- future persistence
- future authenticated user integration
- future matchmaking

---

## Current Infrastructure Path

The project uses a reverse proxy in front of both frontend and backend.

### Request routing

- `/` → frontend
- `/api/` → backend REST API
- `/socket.io/` → backend Socket.IO gateway

This is handled by Nginx, which forwards browser traffic to the correct service. In development, the exposed public entrypoint is the proxy on port `1024`. :contentReference[oaicite:1]{index=1}

### Docker-level service layout

Current stack:
- `frontend` → React / Vite
- `backend` → NestJS
- `proxy` → Nginx
- `db` → PostgreSQL

The proxy is the public entrypoint, while the backend also connects to the database through the internal server-side network. :contentReference[oaicite:2]{index=2}

---

## Global Architecture Diagram

```mermaid
flowchart LR
    Browser[Browser]
    Proxy[Nginx Reverse Proxy]
    Frontend[React / Vite Frontend]
    Backend[NestJS Backend]
    Gateway[GameGateway Socket.IO]
    Service[GameService]
    Logic[game.logic.ts]
    DB[(PostgreSQL / Prisma)]
    Auth[Auth Module]

    Browser --> Proxy
    Proxy --> Frontend
    Proxy --> Backend
    Backend --> Gateway
    Backend --> Service
    Service --> Logic
    Backend --> Auth
    Backend --> DB