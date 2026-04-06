## Purpose

This page summarizes:

- what is already implemented and working
- what is still missing
- what the current code already anticipates
- where the safest extension points are
- which areas are more sensitive and should be modified carefully

This page is intended as a technical handoff for continuing the game module without losing the current working real-time foundation.

---

## Current State Summary

The current implementation already provides a working backend-authoritative real-time game loop.

Today, the system supports:

- HTTP game creation
- in-memory live game storage
- real-time synchronization through Socket.IO
- role assignment for `X`, `O`, and `spectator`
- move validation on the backend
- winner / draw / timeout / forfeit end states
- replay voting and replay reset
- move history capture for finished games
- a basic bridge for displaying user profile data inside the game UI

This means the game engine is no longer frontend-driven.  
The backend is already the live source of truth.

---

## What Is Already Working

### 1. Server-authoritative live game state
The current `GameState` lives on the backend and is updated only through backend logic.

This is important because:
- rules are enforced in one place
- all clients stay synchronized
- future persistence is easier to add
- future matchmaking and spectator features can rely on the same state model

### 2. Clear role model
The current role assignment already supports:
- player `X`
- player `O`
- spectators for any additional sockets joining the same room

This means the backend already has the minimal structure needed for:
- 2-player gameplay
- spectator support at room level

### 3. Replay flow
Replay already exists as a coordinated multi-user action:
- only players can request it
- both players must vote
- once both votes are present, the board is reset cleanly

This is already a solid multi-user synchronization feature.

### 4. Finished game move history
The current game records move history in play order and exposes it for finished games through:
`GET /game/:id/history`

This is already useful for:
- post-game recap
- replay visualization
- later persistence
- match history UI

### 5. Frontend / backend responsibility split
The frontend:
- emits intent
- stores the latest state
- renders the UI

The backend:
- validates
- mutates the game state
- broadcasts updates

This separation is one of the strongest parts of the current architecture.

### 6. Existing auth foundation
The project already has:
- register
- login
- logout
- `GET /auth/me`
- JWT cookie handling
- a user model in Prisma

So user identity already exists in the project, even though it is not yet the true authority for live game seats.

### 7. Existing DB direction
The current dev schema already supports user profile data and basic stats.
A work-in-progress schema already points toward:
- Match
- user-linked matches
- winner tracking
- scores
- XP / level progression

This means the project already has a natural persistence direction.

---

## What Is Not Done Yet

### 1. Game identity is still socket-centric
The biggest missing piece is that live game authority is still based on:
- `client.id`
- not authenticated user identity

At the moment:
- `players.X` and `players.O` store socket ids
- profile data is attached separately for display
- the user profile is not yet the true owner of the seat

This is the most important architectural gap.

### 2. Live game state is not persisted
Games currently live in:
`Map<string, GameState>`

This means:
- active games disappear on server restart
- finished matches are not automatically stored in DB
- user history is not yet backed by persisted match records

### 3. Spectator support exists, but only at room level
The current backend already supports spectators joining a known game room.
What does not exist yet:
- active game listing
- live match discovery
- a dedicated spectator entry flow
- public/private spectating policy
- spectator-specific UI beyond sharing the normal board UI

So spectator support exists technically, but not yet as a complete product feature.

### 4. Reconnection is not user-based
Because the game is socket-centric:
- refreshing the page creates a new socket
- reconnecting is not yet mapped to a stable authenticated user
- reclaiming a previous player seat is not implemented as a user-driven flow

This will matter a lot for polish and reliability.

### 5. No persistence bridge between finished game and match history yet
The current engine can finish a match and expose history, but it does not yet:
- create a Match DB record
- update player stats from completed matches in a unified way
- expose user-linked match history through the database

### 6. Matchmaking is not implemented yet
Game creation currently happens through direct game creation and direct room join.
Missing pieces:
- queueing
- pairing two compatible players
- match creation from matchmaking
- leaving a queue
- protecting against duplicate match assignment

