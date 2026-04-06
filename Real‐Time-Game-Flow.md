## Purpose

This page explains the current live game flow from end to end:

- HTTP game creation
- socket connection
- player join
- spectator join
- role assignment
- move submission
- server-side validation
- state broadcast
- replay flow
- finished game history retrieval
- disconnect / forfeit handling

It is intended as a technical handoff page for anyone continuing the game module.

---

## Main Principle

The current game flow is **server-authoritative**.

This means:

- the frontend sends user intent
- the backend validates and applies game rules
- the backend owns the canonical `GameState`
- all clients re-render from the same server state

The frontend is therefore a synchronized UI, not the main source of truth.

---

## Runtime Components Involved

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

### Infra
- Nginx reverse proxy
- frontend service
- backend service

The proxy routes:
- `/` to the frontend
- `/api/` to the backend REST API
- `/socket.io/` to the backend websocket gateway.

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

    U->>N: Open /game/:id
    N->>F: Serve game page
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

### Step 1 — Game Creation (HTTP)
Game creation is currently done through REST.

**Endpoint**
`POST /game/create`

**Current backend flow**
`GameController` calls `GameService.creatGame()`, which:
- generates a UUID
- initializes a fresh in-memory game state
- stores it in `activeGame`
- returns the `gameId` to the client.

**Relevant code shape**
```typescript
@Post('create')
createGame() {
  const gameId = this.gameService.creatGame();
  return { gameId };
}
```

**Important note**
The created game is currently stored only in memory inside:
```typescript
private activeGame = new Map<string, GameState>();
```
So a server restart clears active games.

---

### Step 2 — Frontend Opens the Game Page
The frontend reads the `gameId` from the route:
`/game/:gameId`

Then `Game.tsx`:
- creates a Socket.IO client
- connects to `http://localhost:1024`
- uses `/socket.io/`
- saves the socket and gameId in Zustand
- emits `join_game` once connected.

**Relevant code shape**
```typescript
const client = io("http://localhost:1024", {
  path: "/socket.io/",
  transports: ["websocket"],
  withCredentials: true,
});

client.on("connect", () => {
  useGameStore.getState().setGameId(gameId);
  useGameStore.getState().setClient(client);
  client.emit("join_game", { gameId });
});
```

---

### Step 3 — Gateway Connection
When a websocket client connects, the gateway logs the connection.

**Current behavior**
- connection is accepted
- `client.id` becomes the current live socket identity
- no authenticated user identity is enforced yet at the gateway level.

**Relevant code shape**
```typescript
handleConnection(client: Socket) {
  console.log(`Client connected : ${client.id}`);
}
```

---

### Step 4 — Join Game Flow
The main realtime entrypoint is the `join_game` event.

**Current gateway input**
```typescript
@SubscribeMessage('join_game')
async handleJoinGame(
  @MessageBody() body: { gameId: string; user?: PublicPlayerProfile },
  @ConnectedSocket() client: Socket,
)
```

**Current join steps**
- frontend emits `join_game`
- gateway calls `gameService.joinGame(gameId, client.id, body.user)`
- service fetches the game from memory
- service assigns a role through `assignPlayerRole(...)`
- gateway joins the socket to the room named after `gameId`
- gateway broadcasts `game_updated` to the room
- gateway emits `joined_as` only to the joining client.

#### Player Join Flow
```mermaid
sequenceDiagram
    participant P as Player Browser
    participant F as Frontend
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts

    P->>F: Open /game/:gameId
    F->>G: join_game { gameId }
    G->>S: joinGame(gameId, client.id, optional user)
    S->>L: assignPlayerRole(...)
    L-->>S: X or O
    G->>G: client.join(gameId)
    G-->>P: joined_as { role }
    G-->>Room: game_updated
```

**Role assignment rules today**
The current `assignPlayerRole(...)` behavior is:
- if this socket is already `X`, return `X`
- if this socket is already `O`, return `O`
- else if slot `X` is empty, assign `X`
- else if slot `O` is empty, assign `O`
- otherwise assign `spectator`

When `O` is assigned:
- the game status changes to `playing`
- the current player is set to `X`
- `lastMove` is reset.

#### Spectator Join Flow
The current backend already supports spectators at room level.
If a third or later client joins a game whose `X` and `O` slots are already occupied:
- that client becomes `spectator`
- that client joins the same room
- that client receives live `game_updated` broadcasts
- that client is blocked from move submission and replay.

