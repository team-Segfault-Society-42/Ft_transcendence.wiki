# Game API and Socket Events Quick Reference

## Why Sockets?

Think of it like this:
- **`fetch` (HTTP)** = SMS: you send a message, wait for a reply, connection drops.
- **Socket.IO** = phone call: the line stays open. The server can push data to you at any time, without you asking first.

The game board must update for every player and spectator on every move. Polling with `fetch` would be too slow and wastes bandwidth. Sockets push each `game_updated` to everyone in the room instantly.

## Connection

```ts
import { io } from "socket.io-client";

// Default namespace ("/") — no custom path needed
// Cookies are sent automatically thanks to withCredentials
const socket = io(window.location.origin, {
  transports: ["websocket"],
  withCredentials: true,
});
```

> The JWT is read from the `access_token` cookie at handshake time. You never pass it manually.
> The guard (`JwtAuthGuard`) rejects the connection if the cookie is missing or expired — you will get a 401 disconnect, not a socket event.

## Source of truth

- `userId` is read on the server from `client.data.user.sub`
- `client.data.user` is filled by `JwtAuthGuard`
- `client.id` is only used to route the current socket
- play permission uses `getPlayerRoleByUserId()`

## Cycle

```mermaid
flowchart LR
    A[Socket connect]
    B[JWT check]
    C[join_game]
    D[play_move]
    E[Game finished]
    F[saveGameToDB]

    A --> B --> C --> D --> E --> F
```

## Contract

| Event | Direction | Payload | Description |
| --- | --- | --- | --- |
| `POST /api/game/create` | `C->S` | `{}` | Create one runtime match in `activeGame`. |
| `POST /api/game/create` | `S->C` | `{ "gameId": "550e8400-e29b-41d4-a716-446655440000" }` | Return the room id. |
| `GET /api/game/:id` | `C->S` | `{ "id": "550e8400-e29b-41d4-a716-446655440000" }` | Read the current runtime `GameState`. |
| `GET /api/game/:id` | `S->C` | `{ "status": "playing", "currentPlayer": "X" }` | Current runtime snapshot. |
| `GET /api/game/:id/history` | `C->S` | `{ "id": "550e8400-e29b-41d4-a716-446655440000" }` | Read runtime history for a finished match. |
| `GET /api/game/:id/history` | `S->C` | `{ "gameId": "550e8400-e29b-41d4-a716-446655440000", "movesGameHistory": [0,4,1,3,2], "winner": "X", "endReason": "win" }` | Return history only if `status === "finished"`. |
| `join_game` | `C->S` | `{ "gameId": "550e8400-e29b-41d4-a716-446655440000" }` | Join one room. `userId` comes from the JWT, not from the payload. |
| `joined_as` | `S->C` | `{ "role": "X" }` | Assigned role: `X`, `O`, or `spectator`. |
| `game_updated` | `S->C` | `{ "board": (null\|"X"\|"O")[][], "status": "waiting"\|"playing"\|"finished", "currentPlayer": "X"\|"O", "winner": null\|"X"\|"O", "endReason": null\|"win"\|"draw"\|"timeout"\|"forfeit", "moveCount": 2, "players": {...}, "scores": {...}, "playerProfiles": {...}, "spectatCnt": 1, ... }` | Full `GameState` spread. **See expanded payload below.** |
| `play_move` | `C->S` | `{ "gameId": "550e8400-e29b-41d4-a716-446655440000", "r": 1, "c": 2 }` | Try one move. Server validates everything. |
| `request_replay` | `C->S` | `{ "gameId": "550e8400-e29b-41d4-a716-446655440000" }` | Replay vote after game over. |
| `game_error` | `S->C` | `{ "message": "It is not your turn" }` | Business error emitted by gateway/service. |

## Server rules

- `join_game`
  - reclaim seat if `ownerUserId` already matches
  - otherwise assign `X`, then `O`, then `spectator`

- `play_move`
  - reject if game does not exist
  - reject if `status !== "playing"`
  - reject spectators
  - reject wrong turn
  - reject invalid or occupied cell
  - trigger `timeout` if more than 30s passed since `lastMove`

- `request_replay`
  - only for `X` or `O`
  - only after game over
  - full reset when both votes are present

- `disconnect`
  - set `socketId = null`
  - keep `ownerUserId`
  - start a 20s reconnect window
  - on failure: `forfeit` + DB save

## DB save

`saveGameToDB()` is called on:
- `win`
- `draw`
- `timeout`
- `forfeit`

`MatchesService.recordMatch()` writes:
- `Game`
- `Move[]`
- `wins/losses/draws/xp`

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

## Full `game_updated` Payload

Every `game_updated` event sends the full `GameState` object plus `spectatCnt`.
This is the exact shape — copy it into your TypeScript types:

```ts
// board[r][c] — null = empty, "X"/"O" = that player's mark
// Example: board[1][2] is row 1, column 2
{
  board: [
    [null, "X", null],   // row 0
    [null, "O", null],   // row 1
    [null, null, null],  // row 2
  ],

  status:        "waiting" | "playing" | "finished",
  currentPlayer: "X" | "O",
  winner:        "X" | "O" | null,
  endReason:     "win" | "draw" | "timeout" | "forfeit" | null,

  moveCount:  2,                               // total moves played so far
  queuIdx:    [{ r: 0, c: 1 }, { r: 1, c: 1 }], // visible moves on board (max 6)
  toDisapear: -1,                              // index of next cell to vanish (-1 = none)
  lastMove:   1700000000000,                   // timestamp of last move (ms)

  players: {
    X: { socketId: "abc123", ownerUserId: 12 }, // socketId is null when disconnected
    O: { socketId: "def456", ownerUserId: 42 },
  },

  scores:       { X: 1, O: 0, D: 0 },         // running totals for this session
  replayVotes:  { X: false, O: false },        // who voted for replay

  playerProfiles: {
    X: { id: 12, username: "alice", avatar: "/avatars/1.png" },
    O: { id: 42, username: "bob",   avatar: null }, // null before player joins
  },

  movesGameHistory: [1, 4],  // flat index of each move: r*3+c
  spectatCnt: 1,             // number of spectators in the room
}
```