### 7. No second-game architecture yet
The current engine is specific to the current game rules:
- board size
- queue behavior
- winner logic
- move history format
- replay flow

It is a strong first implementation, but it is not yet generalized into a clean multi-game framework.

---

## What The Current Code Already Anticipates

Even though several features are not finished yet, the current code already contains useful hooks for future work.

### 1. `playerProfiles` already anticipates user-linked gameplay
The game state already contains:
```typescript
playerProfiles: {
  X: PublicPlayerProfile | null;
  O: PublicPlayerProfile | null;
}
```
This is important because it shows the game model was already prepared to display real user data inside a live match. Even if authority is still socket-based, the shape already anticipates user-aware gameplay.

### 2. `movesGameHistory` already anticipates recap / persistence / replay UI
The game state already records:
`movesGameHistory: number[]`

This is already a bridge toward:
- move-by-move replay
- post-game history pages
- match persistence
- stats extraction
- future analytics

This is a very useful extension point.

### 3. End reasons are already modeled explicitly
The game already distinguishes:
- win
- draw
- timeout
- forfeit

This is valuable because later persistence and UI can use the same clear semantics.

### 4. Replay votes are already modeled as shared state
The replay system is already multi-user aware.
That means future features such as:
- rematch confirmation
- replay analytics
- post-game UX
can reuse the same coordination pattern.

### 5. Prisma schema work already points to match persistence
The work-in-progress Prisma schema introduces a Match model linked to User.
This means the project already has a natural location for:
- finished match persistence
- per-user match history
- scoreboard extraction
- progression

Even though the game engine does not write to it yet, the direction already exists.

### 6. Spectator role already anticipates spectator mode
The current role model already has:
`type PlayerRole = PlayerSymbol | 'spectator'`

This matters because spectator mode is not starting from zero.
The real-time broadcast model already supports:
- non-playing clients in the same room
- read-only live sync
- future spectator-specific features

---

## Safest Extension Points

These are the places where the code can be extended most naturally.

### 1. GameService as orchestration layer
Best place to extend when adding:
- persistence hooks
- match finalization logic
- matchmaking entrypoints
- post-game DB writes
- user-linked ownership checks

**Reason:**
- it already centralizes game lifecycle operations
- it already sits between gateway and pure logic
- it is the best place for orchestration, not rule mutation

### 2. `game.logic.ts` for pure rules only
Best place to extend when changing:
- board rules
- winner detection
- draw conditions
- move application rules
- queue/disappearing behavior

**Reason:**
- this file is already the rules layer
- it should stay as pure and reusable as possible

**Do not turn this file into:**
- DB logic
- gateway logic
- auth logic
- socket logic

### 3. `game.types.ts` for future shape evolution
Best place to extend when introducing:
- stable player identity
- game metadata
- persistence status
- spectator metadata
- multi-game abstraction

This file will likely evolve a lot as the game module becomes more mature.

### 4. Prisma Match model for persistence direction
Best place to extend when adding:
- match history
- player-linked results
- match score persistence
- progression systems
- future statistics pages

### 5. Frontend `gameStore.ts` as transport/UI boundary
Best place to extend when adding:
- new socket events
- local UI flags
- spectator-facing view state
- future replay visualization state

This store is a good boundary between websocket transport and React rendering.

---

## Sensitive Areas / Modify Carefully

These are the places where small changes can easily break the live loop.

### 1. `assignPlayerRole(...)`
This function controls:
- seat ownership
- transition from waiting to playing
- initial role assignment behavior

Any change here can affect:
- player assignment
- spectator handling
- reconnect logic
- game start timing

If you evolve identity handling, this function will likely need redesign, not just a small patch.

### 2. `playMove(...)`
This is the most sensitive live action path.
It currently combines:
- state checks
- role checks
- timeout behavior
- rule application
- state persistence into memory

A careless change here can break:
- turn order
- timeout handling
- state synchronization
- spectator correctness

