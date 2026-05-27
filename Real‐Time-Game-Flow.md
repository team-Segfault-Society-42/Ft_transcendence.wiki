# Real-Time Game Flow

## TL;DR

- REST creates and lists games.
- Socket.IO runs the live board.
- Live game state is stored in memory in `GameService.activeGame`.
- Finished games are saved to PostgreSQL through `MatchesService.recordMatch()`.
- Frontend never decides game legality. It sends actions and renders server state.

## High-Level Flow

```mermaid
flowchart LR
    Play["Play.tsx"] --> Create["POST /api/game/create"]
    Create --> GameService["GameService.createGame()"]
    GameService --> Waiting["waiting game in activeGame"]
    Play --> Join["navigate /game/:gameId"]
    Join --> Socket["/game Socket.IO"]
    Socket --> Room["join_game"]
    Room --> Board["game_updated -> Board.tsx"]
```

## Runtime Sequence

```mermaid
sequenceDiagram
    participant P as Play.tsx
    participant API as GameController
    participant GS as GameService
    participant G as Game.tsx
    participant WS as GameGateway
    participant Store as gameStore
    participant Board as Board.tsx
    participant DB as Postgres

    P->>API: POST /api/game/create
    API->>GS: createGame(user)
    GS-->>API: gameId
    API-->>P: { gameId }
    P->>G: navigate /game/:gameId
    G->>WS: connect namespace /game
    G->>WS: join_game { gameId }
    WS->>GS: joinGame(gameId, socketId, userId, profile)
    WS-->>G: joined_as { role }
    WS-->>Store: game_updated
    Store-->>Board: render board
    Board->>WS: play_move { gameId, r, c }
    WS->>GS: playMove()
    alt game finished
        GS->>DB: MatchesService.recordMatch()
    end
    WS-->>Store: game_updated
```

## Where Is The Code?

| Concern | Real file |
|---|---|
| Create/list/leave REST routes | `backend/src/modules/game/game.controller.ts` |
| Game socket events | `backend/src/modules/game/game.gateway.ts` |
| Runtime game state | `backend/src/modules/game/game.service.ts` |
| Rules helpers | `backend/src/modules/game/game.logic.ts` |
| Game state types | `backend/src/modules/game/game.types.ts` |
| Match persistence | `backend/src/modules/game/matches.service.ts` |
| Frontend game socket page | `frontend/src/pages/Game.tsx` |
| Frontend game store | `frontend/src/Store/gameStore.ts` |
| Board rendering | `frontend/src/components/game/Board.tsx` |
| Play/lobby UI | `frontend/src/pages/Play.tsx` |
| Spectator list UI | `frontend/src/pages/LiveGames.tsx` |

## Game Lifecycle

| Step | Backend behavior |
|---|---|
| Create | `createGame(user)` creates a UUID game id, reserves X for creator, status `waiting` |
| Join first player | creator can connect to `/game` and gets role `X` |
| Join second player | next user gets role `O`, status becomes `playing`, current player is `X` |
| Extra user joins | assigned `spectator` |
| Move | `playMove()` checks role, turn, timeout, coordinate validity, and occupied cell |
| Board update | `applyMove()` writes the symbol and updates disappearing-cell queue |
| Finish | win, draw, or timeout sets `status = "finished"` |
| Persist | finished game is saved with `Game`, `Move`, stats, XP, achievements |
| Replay | both players must vote with `request_replay`; board resets and seats are swapped |
| Leave | waiting creator can cancel; playing game cannot be left through REST/socket leave |

## Special Game Rules

| Rule | Real implementation |
|---|---|
| Board size | 3x3 in `game.logic.ts` |
| Draw limit | `checkDraw()` returns true after 20 total moves |
| Disappearing cells | only 6 latest moves stay visible on board |
| Turn timeout | `TURN_TIMEOUT_MS = 30000` |
| Spectators | can join room and receive `game_updated`, cannot play or replay |
| Reconnect | same `ownerUserId` can reclaim the same X/O role with a new socket id |

## Current Limits

- There is no matchmaking queue. Users create waiting games and other users join them.
- Playing games cannot be voluntarily left; `leaveGame()` rejects playing state.
- Disconnection does not currently auto-forfeit after a reconnect timer.
- Finished in-memory games are cleaned up when the room is empty.
- Live games disappear on backend restart because `activeGame` is in memory.

## How To Test Manually

```bash
curl -i -c cookies-a.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"dummy0@mail.com","password":"Dummy123"}'
curl -i -b cookies-a.txt -X POST http://127.0.0.1:1024/api/game/create
```

Then open the returned `/game/:gameId` in two logged-in browsers or profiles.