```mermaid
sequenceDiagram
    participant S as Spectator Browser
    participant F as Frontend
    participant G as GameGateway
    participant GS as GameService
    participant L as game.logic.ts

    S->>F: Open /game/:gameId
    F->>G: join_game { gameId }
    G->>GS: joinGame(gameId, client.id, optional user)
    GS->>L: assignPlayerRole(...)
    L-->>GS: spectator
    G->>G: client.join(gameId)
    G-->>S: joined_as { role: spectator }
    G-->>Room: game_updated
```

**Important product distinction**
The current code supports spectating a *known game room*.
It does not yet implement the full product flow for:
- listing active games
- browsing active matches
- selecting any match from a live directory
- public/private spectator policies

So the realtime spectator foundation exists, but the spectator product entry flow is still incomplete.

#### Optional User Profile Injection During Join
The join payload accepts:
`{ gameId: string; user?: PublicPlayerProfile }`

If a user is provided and the role is `X` or `O`, the service stores it in:
`game.playerProfiles[role] = user;`

This means:
- profile data can already be displayed in-game
- but authority is still based on `client.id`
- profile and gameplay identity are not yet fully unified.

---

### Step 5 — State Synchronization After Join
After role assignment, the gateway sends two different events:

**1. `joined_as`**
Sent only to the joining socket:
```typescript
client.emit('joined_as', { role });
```
Used by the frontend to store: `X`, `O`, or `spectator` inside Zustand.

**2. `game_updated`**
Broadcast to the room:
```typescript
this.server.to(body.gameId).emit('game_updated', game);
```
Used by all connected clients to re-render the same shared state.

---

### Step 6 — Move Submission Flow
Moves are submitted through the `play_move` websocket event.

**Frontend flow**
The board does not directly mutate state. Instead:
- the clicked square index is converted into `(r, c)`
- the store emits `play_move` to the backend.

**Relevant frontend code shape**
```typescript
const r = Math.floor(index / 3);
const c = index % 3;

client.emit("play_move", { gameId, r, c });
```

#### Move Validation Flow
```mermaid
sequenceDiagram
    participant P as Player Browser
    participant F as gameStore / Board
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts
    participant R as Room gameId

    P->>F: Click square
    F->>G: play_move { gameId, r, c }
    G->>S: playMove(gameId, client.id, r, c)
    S->>S: Check status / role / turn / timeout
    S->>L: validateToMove(game, r, c)
    S->>L: applyMove(game, r, c)
    L-->>S: Updated GameState
    S-->>G: Updated GameState
    G-->>R: game_updated
```

---

### Step 7 — Server-Side Rules Before Applying a Move
Before applying a move, `GameService.playMove(...)` checks:
- game exists
- game status is `playing`
- current socket role is not `spectator`
- current socket role matches `currentPlayer`
- timeout is not exceeded
- target cell is valid and empty.

**Timeout behavior**
If more than 30 seconds elapsed since `lastMove`:
- the current player loses
- the other player wins
- game status becomes `finished`
- end reason becomes `timeout`
- scores are updated
- replay votes are reset.

**Relevant code shape**
```typescript
if (timeOnClick > 30000) {
  const timeOutWinner = game.currentPlayer === 'X' ? 'O' : 'X';
  game.status = 'finished';
  game.winner = timeOutWinner;
  game.endReason = 'timeout';
  // ...
}
```

---

### Step 8 — Pure Rule Application
After validation, the service delegates to `applyMove(game, r, c)`.

**What `applyMove(...)` currently does**
- writes the symbol to the board
- increments `moveCount`
- pushes the move into `queuIdx`
- pushes move index into `movesGameHistory`
- trims the oldest visible move if queue length exceeds 6
- updates `toDisapear`
- checks winner
- checks draw
- updates status / winner / endReason / scores when needed
- switches current player if the game continues.

**Queue mechanic**
The game currently keeps only the last 6 visible moves on the board.
When a 7th visible move is added:
- the oldest one is removed from the board
- `toDisapear` indicates the next cell visually marked to disappear

This is one of the specific rules of the current game implementation.

---

### Step 9 — State Broadcast After Move
After `playMove(...)` succeeds:
- the updated `GameState` is returned to the gateway
- the gateway broadcasts `game_updated` to the room

That same broadcast is used for:
- both players
- all spectators connected to that game.

This unified broadcast model is important because it keeps:
- synchronization simple
- rendering logic consistent
- spectators naturally supported

---

### Step 10 — Frontend Re-Render
The frontend listens to:
```typescript
client.on("game_updated", (payload) => {
  useGameStore.getState().syncFromServer(payload);
});
```

