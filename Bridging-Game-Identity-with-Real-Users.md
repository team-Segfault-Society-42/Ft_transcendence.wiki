## Purpose

This page explains the current identity gap in the game module and how to think about the next evolution step:

- current live game authority is based on `socket.id`
- authenticated user identity already exists elsewhere in the project
- the future game flow should be able to connect seats, matches, persistence, and history to real users

This page is intentionally design-oriented.  
Its goal is to provide clear technical keys, not to force a single implementation.

---

## The Current Situation

Today, the live game engine is still **socket-centric**.

### Current identity architecture

```mermaid
flowchart TD
    subgraph Current Engine Model
        direction BT
        S1[Socket Connection\nclient.id: abc-123] ==>|Owns gameplay authority| SeatX(Seat X)
        S2[Socket Connection\nclient.id: xyz-789] ==>|Owns gameplay authority| SeatO(Seat O)
        
        P1[User Profile Data\nAvatar / Username] -.->|Used for UI display only| SeatX
        P2[User Profile Data\nAvatar / Username] -.->|Used for UI display only| SeatO
    end
```

The backend currently stores player seats like this: `players.X` and `players.O`.
These fields currently contain **Socket.IO client ids**, not authenticated user ids.

That means:
- move permissions are checked against `client.id`
- replay permissions are checked against `client.id`
- disconnect handling is based on `client.id`
- seat ownership is temporary and tied to a live websocket connection.

So today there are effectively **two identities** inside the live game flow:
1. **real gameplay authority** → socket id  
2. **displayed player identity** → optional public user profile

Those two identities are not yet fully unified.

---

## Why This Is a Problem

The current model works for a first real-time prototype, but it becomes limiting for the next features.

### 1. Page refresh creates a new socket identity
A browser refresh usually creates a new `client.id`.
Because the backend only trusts the old `client.id`, the returning human user is treated as a stranger and cannot naturally reclaim their seat.

### 2. Match history cannot be reliably linked to real users yet
The project already has authentication, `GET /auth/me`, Prisma `User`, and JWT cookies. 
But the live game engine still grants authority through socket id, so a finished game is not yet naturally owned by stable authenticated users for database insertion.

### 3. Matchmaking becomes harder to reason about
Matchmaking should logically pair **User A** with **User B**. If the game engine only understands Sockets, the queueing and pairing logic becomes much more complex and fragile.

---

## Core Design Goal

The target direction is:

> a live game seat should belong to a stable authenticated user identity, not only to a temporary socket connection.

This does **not** mean the socket becomes useless. It means we separate the **ownership** from the **transport**.

### Target identity architecture

```mermaid
flowchart TD
    subgraph Target Engine Model
        direction BT
        
        U1((Authenticated User\nuuid-1)) ==>|Stable Ownership| SeatX(Seat X)
        S1[Socket Connection\nclient.id: abc] -->|Live Transport| U1
        
        U2((Authenticated User\nuuid-2)) ==>|Stable Ownership| SeatO(Seat O)
        S2[Socket Connection\nclient.id: xyz] -->|Live Transport| U2
        
        DB[(Prisma DB)] -.->|Loads profile & stats| U1
        DB -.->|Loads profile & stats| U2
    end
```

### The conceptual split

**1. Who owns the seat? (The Player)**
- Stable, authenticated (e.g., `user.id`), persistence-friendly.

**2. Which socket is currently connected for that seat? (The Transport)**
- Temporary, connection-scoped, replaceable on refresh.

---

## Design Options for Migration

This section does not prescribe one single implementation. It presents the main directions the team can choose from.

### Option A — Use authenticated user id as the stable seat owner (Recommended)
In this model, the seat is explicitly owned by the Prisma `user.id`. 

```mermaid
sequenceDiagram
    participant B as Browser (Logged in)
    participant G as GameGateway
    participant S as GameService
    
    B->>G: join_game + Auth Context (JWT)
    G->>S: validate user identity
    S->>S: assign Seat X to User ID (uuid-1)
    S->>S: attach socket (abc) as active transport
    G-->>B: joined_as { role, userId }
```

**Pros:**
- cleanest match history linkage for Prisma
- natural fit for matchmaking
- clean reconnection model for logged-in users

**Cons:**
- requires websocket auth bridging (verifying JWT on socket connect or join payload)
- requires careful handling if guests/anonymous players are allowed

### Option B — Use a stable abstract player key
In this model, seat ownership is not directly raw `user.id`, but an abstract key like `user:42` or `guest:abc123`.

**Pros:**
- supports both authenticated users and guests with the same shape
- reduces special cases in the game service

**Cons:**
- requires one more abstraction layer (mapping keys to real DB users later)

---

## What Parts Of The Code Will Be Affected

Expect this evolution to touch several specific layers:

1. **`game.types.ts`:** `players.X` and `players.O` will evolve from `string` (socket id) to an object like `{ userId: string, activeSocketId: string | null }`.
2. **`GameGateway`:** Will need to validate the user identity before passing it to `joinGame`.
3. **`GameService`:** Move/replay logic will check `if (seat.userId === requestingUserId)` instead of `if (seatSocket === client.id)`.
4. **`processPlayerDisconnection(...)`:** Disconnecting the socket no longer destroys the seat immediately; it just sets `activeSocketId = null`. A timeout or a strict forfeit rule must then decide what happens to the stable seat.

---

## Safe Migration Strategy

The safest approach is progressive. Do not rewrite everything at once.

```mermaid
timeline
    title Progressive Identity Migration
    Phase 1 : Types : Redefine GameState players shape to separate User ID and Socket ID
    Phase 2 : Gateway : Inject authenticated User ID during join_game payload
    Phase 3 : Service : Update move/replay checks to use User ID instead of Socket ID
    Phase 4 : Reconnect : Allow a returning User ID to overwrite the activeSocketId of their seat
    Phase 5 : Database : Persist finished games to Prisma using the validated User IDs
```

---

## Practical Product Questions To Answer First

Before coding, the team should answer these questions:
1. **Guests:** Can guests play, or only authenticated users?
2. **Reconnection:** If a user refreshes, do they automatically recover their seat?
3. **Multi-tab:** Can the same authenticated user open multiple tabs? (Who owns the active socket?)
4. **Grace Period:** What happens if a player disconnects briefly during a live game? (Immediate forfeit vs. 30s reconnect window).

---

## Handoff Summary

The current game engine is already working, but its authority model is still transport-based.
The next major evolution is to bridge those worlds:
- **stable authenticated player identity** (owns the seat, saves the history)
- **temporary live socket transport** (submits the moves, receives updates)

This is the most important architectural bridge before deeper persistence and multi-game expansion.

---

## Suggested Next Reading

After this page, the recommended next pages are:
1. **Persistence, Match History, and Stats**
2. **Design Guide for a Second Game**
3. **Vacation Handoff / Suggested Work Order**