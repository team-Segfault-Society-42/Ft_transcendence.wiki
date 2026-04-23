# Real-Time Game Flow

## Source of truth

- `userId` comes from the JWT verified by `JwtAuthGuard`
- the guard stores the payload in `client.data.user`
- `handleJoinGame`, `handlePlayMove`, and `handleRequestReplay` read `client.data.user.sub`
- `client.id` is only the current socket address
- gameplay authority is based on `players.X.ownerUserId` / `players.O.ownerUserId`
- never trust `client.id` as the player identity

## Cycle

```mermaid
flowchart LR
    A[Socket connect]
    B[JWT check]
    C[join_game]
    D[Room join]
    E[play_move]
    F[GameState finished]
    G[saveGameToDB]
    H[(Postgres)]

    A --> B --> C --> D --> E --> F --> G --> H
```

## Runtime

1. `POST /api/game/create`
   `GameService.creatGame()` creates a `gameId`, initializes `GameState`, and stores the match in `activeGame`.

2. Socket.IO connection
   The frontend opens the socket with `withCredentials: true`.
   `JwtAuthGuard` reads `access_token` from the handshake cookies.

3. `join_game`
   `handleJoinGame()` extracts `userId = client.data.user.sub`, loads the public profile, then calls `joinGame(gameId, client.id, userId, userProfile)`.

4. Role assignment
   `assignPlayerRole()` does:
   - same `userId` => reclaim the same seat, replace only `socketId`
   - first free seat => `X`
   - second free seat => `O`
   - otherwise => `spectator`

5. Game start
   When `O` joins:
   - `status = "playing"`
   - `currentPlayer = "X"`
   - `lastMove = Date.now()`

6. `play_move`
   `playMove(gameId, userId, r, c)` checks:
   - game exists
   - `status === "playing"`
   - role from `getPlayerRoleByUserId()`
   - not spectator
   - correct turn
   - timeout
   - valid and empty cell

7. Game rules
   `applyMove()`:
   - writes the symbol
   - increments `moveCount`
   - pushes into `queuIdx`
   - pushes into `movesGameHistory`
   - removes the oldest visible move when more than 6 moves stay on the board
   - detects `win` or `draw`
   - switches turn otherwise

8. Broadcast
   `emitGameUpdate()` broadcasts `game_updated` to the room.
   The payload contains `GameState` + `spectatCnt`.

9. Game over
   A match ends on:
   - `win`
   - `draw`
   - `timeout`
   - `forfeit`

10. DB save
    `saveGameToDB()` calls `MatchesService.recordMatch()` if `playerProfiles.X` and `playerProfiles.O` exist.
    The transaction creates:
    - one `Game` row
    - `Move` rows
    - `wins/losses/draws/xp` updates

## Replay

- `request_replay` is allowed only for `X` or `O`
- `requestReplay()` sets `replayVotes[role] = true`
- when `X` and `O` both voted:
  - reset board
  - reset history
  - reset votes
  - `status = "playing"`

## Disconnect / Reconnect

- `processPlayerDisconnection(client.id)` sets `socketId = null`
- `ownerUserId` stays attached to the seat
- the gateway starts a 20s timer
- if the same `userId` comes back, it reclaims the seat
- otherwise `finalizeReconnectTimeout()` ends the match as `forfeit` and saves it

## Useful endpoints

- `POST /api/game/create`
- `GET /api/game/:id`
- `GET /api/game/:id/history`

## Frontend emit

```ts
const r = Math.floor(index / 3);
const c = index % 3;

client.emit("play_move", {
  gameId,
  r,
  c,
});
```