The store replaces local state with the latest server state. Then `Board.tsx` re-renders:
- turn banner
- player labels / avatars
- waiting messages
- winner / draw / timeout / forfeit states
- replay controls
- board squares
- score display.

---

### Step 11 — Replay Flow
Replay is also websocket-driven.

**Conditions**
A replay request is allowed only if:
- the game status is `finished`
- the requester is `X` or `O`
- the requester is not a `spectator`.

**Current replay flow**
- player clicks replay
- frontend emits `request_replay`
- backend sets `replayVotes[role] = true`
- if both `X` and `O` voted:
  - board is reset
  - status becomes `playing`
  - move counters are reset
  - history is cleared
  - replay votes are cleared.

```mermaid
sequenceDiagram
    participant PX as Player X
    participant PO as Player O
    participant G as GameGateway
    participant S as GameService
    participant L as game.logic.ts

    PX->>G: request_replay { gameId }
    G->>S: requestReplay(gameId, clientId)
    S->>S: replayVotes.X = true
    G-->>Room: game_updated

    PO->>G: request_replay { gameId }
    G->>S: requestReplay(gameId, clientId)
    S->>S: replayVotes.O = true
    S->>L: resetBoardForReplay(game)
    G-->>Room: game_updated
```

**Important note**
Replay currently resets:
board, status, winner, end reason, move count, queue, `toDisapear`, `lastMove`, `movesGameHistory`, replay votes.

---

### Step 12 — Finished Game History Retrieval
Once a game is finished, a REST endpoint can expose the move history.

**Endpoint**
`GET /game/:id/history`

**Returned data**
`gameId`, `movesGameHistory`, `winner`, `endReason`

**Current constraint**
If the game is not finished yet, the service throws:
`throw new Error('Game not finished yet');`

**Why this matters**
This endpoint is a useful bridge toward:
- post-game recap
- replay visualization
- match persistence
- future user history pages

---

### Step 13 — Disconnect / Forfeit Flow
The gateway handles disconnects through:
`handleDisconnect(client: Socket)`

It delegates to:
`this.gameService.processPlayerDisconnection(client.id)`

**Current backend behavior**
For each active game:
- if the disconnected socket was neither `X` nor `O`, ignore
- if it was a player:
  - remove that socket from the player slot
  - clear the matching `playerProfiles` slot
  - if the game was playing and the opponent is still present:
    - finish the game
    - set winner to the remaining player
    - set endReason = 'forfeit'
    - update scores
    - reset replay votes.

#### Disconnect flow diagram
```mermaid
sequenceDiagram
    participant C as Client Socket
    participant G as GameGateway
    participant S as GameService
    participant R as Room gameId

    C--xG: disconnect
    G->>S: processPlayerDisconnection(client.id)
    S->>S: detect matching game
    S->>S: clear player slot
    S->>S: finish game if opponent remains
    S-->>G: { gameId, game } or null
    G-->>R: game_updated
```

---

## Current Error Path
When the backend rejects an action, the gateway emits:
`client.emit('game_error', { message: ... })`

The frontend stores the message in Zustand and displays it in the board UI.

**Typical error cases today**
- invalid game id
- trying to play while waiting for both players
- spectator attempting to play
- playing out of turn
- invalid or occupied cell
- replay requested before game end
- spectator trying to request replay
- trying to fetch history before game end.

---

## Current Join / Play / Replay Authority Model
The current authority model is important to understand.

**What controls gameplay today**
- seat ownership (`X` / `O`) is bound to `client.id`
- move permission is checked against `client.id`
- replay permission is checked against `client.id`

**What does not control gameplay yet**
- authenticated user id
- JWT identity
- database user record

So the current engine is already multiplayer, but still socket-centric. This is the main thing to evolve in future iterations.

---

## Current Strengths of This Flow
The current flow already gives the team:
- backend-authoritative realtime play
- room-based synchronization
- built-in spectator role
- replay flow
- disconnect / forfeit handling
- finished game move history
- frontend/backend separation of responsibility
- a clean rule/orchestration split between `game.logic.ts` and `game.service.ts`.

---

## Known Gaps
The main missing pieces around this flow are:
- authenticated websocket identity
- reconnection based on stable user identity
- active live game discovery for spectators
- persistence of finished matches to database
- user-linked match history and statistics
- matchmaking
- generic support for a second game
- product-level spectator experience beyond direct room join.

---

## Suggested Next Reading
After this page, the recommended next pages are:
1. **Current State, Gaps, and Extension Points**
2. **Bridging Game Identity with Real Users**
3. **Persistence, Match History, and Stats**
4. **Design Guide for a Second Game**