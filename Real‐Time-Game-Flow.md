## Purpose

This page describes the current live game flow as implemented in the repository today:

- REST game creation
- authenticated Socket.IO connection
- join / role assignment
- move validation and broadcast
- replay flow
- runtime history endpoint
- disconnect, reconnect grace period, and forfeit

---

## Main Principle

The live game is server-authoritative:

- the frontend sends intent
- the backend owns the canonical `GameState`
- all connected clients rerender from the same server state

The active match still lives in memory during play. Persistence happens only when the game reaches a terminal state.

---

## Runtime Components

### Frontend
- `Game.tsx`
- `gameStore.ts`
- `Board.tsx`

### Backend
- `game.controller.ts`
- `game.gateway.ts`
- `game.service.ts`
- `game.logic.ts`
- `game.types.ts`
- `matches.service.ts`

### Infra
- nginx reverse proxy
- frontend service
- backend service

Proxy routes:
- `/` -> frontend
- `/api/` -> backend REST API
- `/socket.io/` -> backend Socket.IO gateway

---

## End-to-End Overview

```mermaid
sequenceDiagram
    participant U as User Browser
    participant N as Nginx
    participant F as Frontend
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts
    participant DB as MatchesService / Prisma

    U->>N: Open /game/:id
    N->>F: Serve game page
    F->>N: Open authenticated Socket.IO connection
    N->>G: Forward websocket traffic

    F->>G: join_game { gameId }
    G->>S: joinGame(gameId, client.id, userId, userProfile)
    S->>L: assignPlayerRole(...)
    G-->>F: joined_as { role }
    G-->>F: game_updated

    F->>G: play_move { gameId, r, c }
    G->>S: playMove(gameId, userId, r, c)
    S->>L: validateToMove(...)
    S->>L: applyMove(...)
    S->>DB: save finished match when status === finished
    G-->>F: game_updated
```

---

### Step 1 - Game Creation

**Endpoint**
`POST /api/game/create`

`GameController` calls `GameService.creatGame()`, which:
- generates a UUID
- initializes a fresh in-memory `GameState`
- stores it in `activeGame`
- returns the runtime `gameId`

Active games are stored in:

```typescript
private activeGame = new Map<string, GameState>();
```

So a backend restart clears active live matches.

---

### Step 2 - Frontend Opens the Game Page

The frontend reads `gameId` from `/game/:gameId`, creates a Socket.IO client against `window.location.origin`, enables `withCredentials`, and emits `join_game` once connected.

The join payload currently sent by the frontend is:

```json
{
  "gameId": "runtime-uuid"
}
```

Authentication is not sent inside that payload. It comes from the cookie-backed socket session and is enforced by `JwtAuthGuard` on the gateway.

---

### Step 3 - Gateway Auth and Connection

`GameGateway` is protected with `JwtAuthGuard`.

That means:
- the socket must be authenticated before game events are accepted
- the gateway can read `client.data.user.sub`
- gameplay authority is checked against authenticated `userId`, not raw `client.id`

`client.id` is still used as the current live transport address for a seat.

---

### Step 4 - Join Game Flow

`handleJoinGame(...)` currently:
- reads `userId` from the authenticated socket
- loads the public user profile through `UsersService`
- calls `gameService.joinGame(gameId, client.id, userId, userProfile)`
- joins the socket to the room
- emits `joined_as`
- broadcasts `game_updated`

Role assignment in `assignPlayerRole(...)` now works like this:
- if `ownerUserId` already matches the authenticated user, reclaim that seat and update only `socketId`
- otherwise, first free authenticated user becomes `X`
- second free authenticated user becomes `O`
- all later users become `spectator`

When `O` is assigned:
- the game status becomes `playing`
- `currentPlayer` is reset to `X`
- `lastMove` is reset

The game state stores both ownership and transport:

```typescript
players: {
  X: { socketId, ownerUserId }
  O: { socketId, ownerUserId }
}
```

`playerProfiles` is populated from backend user data so the UI can display usernames and avatars for `X` and `O`.

---

### Step 5 - State Synchronization After Join

After a successful join, the gateway emits:

