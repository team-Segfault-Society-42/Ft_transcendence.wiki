## TL;DR

This page is a quick reference for:
- current game-related REST endpoints
- current Socket.IO events
- expected payloads
- main response/update events
- common error situations

It is meant to be fast to scan while working on the game module.

---

## Transport Overview

```mermaid
flowchart LR
    Browser[Browser]
    Proxy[Nginx :1024]
    Frontend[React / Vite]
    REST[Nest REST API]
    WS[Socket.IO Gateway]

    Browser --> Proxy
    Proxy --> Frontend
    Proxy --> REST
    Proxy --> WS
```

### Current routing
- `/` → frontend
- `/api/` → backend REST API
- `/socket.io/` → backend Socket.IO gateway

---

## Base Entry Points

**Public browser entry**
`http://localhost:1024`

**REST base (through proxy)**
`/api/`

**Socket.IO path**
`/socket.io/`

---

## REST Endpoints

### Game Endpoints

#### Create game
`POST /api/game/create`
**Response:**
```json
{
  "gameId": "uuid-here"
}
```
**Purpose:** Creates a new in-memory game and returns its `gameId`.

#### Get current game state
`GET /api/game/:id`
**Purpose:** Returns the current `GameState` for the given game.
**Typical use:** Debug current room state, inspect backend state without using the websocket UI.

#### Get finished game history
`GET /api/game/:id/history`
**Purpose:** Returns finished game move history.
**Current response shape:**
```json
{
  "gameId": "uuid-here",
  "movesGameHistory": [0, 4, 1, 3, 2],
  "winner": "X",
  "endReason": "win"
}
```
> **Important note:** This endpoint is only valid once the game is finished. If the game is still active, the backend currently throws: `Game not finished yet`.

### Related Auth / User Endpoints
These are not part of the live game loop itself, but they matter for future identity/history integration.

**Auth:**
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET  /api/auth/me`

**Users:**
- `GET   /api/users`
- `GET   /api/users/:id`
- `PATCH /api/users/:id`

---

## Socket.IO Events

### Client → Server Events

#### `join_game`
Sent by the frontend when the socket connects and wants to join a game room.

**Minimal payload currently used by frontend:**
```json
{
  "gameId": "uuid-here"
}
```
**Payload shape accepted by gateway:**
```json
{
  "gameId": "uuid-here",
  "user": {
    "id": 42,
    "username": "simo",
    "avatar": "avatar.png"
  }
}
```
> **Notes:** `user` is optional in the current gateway contract. The current frontend only sends `{ gameId }`. Role assignment is still based on `client.id`.

#### `play_move`
Sent when a player clicks a valid square.
**Payload:**
```json
{
  "gameId": "uuid-here",
  "r": 1,
  "c": 2
}
```
> **Notes:** Only valid for the current player. Spectators cannot use it. Backend validates legality.

#### `request_replay`
Sent by a player after game end.
**Payload:**
```json
{
  "gameId": "uuid-here"
}
```
> **Notes:** Only valid when the game is finished. Only players `X` and `O` can request replay. Both players must vote before the reset happens.

---

### Server → Client Events

#### `joined_as`
Sent only to the joining client after `join_game`.
**Payload:**
```json
{
  "role": "X"
}
```
**Possible values:** `X`, `O`, `spectator`
> **Typical use:** Frontend stores this in Zustand as `playerRole`.

#### `game_updated`
Main broadcast event sent to the whole game room.
**Payload:** Full current `GameState` object.
> **Typical use:** Synchronize all players and spectators, refresh board / turn / score / replay UI.

#### `game_error`
Sent to the client when an action is rejected.
**Payload shape:**
```json
{
  "message": "It is not your turn"
}
```
> **Typical use:** Frontend stores the message and displays it in the board UI.

---

### Connection Lifecycle Events

**Built-in socket events used by frontend:**
- `connect`
- `disconnect`
- `connect_error`

**Built-in socket events used by backend:**
- `handleConnection(client)`
- `handleDisconnect(client)`

> **Important behavior:** On disconnect, if the disconnected socket owned `X` or `O`, the backend may finish the game with a forfeit, then broadcast `game_updated`.

---

## Logical Flows

### Current Join / Role Logic

```mermaid
flowchart TD
    A[Client joins game] --> B{X slot empty?}
    B -- Yes --> C[Assign X]
    B -- No --> D{O slot empty?}
    D -- Yes --> E[Assign O]
    D -- No --> F[Assign spectator]
```
**Current meaning:**
- first player → `X`
- second player → `O`
- all additional clients → `spectator`

### Current Live Update Flow

```mermaid
sequenceDiagram
    participant F as Frontend
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts
    participant R as Room

    F->>G: play_move { gameId, r, c }
    G->>S: playMove(gameId, client.id, r, c)
    S->>L: validate/apply rules
    L-->>S: Updated GameState
    S-->>G: Updated GameState
    G-->>R: game_updated
```

### Current Replay Flow

```mermaid
sequenceDiagram
    participant P1 as Player X or O
    participant G as GameGateway
    participant S as GameService
    participant R as Room

    P1->>G: request_replay { gameId }
    G->>S: requestReplay(gameId, client.id)
    S-->>G: Updated GameState
    G-->>R: game_updated
```
> **If both players have voted:** board resets, replay votes reset, move history resets, game goes back to playing.

---

## Current GameState Fields Worth Remembering

**Main gameplay:**
`board`, `currentPlayer`, `status`, `winner`, `endReason`

**Flow / timing:**
`moveCount`, `lastMove`, `queuIdx`, `toDisapear`

**Roles / identity:**
`players.X`, `players.O`, `playerProfiles.X`, `playerProfiles.O`

**Replay / score / history:**
`replayVotes`, `scores`, `movesGameHistory`

---

## Common Error Situations

**`join_game`**
- invalid `gameId`
- game not found

**`play_move`**
- game still waiting for both players
- spectator trying to play
- not your turn
- invalid cell
- occupied cell
- timeout already triggered

**`request_replay`**
- game not finished yet
- spectator trying to request replay

**`GET /game/:id/history`**
- game not finished yet

---

## Frontend Conversion Reminder

The frontend board currently sends move indexes, then converts them to row/column before emitting.

**Conversion:**
```typescript
const r = Math.floor(index / 3);
const c = index % 3;
```
**Then emits:**
```typescript
client.emit("play_move", { gameId, r, c });
```
> *This is important to remember when debugging frontend/backend move mismatches.*

---

## Quick Manual Test Reference

**Create and join a game**
1. call `POST /api/game/create`
2. open `/game/:gameId` in browser tab 1
3. open same URL in browser tab 2
4. *optional:* open same URL in tab 3 for spectator

*Expected:* tab 1 → `X`, tab 2 → `O`, tab 3 → `spectator`.

**Play flow**
*Expected:* only current player can play, all clients receive `game_updated`.

**Replay flow**
*Expected:* one player votes → waiting state, both players vote → board resets.

**History flow**
*Expected:* `GET /api/game/:id/history` works after game end.

---

## Current Important Limitation

The current game flow is still socket-centric:
- seat ownership is tied to `client.id`
- authenticated user identity is not yet the true seat authority

So this quick reference describes the current live behavior, not the final intended user-linked architecture.

---

## Related Wiki Pages

For more detail, read next:
1. **Game Architecture Overview**
2. **Real-Time Game Flow**
3. **Bridging Game Identity with Real Users**
4. **Persistence, Match History, and Stats**
5. **Design Guide for Three Men's Morris**
6. **Vacation Handoff / Suggested Work Order**