## TL;DR

This section is a technical roadmap. It shows the complete lifecycle of a single `play_move` action as it exists today, but with **explicit intervention points** highlighted. 

If you are wondering *"where do I put the code for the database?"* or *"where do I branch off for the second game?"*, these diagrams highlight the main layers where the next features will most likely plug in.

---

## 1. Master Sequence Diagram: The Complete Play Loop

Look for the `📍 INTERVENTION POINT` markers to see where the upcoming features should be plugged in.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Board / Square
    participant ST as gameStore (front)
    participant WS as Socket client
    participant GW as GameGateway
    participant GS as GameService
    participant GL as game.logic.ts
    participant RM as Room gameId

    U->>B: click on a square
    B->>ST: playMove(index)
    ST->>WS: emit("play_move", { gameId, r, c })

    WS->>GW: "play_move" event + client.id
    
    rect rgb(255, 230, 200)
    Note over GW, GS: 📍 INTERVENTION 1: The Identity Bridge
    GW->>GS: playMove(gameId, client.id, r, c)
    end

    GS->>GS: getMutableGameById(gameId)
    GS->>GS: verify game.status === "playing"
    GS->>GL: getPlayerRole(game, client.id)
    GS->>GS: reject if spectator / not current turn
    GS->>GS: compute now - lastMove

    alt timeout > 30 seconds
        GS->>GS: update game to finished timeout state
        GS->>GS: finalState = game
    else move allowed
        
        rect rgb(200, 230, 255)
        Note over GS, GL: 📍 INTERVENTION 2: Game-Type Dispatch
        GS->>GL: validateToMove(game, r, c)
        GS->>GL: applyMove(game, r, c)
        end
        
        GL->>GL: update board & history
        GL->>GL: checkWinner / checkDraw
        
        alt terminal state reached
            GL->>GL: status = finished
        end
        GL-->>GS: finalState
    end

    rect rgb(200, 255, 200)
    Note over GS, RM: 📍 INTERVENTION 3: Persistence & History Hook
    GS->>GS: activeGame.set(gameId, finalState)
    end

    GS-->>GW: finalState
    GW->>RM: emit("game_updated", finalState)
    RM-->>WS: "game_updated"
    WS->>ST: syncFromServer(finalState)
    ST->>B: rerender board
```

---

## 2. Zoom-Ins: How to implement the next features

Here is a closer look at each of the 3 intervention points and how they should conceptually evolve.

### 📍 Zoom 1: The Identity Bridge (User-Owned Seats, Socket-Based Transport)

**Goal:** Stop trusting `client.id` for seat ownership. Use the authenticated `userId` so that if a player refreshes the page, they can reclaim their seat, while keeping the socket as the live transport channel.

```mermaid
sequenceDiagram
    participant WS as Socket
    participant GW as GameGateway
    participant GS as GameService
    participant DB as Prisma (Users)

    Note over WS, DB: Future Flow: User-based Authority
    WS->>GW: play_move (with JWT/Auth context)
    GW->>GW: extract userId from token
    GW->>GS: playMove(gameId, userId, payload)
    
    GS->>GS: getSeatOwner(gameId)
    alt userId matches players.X or players.O
        GS->>GS: Authorize move! (Even if socket changed)
    else 
        GS->>GS: Reject (Spectator or Imposter)
    end
```
> **Pro-Tip for the team:** This change needs to start at the `join_game` event. When a user joins, assign the seat to their `userId`, and only use `client.id` as a temporary messaging address.

---

### 📍 Zoom 2: Game-Type Dispatch (Branching to Three Men's Morris)

**Goal:** Reuse the same Gateway and orchestration layer, but route the pure rules to the correct game logic without polluting the original game.

```mermaid
sequenceDiagram
    participant GS as GameService
    participant GA as GameLogic (Current)
    participant GB as GameLogic (Three Mens Morris)

    Note over GS, GB: Future Flow: Dispatching by Game Type
    GS->>GS: check game.type
    
    alt type === 'CURRENT_GAME'
        GS->>GA: validateToMove(game, r, c)
        GS->>GA: applyMove(game, r, c)
    else type === 'THREE_MENS_MORRIS'
        GS->>GB: validateTMMPhase(game, payload)
        GS->>GB: applyTMMMove(game, payload)
    end
    
    GS->>GS: State is updated uniformly!
```
> **Pro-Tip for the team:** Notice how `GameService` doesn't care *how* the game is played. It just delegates to the right rule helper. `payload` might be `{ r, c }` for Game A, but `{ source, destination }` for Game B.

---

### 📍 Zoom 3: The Persistence & History Hook (Plugging into Prisma)

**Goal:** Save the match to the database only once, when the service detects the transition to a finished state, to build user history and stats.

```mermaid
sequenceDiagram
    participant GL as game.logic.ts
    participant GS as GameService
    participant DB as Prisma (Match & User)
    participant GW as GameGateway

    Note over GL, GW: Future Flow: Saving the Match
    GL-->>GS: returns finalState (status: 'finished')
    
    GS->>GS: detect status changed to 'finished'
    
    par Database Async Operations
        GS->>DB: Prisma.Match.create({ players, winner, movesHistory })
        GS->>DB: Prisma.User.update({ increment: wins/losses })
    end
    
    GS-->>GW: broadcast final state
    Note over GS: (Optional) remove from active in-memory Map later
