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
- both players and spectators re-render from the same server state

This means the current architecture already supports a room containing:
- 2 active players
- 0..N spectators connected to the same live game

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

This is handled by Nginx, which forwards browser traffic to the correct service. In development, the exposed public entrypoint is the proxy on port `1024`.

### Docker-level service layout

Current stack:
- `frontend` → React / Vite
- `backend` → NestJS
- `proxy` → Nginx
- `db` → PostgreSQL

The proxy is the public entrypoint, while the backend also connects to the database through the internal server-side network.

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
```

---

## Frontend Responsibilities

Main frontend entrypoints involved in the game flow:
- `frontend/src/pages/Game.tsx`
- `frontend/src/Store/gameStore.ts`
- `frontend/src/components/Board.tsx`
- `frontend/src/components/Square.tsx`

### What the frontend currently does

#### `Game.tsx`
This page:
- reads `gameId` from the route
- opens the Socket.IO connection
- emits `join_game`
- listens to: `joined_as`, `game_updated`, `game_error`

The page then stores the socket instance and game identity in Zustand.

#### `gameStore.ts`
The store is responsible for:
- storing the socket client
- storing the current `gameId`
- storing the latest `GameState`
- storing the assigned `playerRole`
- sending: `play_move`, `request_replay`

The frontend store does not compute the game rules itself anymore. It sends intent and waits for server state.

#### `Board.tsx`
The board:
- renders from server state
- displays player labels / avatars
- determines whether the local user can play
- shows waiting / draw / timeout / forfeit / replay UI states

It is a rendering layer on top of backend state, not the source of truth.

---

## Backend Responsibilities

Main backend files involved:
- `game.controller.ts`
- `game.gateway.ts`
- `game.service.ts`
- `game.logic.ts`
- `game.types.ts`

#### `GameController`
Current REST responsibilities:
- `POST /game/create`
- `GET /game/:id`
- `GET /game/:id/history`

This layer exposes game creation and state/history reading over HTTP.

#### `GameGateway`
Current Socket.IO responsibilities:
- handle connection / disconnection
- receive `join_game`
- receive `play_move`
- receive `request_replay`
- broadcast `game_updated`
- emit `joined_as`
- emit `game_error`

This is the real-time entrypoint of the game system.

#### `GameService`
This service is the orchestration layer. It currently:
- stores active games in memory with `Map<string, GameState>`
- creates game instances
- joins users to games
- processes moves
- handles replay requests
- handles disconnection / forfeit
- returns finished game move history

This service is currently the main authority for live game sessions.

#### `game.logic.ts`
This file contains the pure game logic:
- board creation
- move validation
- winner detection
- draw detection
- move application
- role assignment
- replay reset

This separation is useful because it keeps rules isolated from transport and orchestration concerns.

---

## Current Game State Model

The current `GameState` includes:
- board
- current player
- game status
- winner
- end reason
- move count
- queue of visible moves
- disappearing cell index
- last move timestamp
- players mapped to socket ids
- score board
- replay votes
- displayed player profiles
- move history

### Important detail: Current player identity model
`players.X` and `players.O` currently store Socket.IO client ids. 
That means:
- real gameplay permissions are still tied to socket identity
- displayed user profiles are currently a parallel UI concern
- authenticated user identity is not yet the real gameplay authority

This is the most important future bridge to document and evolve.

### Current spectator model
The current role assignment logic already supports spectators.

Behavior today:
- first joining client becomes `X`
- second joining client becomes `O`
- any later client becomes `spectator`

A spectator:
- joins the same Socket.IO room as the players
- receives live `game_updated` events
- can watch the board, scores, and end-state updates
- cannot play moves
- cannot request replay

So the current backend already includes the foundation for live game spectating, even though the product-level "spectate any game" flow is not finished yet.

---

## Current Authentication Position

Authentication already exists on the HTTP side.

### Current auth features
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `GET /auth/me`

The login flow stores a JWT in an `access_token` HTTP-only cookie, and `JwtAuthGuard` can retrieve it either from cookies or from the `Authorization` header.

### Important limitation
This authenticated identity is not yet fully connected to the WebSocket game flow. 
Right now:
- the frontend game connection emits `join_game` with the `gameId`
- the backend assigns player roles using `client.id`
- the authenticated user profile is not yet the real source of authority for a seat in the game

So auth exists, but the bridge between authenticated user and live game identity is still incomplete.

---

## Current Database Position

### Current state on dev
The current database model already has a `User` entity with:
- identity fields
- avatar / bio
- wins / losses / draws

This is enough for profile display and basic stats exposure.

### Planned direction
A schema branch already prepares a `Match` model linked to `User`, with:
- player1, player2
- winner
- scores
- date
- xp
- level additions on user

This clearly points toward:
- match persistence
- user-linked game history
- statistics
- progression systems

At the moment, however, the in-memory game engine is still separate from database persistence.

---

## End-to-End Runtime Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Nginx
    participant F as Frontend
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts

    B->>N: Open /game/:id
    N->>F: Serve frontend page
    F->>N: Open Socket.IO connection
    N->>G: Forward websocket traffic

    F->>G: join_game { gameId }
    G->>S: joinGame(gameId, client.id, optional user)
    S->>L: assignPlayerRole(...)
    G-->>F: joined_as { role }
    G-->>F: game_updated

    F->>G: play_move { gameId, r, c }
    G->>S: playMove(gameId, client.id, r, c)
    S->>L: validateToMove(...)
    S->>L: applyMove(...)
    G-->>F: game_updated
```

