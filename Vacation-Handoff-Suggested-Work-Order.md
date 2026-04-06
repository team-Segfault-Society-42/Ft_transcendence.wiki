## TL;DR

While I'm away, our project already has a really solid base to build upon:
- the current realtime game works
- the backend is authoritative
- spectators already exist at the room level
- the replay flow works
- finished game history already exists for the current game

The main things that still need our attention are:
1. **stabilizing the identity direction** (socket-based vs real-user-based ownership)
2. **connecting finished matches** to persistence, history, and stats
3. **building Three Men's Morris** as a clearly distinct second game
4. **adding a minimal matchmaking flow** for that second game

The goal of this page isn't to force a rigid roadmap, but just to leave a practical work order that should reduce risk and help keep momentum while I'm out.

---

## Suggested Roadmap

```mermaid
flowchart TD
    A[Stabilize identity direction] --> B[Persist finished matches]
    B --> C[Expose user-linked history / stats]
    C --> D[Build Three Men's Morris live gameplay]
    D --> E[Add TMM matchmaking]
    E --> F[Polish spectator UX / demo path]
```

### A Practical Priority Order

**Do first**
These are the most strategic foundations:
- clarify how game seats should eventually relate to real users
- define how a finished match should be persisted
- make sure the current game remains stable while those decisions are made

**Do after**
Once the foundations are clear:
- build Three Men's Morris live gameplay
- define its move representation and phase transitions
- connect it to history/stats persistence

**Can wait a little**
These are valuable, but safer after the core loop is stable:
- richer spectator discovery UX
- more advanced replay UI
- extra polish around profile/history pages
- more ambitious matchmaking improvements

---

## Current Mental Model To Keep

```mermaid
flowchart LR
    A[Frontend sends intent] --> B[Backend validates rules]
    B --> C[Backend owns GameState]
    C --> D[Broadcast game_updated]
    D --> E[Players render]
    D --> F[Spectators render]
```

### Why this matters
Our current backend-authoritative realtime flow is one of the strongest parts of the codebase. If possible, it's really worth keeping these ideas stable:
- frontend sends intent
- backend validates
- backend owns the live state
- clients mostly re-render from server state
- spectators stay read-only

That foundation is already working great and probably doesn't need to be reinvented.

---

## Safe Areas To Work In

```mermaid
flowchart TD
    A[Safer work areas]
    A --> B[New TMM-specific logic]
    A --> C[New TMM-specific types]
    A --> D[New frontend page / board for TMM]
    A --> E[Persistence code in service layer]
    A --> F[History / stats exposure]
    A --> G[Minimal matchmaking flow for TMM]
```

These areas are relatively safe because they can be added without immediately destabilizing our current game:
- a new game-specific module / folder structure for Three Men's Morris
- new types for TMM moves and phases
- new rule helpers for TMM
- a separate frontend page / board UI for TMM
- persistence hooks in the orchestration layer
- stats / history pages or endpoints
- a minimal matchmaking waiting flow for TMM

---

## Riskier Areas To Touch

```mermaid
flowchart TD
    A[Riskier areas]
    A --> B[assignPlayerRole]
    A --> C[playMove]
    A --> D[processPlayerDisconnection]
    A --> E[players.X / players.O identity model]
    A --> F[anything mixing socket id and user id]
```

### Why these are risky
These are the parts where small changes can have big side effects.

**`assignPlayerRole(...)`**
This affects: seat ownership, when the game starts, spectator assignment, and future reconnect behavior.

**`playMove(...)`**
This affects: turn checks, timeout checks, move validation, final state detection, and realtime sync correctness.

**`processPlayerDisconnection(...)`**
This affects: forfeit behavior, player seat cleanup, replay state consistency, and future reconnect logic.

**`players.X` / `players.O`**
This is the heart of the future identity migration. Changing it casually can ripple into gameplay authority, replay permissions, disconnect handling, and match persistence assumptions.

---

## File Map By Topic

**1. Identity bridge**
If working on the shift from socket-centric gameplay toward real-user-linked gameplay:
- `backend/src/modules/game/game.types.ts`
- `backend/src/modules/game/game.service.ts`
- `backend/src/modules/game/game.gateway.ts`
- auth / JWT flow
- frontend join flow

**2. Finished match persistence**
If working on match history / stats / DB persistence:
- Prisma schema
- future `Match`-related persistence code
- `game.service.ts`
- any shared match-finalization helper
- profile/history/stat endpoint/page work

