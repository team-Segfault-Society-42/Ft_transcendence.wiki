
# Next Steps

## Purpose
This page summarizes the most relevant next steps based on the current state of the project. It is not meant to be a rigid roadmap. The goal is to keep the team aligned on what matters most next, especially around the live game module, persistence, and the second game.

---

## Current Direction
The project already has a working real-time game foundation:
- Backend-authoritative live game state.
- WebSocket synchronization.
- Player / spectator roles at room level.
- Replay flow and finished game history endpoint.
- Auth and user foundations already present elsewhere in the project.

The next steps are mostly about extending that base cleanly.

---

## Main Priorities

### 1. Bridge live game identity to real users
The current live game flow is still mostly socket-centric.
- **Next step:** Move gameplay authority away from raw socket IDs and connect match ownership to stable user identity.
- **Why:** This unlocks real user-linked match history and makes matchmaking/reconnect behavior reliable.

### 2. Persist finished matches properly
Matches are not yet fully persisted as user-linked database records.
- **Next step:** Define the persistence shape in Prisma and trigger storage upon terminal game states.
- **Why:** To make user history and statistics real and reliable.

### 3. Build Three Men's Morris as the second game
The second game direction is now Three Men's Morris (TMM).
- **Next step:** Model the placement and movement phases. Implement a game-specific move representation while keeping rule helpers separate from the current game.
- **Why:** This fulfills the requirement for a second game with distinct logic and its own matchmaking.

### 4. Add matchmaking for the second game
- **Next step:** Implement a waiting queue where users requesting a TMM match are paired and then redirected to a live game room.
- **Why:** The module requires functional matchmaking for the second game.

### 5. Improve spectator experience
- **Next step:** Improve the UX for watching ongoing games and decide on a discovery mechanism (list of live matches).
- **Why:** Technical support is there; the remaining work is mostly product flow and UI.

---

## Secondary Priorities
- **User management:** Expand profile features and integration with game data.
- **API consistency:** Improve endpoint validation and business rules.
- **Test coverage:** Add smoke tests for the complete game loop and persistence.

---

## Suggested Work Order

```mermaid
flowchart TD
    A[Stabilize identity direction]
    B[Persist finished matches]
    C[Connect history and stats to users]
    D[Define Three Men's Morris rules and move model]
    E[Build live Three Men's Morris gameplay]
    F[Add Three Men's Morris matchmaking]
    G[Improve spectator / profile / polish]

    A --> B --> C --> D --> E --> F --> G
````

-----

## Things To Avoid

  - Over-refactoring the current game before the second game exists.
  - Mixing Prisma writes directly into low-level rule helpers.
  - Keeping seat ownership tied only to socket identity for too long.
  - Building the second game without a clear persistence plan.

-----

## Current Focus Summary

If the team needs the shortest path, prioritize:

1.  Stabilizing identity direction.
2.  Persisting finished matches.
3.  Building the Three Men's Morris core loop.
4.  Adding matchmaking for the second game.

-----

## Related Pages

* [Game Module Index](Game-Module-Index)
* [Where to Start in the Code](Where-to-Start-in-the-Code)
* [Bridging Game Identity with Real Users](Bridging-Game-Identity-with-Real-Users)
* [Persistence, Match History, and Stats](Persistence,-Match-History,-and-Stats)
* [Design Guide for Three Men's Morris](Design-Guide-for-Three-Men's-Morris)
* [Vacation Handoff Suggested Work Order](Vacation-Handoff-Suggested-Work-Order)

<!-- end list -->