### 3. `processPlayerDisconnection(...)`
This function is already critical because it decides:
- whether a player truly left
- whether the opponent wins by forfeit
- how seats are cleared
- what gets reset

This area will become even more delicate once identity is no longer socket-only.

### 4. `GameState.players`
Currently this field stores socket ids.
This field is the center of the future identity migration.
It should not be changed casually without also rethinking:
- reconnection
- disconnect logic
- replay permissions
- move permissions
- profile linkage

---

## Suggested Future Evolution Paths

This section is intentionally guidance-oriented, not prescriptive.

### Path A — Bridge socket seats to authenticated users
**Goal:**
- keep realtime behavior
- replace socket-only seat ownership with stable user-linked ownership

This is the most strategic next step.
**Expected impact:**
- gateway
- service
- game state type
- disconnect logic
- reconnection logic
- frontend join payload and/or websocket auth

### Path B — Persist finished matches
**Goal:**
- create DB match records when a game ends
- connect finished matches to real users
- expose history and statistics from Prisma

**Best moment to persist:**
After a match enters a terminal state:
- win
- draw
- timeout
- forfeit

### Path C — Build spectator product flow
**Goal:**
- move from “spectator role exists” to “user can spectate any live match”

**Needed additions:**
- active game discovery
- game visibility rules
- spectator-oriented routing or UI
- optional spectator-specific UX

### Path D — Add matchmaking
**Goal:**
- stop relying only on direct game creation + manual room join
- let users enter a queue and receive a game automatically

**This will likely require:**
- queue state
- matchmaking service or queue manager
- game creation triggered from matchmaking
- player-to-game assignment rules

### Path E — Prepare second-game support
**Goal:**
- add another distinct game with history and matchmaking support

**The current code suggests two possible approaches:**
- keep this current engine as the first game and build a second game module next to it
- progressively extract a shared core while keeping game-specific rules separate

The team should avoid over-generalizing too early. A second game that works cleanly is more valuable than an abstract framework that delays delivery.

---

## What Should Probably Stay Stable For Now

Until the next major refactor, these ideas should stay stable:
- backend remains the authoritative owner of live game state
- pure rules stay separated from gateway transport
- frontend stays mostly a synchronized renderer
- room-based broadcasting remains the main real-time sync model
- spectators continue to be read-only clients

These current choices are good foundations and should not be thrown away.

---

## Recommended Short-Term Priorities

If work continues during an absence period, the safest order is:
1. document current state clearly
2. bridge game seats to authenticated users
3. persist finished matches
4. expose user-linked match history
5. add active game discovery for spectators
6. add matchmaking
7. add a second distinct game

This order reduces the risk of building later features on top of unstable identity assumptions.

---

## Common Mistakes To Avoid

**1. Mixing rules and persistence**
Do not put Prisma writes directly into low-level rule helpers if it can be avoided.

**2. Mixing UI profile display with true gameplay authority**
Displaying a username is not the same thing as proving seat ownership.

**3. Treating spectator support as “fully done”**
Room-level spectators already exist, but discovery/product flow does not.

**4. Generalizing too early for the second game**
A second game should be delivered as a real feature, not only as an abstract architecture exercise.

**5. Refactoring identity logic without rethinking disconnect handling**
Once seats belong to users rather than sockets, disconnect rules must be revisited carefully.

---

## Handoff Summary

The current game module is already a strong first foundation.
It already provides:
- real-time backend-driven play
- role-based participation
- spectator support at room level
- replay coordination
- end-state handling
- move history collection
- a clear path toward user-linked persistence

**The most important unfinished bridge is:**
- moving from socket-based seat ownership to authenticated user-based ownership

**The second most important unfinished bridge is:**
- persisting finished matches and exposing true user-linked history

Everything else should build on top of those two evolutions.

---

## Suggested Next Reading

After this page, the recommended next pages are:
1. **Bridging Game Identity with Real Users**
2. **Persistence, Match History, and Stats**
3. **Design Guide for a Second Game**
4. **Vacation Handoff / Suggested Work Order**