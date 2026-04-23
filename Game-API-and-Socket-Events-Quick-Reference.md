## TL;DR

This page is a compact reference for the current game-related API and Socket.IO contract as implemented today.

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

Routing:
- `/` -> frontend
- `/api/` -> backend REST API
- `/socket.io/` -> backend Socket.IO gateway

---

## Base Entry Points

**Public browser entry**
`http://localhost:1024`

**REST base**
`/api/`

**Socket.IO path**
`/socket.io/`

---

## REST Endpoints

### Game

#### Create game
`POST /api/game/create`

**Response**
```json
{
  "gameId": "uuid-here"
}
```

Creates a new in-memory live game and returns the runtime `gameId`.

#### Get current game state
`GET /api/game/:id`

Returns the current runtime `GameState` for that live room.

#### Get finished game history
`GET /api/game/:id/history`

**Response shape**
```json
{
  "gameId": "uuid-here",
  "movesGameHistory": [0, 4, 1, 3, 2],
  "winner": "X",
  "endReason": "win"
}
```

This endpoint works only after the runtime game is finished.

### Auth
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`

### Users
- `GET /api/users`
- `GET /api/users/:id`
- `PATCH /api/users/:id`
- `GET /api/users/leaderboard`

---

## Socket.IO Events

### Client -> Server

#### `join_game`

Payload used by the frontend:

```json
{
  "gameId": "uuid-here"
}
```

Auth does not travel in this payload. The gateway reads the authenticated user from the socket context through `JwtAuthGuard`.

#### `play_move`

```json
{
  "gameId": "uuid-here",
  "r": 1,
  "c": 2
}
```

Only valid for the authenticated player whose role matches `currentPlayer`.

#### `request_replay`

```json
{
  "gameId": "uuid-here"
}
```

Only valid after game end. Only `X` and `O` can request replay.

---

### Server -> Client

#### `joined_as`

```json
{
  "role": "X"
}
```

Possible values: `X`, `O`, `spectator`

#### `game_updated`

Broadcast to the full room with the latest `GameState`.

The emitted payload also includes `spectatCnt`, computed from the current room membership.

#### `game_error`

```json
{
  "message": "It is not your turn"
}
```

Used for rejected actions.

---

### Connection Lifecycle

Frontend socket events:
- `connect`
- `disconnect`
- `connect_error`

Backend lifecycle handlers:
- `handleConnection(client)`
- `handleDisconnect(client)`

Disconnect behavior is not an immediate seat deletion:
- `socketId` is cleared
- `ownerUserId` stays attached to the seat
- a reconnect grace timer may start
- if the player does not return in time, the backend can finalize a forfeit

---

## Logical Flows

### Join / Role Logic

```mermaid
flowchart TD
    A[Authenticated user joins game] --> B{already owns X or O?}
    B -- Yes --> C[reclaim existing seat]
    B -- No --> D{X free?}
    D -- Yes --> E[assign X]
    D -- No --> F{O free?}
    F -- Yes --> G[assign O and start game]
    F -- No --> H[assign spectator]
```

Meaning:
- same authenticated user can reclaim their seat on reconnect
- first new player -> `X`
- second new player -> `O`
- later users -> `spectator`

### Live Update Flow

```mermaid
sequenceDiagram
    participant F as Frontend
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts
    participant R as Room

    F->>G: play_move { gameId, r, c }
    G->>S: playMove(gameId, userId, r, c)
    S->>L: validate/apply rules
    L-->>S: Updated GameState
    S-->>G: Updated GameState
    G-->>R: game_updated
```

### Replay Flow

```mermaid
sequenceDiagram
    participant P as Player X or O
    participant G as GameGateway
    participant S as GameService
    participant R as Room

    P->>G: request_replay { gameId }
    G->>S: requestReplay(gameId, userId)
    S-->>G: Updated GameState
    G-->>R: game_updated
```

If both players voted, the board resets and the game returns to `playing`.

---

## Current GameState Fields Worth Remembering

**Gameplay**
`board`, `currentPlayer`, `status`, `winner`, `endReason`

**Flow / timing**
`moveCount`, `lastMove`, `queuIdx`, `toDisapear`

**Roles / identity**
`players.X`, `players.O`, `playerProfiles.X`, `playerProfiles.O`

Each seat currently stores:

```json
{
  "socketId": "socket-id-or-null",
  "ownerUserId": 42
}
```

**Replay / score / history**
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

The frontend board converts a clicked index to row / column before emitting:

```typescript
const r = Math.floor(index / 3);
const c = index % 3;
client.emit("play_move", { gameId, r, c });
```

---

## Quick Manual Test Reference

**Create and join a game**
1. Call `POST /api/game/create`
2. Open `/game/:gameId` in browser tab 1
3. Open the same URL in tab 2
4. Optionally open the same URL in tab 3 for a spectator

Expected:
- tab 1 -> `X`
- tab 2 -> `O`
- tab 3 -> `spectator`

**Reconnect test**
1. Join a live game as `X` or `O`
2. Refresh that same browser session
3. Reopen the same runtime room quickly

Expected:
- the same authenticated user reclaims the same seat

**History flow**
Expected: `GET /api/game/:id/history` works only after game end.

---

## Current Important Boundaries

- live gameplay remains in memory
- finished match persistence already exists
- the runtime room `gameId` is not the persisted DB `Game.id`
- spectator support exists at room level, not as a discovery product

---

## Related Wiki Pages

For more detail, read:
1. **Game Architecture Overview**
2. **Real-Time Game Flow**
3. **Current Schema and Data Ownership**
4. **Database Consistency and Persistence Boundaries**
5. **Frontend Real-Time Game Flow**