**3. Three Men's Morris gameplay**
If working specifically on the second game:
- new TMM-specific logic helpers
- new TMM-specific types
- new TMM-specific service flow
- new frontend board/page/UX
- move payload design
- phase transition modeling

**4. Matchmaking**
If working on matchmaking for TMM:
- waiting-state / queue logic
- match creation path
- player assignment flow
- route / room entry logic for the created match

**5. Spectator improvements**
If working on spectator-related UX:
- active live game discovery
- spectator entry flow
- spectator-specific labels / UI
- optional route-level spectator mode

---

## Suggested Work Order In More Detail

```mermaid
flowchart TD
    A[1. Keep current game stable]
    B[2. Clarify identity direction]
    C[3. Define finished-match persistence shape]
    D[4. Build TMM rules / phases / move model]
    E[5. Make TMM playable live]
    F[6. Connect TMM to persistence/history]
    G[7. Add TMM matchmaking]
    H[8. Add polish / demo improvements]

    A --> B --> C --> D --> E --> F --> G --> H
```

**1. Keep the current game stable:** Before changing deep things, it's worth making sure the current game remains a reliable reference implementation.
**2. Clarify identity direction:** Decide how seats should eventually belong to authenticated users instead of just sockets.
**3. Define finished-match persistence shape:** Agree on what a finished match DB record should contain before writing the code.
**4. Build TMM rules / phases / move model:** Define phases, move representation, and legal moves.
**5. Make TMM playable live:** Connect it to the current realtime transport pattern.
**6. Connect TMM to persistence/history:** Make sure finished TMM matches go to the database.
**7. Add TMM matchmaking:** A minimal flow is enough (select game -> waiting state -> paired -> match created).
**8. Add polish:** Only after the core path works well.

---

## Smoke Test Checklist

After any meaningful change, it would be great to quickly re-check the core flow.

### Current game smoke tests
- can create a game
- first client becomes X, second becomes O, third becomes spectator
- turns still alternate correctly
- invalid moves are still rejected
- replay still works
- timeout still works
- forfeit still works
- `GET /game/:id/history` still works for finished games

### Identity/persistence smoke tests
Once identity or persistence starts changing:
- the right player is still allowed to move
- spectators still cannot play
- finished matches are not duplicated in the DB
- stats update once, not multiple times
- history is linked to the correct users

### Three Men's Morris smoke tests
Once TMM exists:
- can start a TMM match
- placement phase works
- movement phase starts correctly
- illegal moves are rejected
- win condition works
- finished match enters the expected persistence path
- matchmaking creates the right game type

---

## If Time Is Short

```mermaid
flowchart LR
    A[Protect current game] --> B[Get TMM playable]
    B --> C[Make TMM history/stats valid]
    C --> D[Add minimal matchmaking]
```

A very pragmatic order could simply be:
1. do not break the current game
2. get Three Men's Morris playable in realtime
3. make sure finished TMM matches can contribute to history/stats
4. add a minimal working matchmaking entry

That would already tell a very strong story for the second-game module.

---

## Things That Can Probably Wait

These are useful, but probably not the highest priority during an absence period:
- advanced generic refactors
- universal abstractions for all possible future games
- full spectator product UX
- advanced ranking-based matchmaking
- heavy replay visualization work
- deep UI polish before the second game loop works

---

## Common Pitfalls To Avoid

**1. Refactoring too much before TMM exists:** It's easy to lose time trying to build a perfect shared engine too early.
**2. Mixing persistence into low-level rule helpers:** Keeping pure rules and orchestration separated is still a solid idea.
**3. Building TMM without a clear move model:** If source/destination / phase semantics are unclear, frontend and backend will drift apart.
**4. Forgetting that the module expects history + matchmaking:** TMM shouldn't be treated as a disconnected toy mode.
**5. Breaking the current game:** The current game is incredibly valuable as a stable reference path. Let's try to protect it!

---

## Final Note

Nothing in this page is meant to be a rigid order from above! It's just the path that currently seems the safest to me based on our existing architecture and goals.

If the team finds a better route while keeping the current game stable and hitting the module requirements, that's completely fine. Have fun, and good luck!

---

## Suggested Reading Order

If someone joins this topic from scratch, a practical reading order would be:
1. **Game Architecture Overview**
2. **Real-Time Game Flow**
3. **Current State, Gaps, and Extension Points**
4. **Bridging Game Identity with Real Users**
5. **Persistence, Match History, and Stats**
6. **Design Guide for Three Men's Morris**
7. **Vacation Handoff / Suggested Work Order**