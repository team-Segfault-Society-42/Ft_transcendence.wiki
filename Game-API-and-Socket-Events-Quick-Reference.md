# Game API and Socket Events Quick Reference

## TL;DR

- REST base path: `/api/game`.
- Socket namespace: `/game`.
- Socket path through Nginx: `/socket.io/`.
- Auth comes from the HttpOnly `access_token` cookie.
- User identity comes from `client.data.user.sub`, not from the event payload.

## REST Contract

| Route | Method | Payload | Result |
|---|---|---|---|
| `/api/game/create` | `POST` | none | `{ gameId }` |
| `/api/game/active` | `GET` | none | current active game summary or `null` |
| `/api/game/liveGames` | `GET` | none | `{ waiting, playing }` |
| `/api/game/:id` | `GET` | route `id` | current in-memory `GameState` |
| `/api/game/:id/leave` | `POST` | route `id` | cancels waiting game or marks finished game as left |
| `/api/game/:id/history` | `GET` | route `id` | finished runtime move history |

## Socket Contract

```mermaid
flowchart LR
    Connect["connect /game"] --> Join["join_game"]
    Join --> Updated["game_updated"]
    Updated --> Move["play_move"]
    Move --> Updated
    Updated --> Finished["finished"]
    Finished --> Replay["request_replay"]
    Replay --> Updated
```

| Event | Direction | Payload | Notes |
|---|---|---|---|
| `join_game` | client -> server | `{ gameId }` | user id comes from JWT cookie |
| `joined_as` | server -> client | `{ role: "X" | "O" | "spectator" }` | assigned role |
| `game_updated` | server -> client | full `GameState` plus `spectatCnt` | sent to the room |
| `play_move` | client -> server | `{ gameId, r, c }` | row/column are 0..2 |
| `request_replay` | client -> server | `{ gameId }` | only X/O after finish |
| `role_updated` | server -> client | `{ role }` | sent after replay swaps seats |
| `leave_game` | client -> server | `{ gameId }` | same rule as REST leave |
| `game_error` | server -> client | `{ code }` | stable backend error code |

## GameState Shape

| Field | Meaning |
|---|---|
| `board` | 3x3 array with `null`, `"X"`, or `"O"` |
| `currentPlayer` | player whose turn it is |
| `status` | `waiting`, `playing`, or `finished` |
| `winner` | `X`, `O`, or `null` |
| `endReason` | `win`, `draw`, `timeout`, `forfeit`, or `null` |
| `moveCount` | total moves played in this live game |
| `queuIdx` | visible move queue, max 6 positions |
| `toDisapear` | flat index of next cell to disappear, or `-1` |
| `lastMove` | timestamp used for turn timer |
| `players` | X/O seats with `ownerUserId` and `socketIds` |
| `replayVotes` | X/O replay votes |
| `playerProfiles` | public X/O profile data |
| `movesGameHistory` | full flat move history |
| `spectatCnt` | spectator count added by gateway |
| `playerLeft` | X/O flag used by end popup after a player leaves finished game |

## Server Validation

| Action | Checks |
|---|---|
| create | user must not already have an active non-finished game |
| join | game must exist; user cannot be active in another game |
| move | game exists, status playing, player role, correct turn, timeout, valid empty cell |
| replay | game finished, requester is X or O |
| leave | waiting creator can cancel; playing game throws `ERR_GAME_CANT_LEAVE_PLAYING` |

## DB Save

`saveGameToDB()` calls `MatchesService.recordMatch()` when both player profiles exist.

It writes:
- one `Game`
- many `Move`
- `wins`, `losses`, `draws`, `xp`, `totalGames`
- achievements through `AchievementsService`

## Current Limits

- Socket event payloads are manually typed in frontend/backend.
- Active games are in memory.
- There is no automatic matchmaking queue.

## Examples

```ts
const client = io(`${window.location.origin}/game`, {
  path: "/socket.io/",
  transports: ["websocket"],
  withCredentials: true,
});

client.emit("join_game", { gameId });
client.emit("play_move", { gameId, r: 0, c: 2 });
```
