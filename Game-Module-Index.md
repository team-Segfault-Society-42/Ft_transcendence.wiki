
## Purpose

This page is the entry point for the backend game documentation.

The goal is simple:
- help someone understand the current game module quickly
- show the recommended reading order
- point directly to the right page depending on the task at hand

This is especially useful if you want to continue the game work without reading every page from top to bottom.

---

## Recommended Reading Order

```mermaid
flowchart TD
    A[Game Architecture Overview]
    B[Real-Time Game Flow]
    C[Current State, Gaps, and Extension Points]
    D[Bridging Game Identity with Real Users]
    E[Persistence, Match History, and Stats]
    F[Design Guide for Three Men's Morris]
    G[Vacation Handoff / Suggested Work Order]
    H[Game API and Socket Events Quick Reference]
    I[The Actionable Architecture Map]

    A --> B --> C --> D --> E --> F --> G
    B --> H
    C --> I
```

## Suggested order

1. **Game Architecture Overview**
   Start here if you want the big picture.

2. **Real-Time Game Flow**
   Read this if you want to understand the exact join / play / replay / disconnect lifecycle.

3. **Current State, Gaps, and Extension Points**
   Read this if you want to know what already works and what still needs to be built.

4. **Bridging Game Identity with Real Users**
   Read this if you want to understand the current `socket.id` limitation and the future user-linked direction.

5. **Persistence, Match History, and Stats**
   Read this if you want to connect the live game to Prisma and user history.

6. **Design Guide for Three Men's Morris**
   Read this if you want to work on the second game.

7. **Vacation Handoff / Suggested Work Order**
   Read this if you want the safest suggested order of work.

8. **Game API and Socket Events Quick Reference**
   Use this as a fast reference while coding.

9. **The Actionable Architecture Map**
   Use this if you want to see exactly where future features should plug into the current live play loop.

---

## Which Page Should I Read?

### If I want to understand the existing backend game structure

Read:

* **Game Architecture Overview**
* **Real-Time Game Flow**

### If I want to know what is missing

Read:

* **Current State, Gaps, and Extension Points**
* **Vacation Handoff / Suggested Work Order**

### If I want to connect the game to real authenticated users

Read:

* **Bridging Game Identity with Real Users**
* **The Actionable Architecture Map**

### If I want to persist finished matches / build user history / stats

Read:

* **Persistence, Match History, and Stats**
* **The Actionable Architecture Map**
* **Game API and Socket Events Quick Reference**

### If I want to work on Three Men's Morris

Read:

* **Design Guide for Three Men's Morris**
* **Vacation Handoff / Suggested Work Order**
* **The Actionable Architecture Map**

### If I just need fast technical reference while coding

Read:

* **Game API and Socket Events Quick Reference**

---

## Quick Page Summary

| Page                                       | Best for                                                   |
| ------------------------------------------ | ---------------------------------------------------------- |
| Game Architecture Overview                 | High-level understanding                                   |
| Real-Time Game Flow                        | Exact runtime lifecycle                                    |
| Current State, Gaps, and Extension Points  | What works / what is missing                               |
| Bridging Game Identity with Real Users     | Moving from socket-based authority to user-linked identity |
| Persistence, Match History, and Stats      | Prisma / history / stats direction                         |
| Design Guide for Three Men's Morris        | Second-game design direction                               |
| Vacation Handoff / Suggested Work Order    | Safe execution order                                       |
| Game API and Socket Events Quick Reference | Fast coding reference                                      |
| The Actionable Architecture Map            | Where to plug future features                              |

---

## If You Only Have 10 Minutes

Read in this order:

1. **Game Architecture Overview**
2. **Real-Time Game Flow**
3. **Vacation Handoff / Suggested Work Order**
4. **Game API and Socket Events Quick Reference**

That is the fastest path to become operational.

---

## If You Want To Start Coding Immediately

Go to:

* **Where to Start in the Code**
* **Game API and Socket Events Quick Reference**
* **The Actionable Architecture Map**

Those pages are the most practical starting point for actual implementation work.

---

## Final Note

This section is not meant to force one strict reading order.

It is just a practical map so teammates can:

* understand the current game module faster
* navigate to the right page depending on their task
* avoid losing time in documentation that is not immediately relevant to their work

---

# Where to Start in the Code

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
