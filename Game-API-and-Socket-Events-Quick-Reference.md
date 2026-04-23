# Game API and Socket Events Quick Reference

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
| `game_updated` | `S->C` | `{ "status": "playing", "currentPlayer": "O", "players": { "X": { "socketId": "abc", "ownerUserId": 12 }, "O": { "socketId": "def", "ownerUserId": 42 } }, "spectatCnt": 1 }` | Full state broadcast to the room. |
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
