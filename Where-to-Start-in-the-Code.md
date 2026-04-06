
## Purpose

This page answers the practical question:

**"If I want to work on a specific feature, which files and functions should I open first?"**

It is a quick navigation page for teammates who want to go from documentation to code as fast as possible.

---

## Fast Navigation Map

```mermaid
flowchart TD
    A[What do you want to work on?]
    A --> B[Identity / reconnect]
    A --> C[Persistence / history / stats]
    A --> D[Three Men's Morris]
    A --> E[Matchmaking]
    A --> F[Spectator improvements]
    A --> G[Quick debugging / API reference]
```

---

## 1. Identity / Reconnect Work

### Open these files first

* `backend/src/modules/game/game.gateway.ts`
* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/game.types.ts`
* `backend/src/modules/game/game.logic.ts`

### Main functions to inspect

* `handleJoinGame(...)`
* `handlePlayMove(...)`
* `joinGame(...)`
* `playMove(...)`
* `processPlayerDisconnection(...)`
* `assignPlayerRole(...)`
* `getPlayerRole(...)`

### Why these matter

This is where the current code:

* assigns `X` / `O` / `spectator`
* checks who is allowed to play
* uses `client.id` as seat authority
* handles disconnect / forfeit behavior

### Also check

* `backend/src/auth/jwt-auth.guard.ts`
* `backend/src/auth/auth.controller.ts`
* `backend/src/auth/auth.service.ts`
* `frontend/src/pages/Game.tsx`

### Why these also matter

The project already has user auth and JWT-based identity, but the live game flow is still mostly socket-centric.
If you want to bridge gameplay authority to real users, these are the key areas to inspect together.

---

## 2. Persistence / Match History / Stats

### Open these files first

* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/game.controller.ts`
* `backend/prisma/schema.prisma`
* `backend/src/users/users.service.ts`
* `frontend/src/pages/Profile.tsx`

### Main functions to inspect

* `playMove(...)`
* `processPlayerDisconnection(...)`
* `getFinishedGamesHistory(...)`
* user stats update paths
* future match finalization hook

### Why these matter

This is where the current code already:

* detects terminal game states
* exposes finished match history
* owns the live match lifecycle
* already displays basic stats in the user profile

### Best mental model

* keep `game.logic.ts` pure
* detect match completion in `GameService`
* trigger persistence from the service/orchestration layer
* update user history / stats from that controlled point

---

## 3. Three Men's Morris

### Open these files first

* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/game.logic.ts`
* `backend/src/modules/game/game.types.ts`
* `frontend/src/pages/Game.tsx`
* `frontend/src/components/Board.tsx`
* `frontend/src/Store/gameStore.ts`

### Main things to study first

* how the current game receives moves
* how the current game validates moves
* how the current game updates state
* how the frontend rerenders from server state

### Likely new work

Three Men's Morris will probably need:

* its own types
* its own rule helpers
* its own move format
* its own phase handling
* its own board rendering decisions

### Important note

The current game is a good architectural reference, but Three Men's Morris should keep its own gameplay-specific logic.

---

## 4. Matchmaking

### Open these files first

* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/game.controller.ts`
* `frontend/src/pages/Home.tsx`
* `frontend/src/pages/Game.tsx`

### Why these matter

Today the current flow is:

* create game
* get `gameId`
* join the room directly

A minimal matchmaking flow for the second game will likely need:

* a waiting state
* pairing logic
* backend-created match
* then a redirect / join into the created live game

### Likely future touchpoints

* waiting queue state
* game creation path
* player assignment flow
* TMM match creation

---

## 5. Spectator Improvements

### Open these files first

* `backend/src/modules/game/game.gateway.ts`
* `backend/src/modules/game/game.service.ts`
* `backend/src/modules/game/game.logic.ts`
* `frontend/src/pages/Game.tsx`
* `frontend/src/components/Board.tsx`

### Main functions to inspect