---

## Spectator Capability: Current State vs Intended Product Feature

There are two different meanings of "spectator mode" that should not be confused.

### 1. Current backend capability
The current implementation already supports **live spectators inside a known game room**.

If a client joins a game after both player slots are already taken:
- the client is assigned the `spectator` role
- the client joins the same Socket.IO room
- the client receives the same live state updates as players
- the client is blocked from gameplay actions

### 2. Intended product feature
The broader product goal is to allow a user to **spectate any game they want**.

That requires more than just the backend role:
- a way to discover or select active games
- a route or UI entrypoint for spectating
- possibly public/private visibility rules
- possibly dedicated spectator-facing UX

So the current code already provides the real-time synchronization foundation for spectators, but not yet the complete "spectate any live game" product flow.

---

## What Is Already Working

The current architecture already supports:
- real-time room-based game updates
- role assignment (`X`, `O`, `spectator`)
- spectator role assignment for additional clients joining the same game room
- live spectator synchronization through the same `game_updated` broadcast flow
- backend move validation
- win / draw / timeout / forfeit handling
- replay voting and board reset
- move history collection for finished games
- REST access to game creation and finished game history
- profile display placeholders inside the game state

These pieces are enough to serve as a strong base for the next iterations.

---

## What Is Not Done Yet

The following important pieces are not fully integrated yet:
- game identity tied to authenticated users instead of socket ids
- active game discovery for spectators (list / browse / choose a live game)
- dedicated frontend entry flow for spectating any running match
- spectator-oriented UI/UX (watch mode, labels, optional controls)
- access policy for public vs private spectating
- optional spectator-specific features such as chat or live game directory
- persistence of live/finished games to the database
- match history fully linked to user records
- matchmaking
- reconnection strategy based on user identity
- second game integration
- generic multi-game architecture

These are extension topics, not missing foundations. The real-time base already exists.

---

## Why This Architecture Matters

This current architecture is valuable because it already enforces a clean direction:
- backend authoritative state
- frontend as synchronized renderer
- separate real-time and REST entrypoints
- pure game rules isolated in logic helpers
- user and auth foundation already present
- database evolution already possible

This makes the project easier to extend toward:
- user-bound games
- persistent history
- stats
- matchmaking
- second game support

---

## Suggested Next Reading

After this page, the recommended order is:
1. **Real-Time Game Flow**
2. **Current State, Gaps, and Extension Points**
3. **Bridging Game Identity with Real Users**
4. **Persistence, Match History, and Stats**
5. **Design Guide for a Second Game**