**`joined_as`**
- sent only to the joining socket
- used by the frontend to store `X`, `O`, or `spectator`

**`game_updated`**
- broadcast to the whole room
- used by all clients to rerender the same shared state
- includes `spectatCnt`, computed from the room membership

---

### Step 6 - Move Submission and Validation

The frontend converts a clicked square index into `(r, c)` and emits `play_move`.

`GameService.playMove(...)` then:
- checks that the game exists
- checks that the status is `playing`
- resolves the caller role with `getPlayerRoleByUserId(...)`
- rejects spectators
- rejects out-of-turn moves
- checks turn timeout
- validates the target cell
- delegates pure rule application to `applyMove(...)`

`applyMove(...)` currently:
- writes the symbol on the board
- increments counters
- appends to `queuIdx`
- appends to `movesGameHistory`
- removes the oldest visible move when the queue exceeds 6
- updates `toDisapear`
- detects `win` or `draw`
- switches `currentPlayer` if the game continues

The current game rule still keeps only the last 6 visible moves on the board.

---

### Step 7 - Terminal State Persistence

When `applyMove(...)`, a turn timeout, or a reconnect timeout finishes the match, `GameService` persists it through `saveGameToDB(...)`.

That persistence path currently:
- requires both `playerProfiles.X` and `playerProfiles.O`
- builds the match result from the finished runtime state
- calls `MatchesService.recordMatch(...)`

`MatchesService` then transactionally:
- creates the persisted `Game`
- creates persisted `Move` rows
- updates wins / losses / draws / XP

So finished match persistence already exists, but active play remains runtime-first.

---

### Step 8 - Replay Flow

Replay is also websocket-driven.

A replay request is accepted only when:
- the game status is `finished`
- the requester resolves to `X` or `O` by authenticated `userId`

The flow is:
- frontend emits `request_replay`
- backend sets `replayVotes[role] = true`
- once both players voted, `resetBoardForReplay(...)` clears board state and history for a new round

Replay resets:
- board
- status
- winner
- end reason
- move counters
- queue
- `toDisapear`
- `lastMove`
- `movesGameHistory`
- replay votes

---

### Step 9 - Finished Game History Endpoint

**Endpoint**
`GET /api/game/:id/history`

It returns:
- `gameId`
- `movesGameHistory`
- `winner`
- `endReason`

Important boundary:
- this endpoint reads runtime history for the current in-memory match
- it works only after the game is finished
- it is not the same thing as a DB-backed match history query

---

### Step 10 - Disconnect, Reconnect Grace Period, and Forfeit

`handleDisconnect(...)` calls `processPlayerDisconnection(client.id)`.

That method currently:
- finds the matching live seat by `socketId`
- sets only `socketId = null`
- keeps `ownerUserId` intact

If the disconnected user owned `X` or `O` during a live game, the gateway starts a reconnect grace timer.

If the player reconnects before timeout:
- the same authenticated `userId` reclaims the seat
- only `socketId` is replaced

If the player does not reconnect in time and the opponent is still connected:
- `finalizeReconnectTimeout(...)` finishes the match
- winner is set to the remaining player
- `endReason` becomes `forfeit`
- the match is persisted

This is a user-owned seat model with socket-based transport.

---

## Current Error Path

When the backend rejects an action, the gateway emits:

```typescript
client.emit('game_error', { message: ... })
```

Typical error cases:
- invalid `gameId`
- waiting for both players
- spectator trying to play
- not your turn
- invalid or occupied cell
- replay requested before game end
- spectator trying to request replay
- history requested before game end

---

## Current Boundaries

The important boundaries in the current implementation are:

- live gameplay state = in-memory `activeGame`
- seat ownership = authenticated `userId`
- live transport = current `socketId`
- finished match persistence = `MatchesService` + Prisma
- runtime room `gameId` != persisted DB `Game.id`

---

## Final Note

The current code already supports:
- authenticated realtime play
- reconnectable player seats
- spectator rooms
- timeout / forfeit end states
- replay
- finished match persistence

The main remaining product gaps are around discovery and read-side UX, not around the core live authority model.