* `handleJoinGame(...)`
* `joinGame(...)`
* `assignPlayerRole(...)`

### Why these matter

This is where the current code already supports:

* first player = `X`
* second player = `O`
* later clients = `spectator`

### Current limitation

The current code supports spectating a **known room**.
It does not yet provide a full spectator product flow with:

* active game discovery
* list of live matches
* route / UI specifically for spectating any live match

---

## 6. Quick Debugging / API Reference

### Open these files first

* `backend/src/modules/game/game.controller.ts`
* `backend/src/modules/game/game.gateway.ts`
* `frontend/src/Store/gameStore.ts`
* `frontend/src/pages/Game.tsx`

### What to check

* REST routes
* socket events
* payload shapes
* `game_updated`
* `game_error`
* current move payload conversion from index -> `(r, c)`

### Best companion doc

Use this together with:

* **Game API and Socket Events Quick Reference**
* **Real-Time Game Flow**

---

## Quick File Map by Concern

| Concern                | Main files                                                               | Main functions                                                    |
| ---------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| Join / role assignment | `game.gateway.ts`, `game.service.ts`, `game.logic.ts`                    | `handleJoinGame`, `joinGame`, `assignPlayerRole`, `getPlayerRole` |
| Play loop              | `game.gateway.ts`, `game.service.ts`, `game.logic.ts`                    | `handlePlayMove`, `playMove`, `validateToMove`, `applyMove`       |
| Replay                 | `game.gateway.ts`, `game.service.ts`, `game.logic.ts`                    | `handleRequestReplay`, `requestReplay`, `resetBoardForReplay`     |
| Disconnect / forfeit   | `game.gateway.ts`, `game.service.ts`                                     | `handleDisconnect`, `processPlayerDisconnection`                  |
| Current game history   | `game.controller.ts`, `game.service.ts`                                  | `getFinishedGameHistory`, `getFinishedGamesHistory`               |
| Auth bridge            | `auth.controller.ts`, `auth.service.ts`, `jwt-auth.guard.ts`, `Game.tsx` | `login`, `me`, `canActivate`, socket join flow                    |
| Stats / profile        | `schema.prisma`, `users.service.ts`, `Profile.tsx`                       | Prisma `User`, `getUser`, `updateUser`                            |
| TMM future work        | current game module as reference + new TMM-specific files                | phase logic, move model, game-specific validation                 |

---

## If You Only Want the Fastest Entry Path

### For identity work

Open in this order:

1. `game.gateway.ts`
2. `game.service.ts`
3. `game.types.ts`
4. `jwt-auth.guard.ts`
5. `Game.tsx`

### For persistence/history work

Open in this order:

1. `game.service.ts`
2. `schema.prisma`
3. `game.controller.ts`
4. `users.service.ts`
5. `Profile.tsx`

### For Three Men's Morris work

Open in this order:

1. `game.service.ts`
2. `game.logic.ts`
3. `game.types.ts`
4. `gameStore.ts`
5. `Board.tsx`

### For matchmaking work

Open in this order:

1. `Home.tsx`
2. `game.service.ts`
3. `game.controller.ts`
4. TMM-specific game creation/join flow

---

## What Not to Touch First

### Avoid starting with these if you do not already understand the flow

* deep refactors to `assignPlayerRole(...)`
* deep refactors to `playMove(...)`
* disconnect logic rewrites
* trying to generalize all games before Three Men's Morris is actually playable

### Why

These areas are sensitive and easy to break if the current runtime flow is not fully understood first.

---

## Best Companion Pages

For context while coding, read these alongside this page:

1. **Game Module Index**
2. **Real-Time Game Flow**
3. **The Actionable Architecture Map**
4. **Game API and Socket Events Quick Reference**

---

## Final Note

This page is not a full technical explanation.

It is just a practical shortcut to reduce the time between:

* "I know what feature we need"
* "I know which file to open first"