```
> **Pro-Tip for the team:** Do NOT put Prisma calls inside `game.logic.ts`. Keep `game.logic.ts` synchronous and pure. The `GameService` should inspect the state returned by the logic, and if it sees `status === 'finished'`, it triggers the database save. This becomes much safer once seat ownership is tied to stable users rather than raw socket ids.


---

## 3. Direct Entry Points in the Codebase

This section is here for the practical question: **"Which files and functions should I open first if I want to work on one of these intervention points?"**

---

### 📍 Intervention 1 — Identity Bridge / Reconnection (Moving Authority to User)

**Main files to open:**
- `backend/src/modules/game/game.gateway.ts`
- `backend/src/modules/game/game.service.ts`
- `backend/src/modules/game/game.types.ts`

**Key functions/methods:**
- `handleJoinGame(...)` & `handlePlayMove(...)` (The entry gates)
- `joinGame(...)` & `playMove(...)` (The logic owners)
- `assignPlayerRole(...)` & `getPlayerRole(...)` (Where the role is decided)
- `processPlayerDisconnection(...)` (Where seat cleanup happens)

**Why start here?**
This is where the code currently checks `client.id` to see if someone is allowed to play. To bridge this with our Auth system, you'll need to check these files against:
- `backend/src/auth/jwt-auth.guard.ts`
- `frontend/src/pages/Game.tsx` (where the socket is initialized)

---

### 📍 Intervention 2 — Game-Type Dispatch (Three Men's Morris Routing)

**Main files to open:**
- `backend/src/modules/game/game.service.ts` (The orchestrator)
- `backend/src/modules/game/game.logic.ts` (The rule-book)
- `backend/src/modules/game/game.types.ts` (The data shapes)

**Key functions/methods:**
- `playMove(...)` (The best place to add a `switch(gameType)`)
- `validateToMove(...)` & `applyMove(...)` (To see how rules are isolated)
- `resetBoardForReplay(...)` (To see how a game state is cleared)

**Why start here?**
If you want to add Three Men's Morris, you should mirror the structure of `game.logic.ts`. Create a `tmm.logic.ts` and use `GameService` to route the moves to the correct file based on the game type.

---

### 📍 Intervention 3 — Persistence, Match History, and Stats

**Main files to open:**
- `backend/src/modules/game/game.service.ts`
- `backend/prisma/schema.prisma`
- `backend/src/modules/game/game.controller.ts`

**Key functions/methods:**
- `playMove(...)` (Where we detect the `finished` status)
- `processPlayerDisconnection(...)` (Where we detect a forfeit)
- `getFinishedGamesHistory(...)` (The current in-memory history getter)

**Why start here?**
The `GameService` knows exactly when a game ends. This is where you should trigger the `Prisma.match.create()` call. You can then use `users.service.ts` to increment the `wins`/`losses` already defined in our schema.

---

## Quick Navigation Map (Cheat Sheet)

| Task / Concern | Primary Files | Primary Functions |
| :--- | :--- | :--- |
| **Joining & Roles** | `game.gateway.ts`, `game.service.ts` | `handleJoinGame`, `assignPlayerRole` |
| **Move Validation** | `game.service.ts`, `game.logic.ts` | `playMove`, `validateToMove` |
| **Game Rules** | `game.logic.ts` | `applyMove`, `checkWinner`, `checkDraw` |
| **Replay Logic** | `game.gateway.ts`, `game.service.ts` | `requestReplay`, `resetBoardForReplay` |
| **Disconnects** | `game.gateway.ts`, `game.service.ts` | `handleDisconnect`, `processPlayerDisconnection` |
| **API / History** | `game.controller.ts`, `game.service.ts` | `getFinishedGameHistory`, `createGame` |
| **DB / User Stats** | `schema.prisma`, `users.service.ts` | `User` model, `updateUserStats` |

---

## 🚀 Recommended Opening Order for Devs

**If you work on IDENTITY:**
1. `game.gateway.ts` → 2. `game.service.ts` → 3. `jwt-auth.guard.ts` → 4. `Game.tsx`

**If you work on THREE MEN'S MORRIS:**
1. `game.service.ts` → 2. `game.logic.ts` → 3. `game.types.ts` → 4. `Game.tsx` (Frontend)

**If you work on DB PERSISTENCE:**
1. `game.service.ts` → 2. `schema.prisma` → 3. `users.service.ts` → 4. `Profile.tsx`