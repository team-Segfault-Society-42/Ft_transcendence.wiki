## TL;DR

The chosen second game is **Three Men's Morris**.

This is a great candidate because our project already has a working real-time game foundation:
- backend-authoritative game state
- websocket room synchronization
- player / spectator roles
- replay flow
- finished game history endpoint.

Our goal isn't to rebuild everything from scratch.  
Instead, a good approach could be to:
1. reuse the realtime infrastructure we already built
2. keep Three Men's Morris rules nicely separated from our current game's rules
3. connect this second game to the same identity, persistence, history, stats, and matchmaking logic we need for the project. 

---

## Why I Wrote This Page

The project module requires us to build:
- **another distinct game**
- **user history and statistics**
- **matchmaking**
- with good **performance and responsiveness**.

I put this page together to share some thoughts on how we might approach **Three Men's Morris** as our second game, without locking us into one rigid implementation while I'm away.

---

## Current Game vs Three Men's Morris

```mermaid
flowchart LR
    subgraph Current_Game
        direction TB
        A1[3x3 board]
        A2[Direct turn-by-turn placement loop]
        A3[Last 6 visible moves rule]
        A4[Oldest visible move disappears]
        A5[Win / draw / timeout / forfeit]
    end

    subgraph Three_Mens_Morris
        direction TB
        B1[3x3 Morris layout / graph]
        B2[Placement phase]
        B3[Movement phase]
        B4[Adjacency-based movement]
        B5[Alignment / mill-style win condition]
    end
```

### Key distinction
Our current game and Three Men's Morris might both fit on a small board visually, but they have very different gameplay models.

Our current game relies on:
- backend move validation
- a disappearing-oldest-move rule
- a 6-visible-moves queue mechanic
- a direct live turn loop

Three Men's Morris naturally introduces a different match structure:
- first a **placement phase**
- then a **movement phase**
- with legal movement constrained by **board connections**
- and a **different decision model** for the players

This difference is our best argument to defend it as a "real distinct second game" during evaluations, rather than just a tiny variation of the first one.

---

## Why Three Men's Morris Can Be Defended As A Distinct Game

```mermaid
flowchart TD
    A[Three Men's Morris]
    B{Different player decisions?}
    C{Different match phases?}
    D{Different legal move model?}
    E{Different overall match feel?}
    F[Strong distinct-game story]
    G[Risk of feeling too close]

    A --> B
    B -- Yes --> C
    B -- No --> G
    C -- Yes --> D
    C -- No --> G
    D -- Yes --> E
    D -- No --> G
    E -- Yes --> F
    E -- No --> G
```

### Strong arguments in our favor
We can easily present Three Men's Morris as distinct because it introduces:
- two phases instead of one continuous placement loop
- piece movement instead of only cell occupation
- adjacency-based legal moves
- a different strategic rhythm
- a different move-history meaning
- a different win pattern and tactical reading

### A quick tip for the implementation
To make sure evaluators really see this distinction, it will help if our implementation clearly reflects these differences in our rule helpers, move validation, history format, and UI flow.

---

## What We Can Reuse Safely

```mermaid
flowchart LR
    subgraph Reuse_Safely
        direction TB
        R1[Socket room model]
        R2[Gateway event pattern]
        R3[Service orchestration]
        R4[game_updated broadcast]
        R5[player / spectator roles]
        R6[replay coordination]
        R7[identity bridge direction]
        R8[match persistence direction]
    end

    subgraph Keep_Game_Specific
        direction TB
        S1[rule helpers]
        S2[move validation]
        S3[phase transitions]
        S4[adjacency graph]
        S5[win detection]
        S6[history semantics]
        S7[board UI behavior]
    end
```

### Good reuse candidates
We already built some solid realtime patterns: room join flow, `join_game`, `play_move`, `request_replay`, `game_updated`, spectator support, backend-authoritative state updates, and the service/logic split. I highly recommend reusing these concepts to save time.

### Things that are better left specific to Three Men's Morris
We probably shouldn't force these to be identical to our current game: move structure, rule helpers, phase management, legality checks, win detection, history interpretation, and the board interaction model. Keeping them separate will make our lives easier.

---

## Recommended Architecture Strategy

```mermaid
flowchart TD
    Root[Games domain]
    Root --> A[Current game]
    Root --> B[Three Men's Morris]
    Root --> Shared[Shared helpers]

    Shared --> S1[identity direction]
    Shared --> S2[match finalization pattern]
    Shared --> S3[matchmaking concepts]
    Shared --> S4[common transport ideas]
```

### My suggestion
A safe and practical approach for us could be to:
- keep our current game stable as Game A
- add Three Men's Morris as Game B alongside it
- reuse our infrastructure patterns
- avoid trying to over-generalize the code too early

I feel this is much less risky than trying to refactor our whole current engine into a perfect universal game framework before the second game is even playable.

---

## Suggested Match Lifecycle For Three Men's Morris

```mermaid
stateDiagram-v2
    [*] --> WaitingPlayers
    WaitingPlayers --> PlacementPhase
    PlacementPhase --> MovementPhase
    MovementPhase --> FinishedWin
    PlacementPhase --> FinishedTimeout
    MovementPhase --> FinishedTimeout
    PlacementPhase --> FinishedForfeit
    MovementPhase --> FinishedForfeit
    MovementPhase --> FinishedDraw
```

### Why this matters
This lifecycle highlights a major difference from our current game:
- our current game has a direct live loop with its own queue/disappearance mechanic
- Three Men's Morris will likely need explicit phase transitions

Having these phases clearly visible in both the backend state and frontend UX will be super helpful for debugging.

---

## Ideas for the Rule Model

This is just guidance to help us align, definitely not a forced implementation!

**Phase 1 — Placement**
Each player places their pieces onto the board until both players have placed all their pieces.

**Phase 2 — Movement**
After placement is complete:
- players move one piece at a time
- moves should follow the allowed board connections
- illegal jumps should be rejected (unless we intentionally agree on a different variant)

**Winning**
We will need to agree on one clear, documented winning rule (like line / mill-based alignment) and stick to it.

**Draw policy**
It might be good to quickly define among ourselves:
- whether repeated states count
- whether we have a move limit
- whether there is a draw condition at all
- how timeout / forfeit interact with the two phases

**A friendly recommendation:**
Before diving into the code, it might be a great idea for the team to write down the exact chosen rules in a short internal note. It makes it much easier to explain our decisions during evaluations if everyone is on the same page.

---

## Three Men's Morris Move Model

```mermaid
flowchart TD
    A[Incoming move]
    B{Current phase?}
    C[Placement move]
    D[Movement move]
    E[Validate empty target cell]
    F[Validate selected piece belongs to current player]
    G[Validate adjacency / allowed edge]
    H[Apply move]
    I[Check win / draw / timeout / forfeit]

    A --> B
    B -- Placement --> C --> E --> H --> I
    B -- Movement --> D --> F --> G --> H --> I
```

### Why this is useful
This flowchart shows that Three Men's Morris probably shouldn't use the exact same move validation semantics as our current game.
Our move payload might need to represent:
- only a target placement in phase 1
- a source + a destination in phase 2

This is a great place to let Game B diverge cleanly from Game A.

---

## Three Men's Morris History Model

```mermaid
flowchart LR
    Root((TMM History))
    
    Root --> P[Placement]
    P --> P1[piece placed]
    P --> P2[target node]
    P --> P3[player]
    
    Root --> M[Movement]
    M --> M1[source node]
    M --> M2[destination node]
    M --> M3[player]
    
    Root --> MO[Match Outcome]
    MO --> W[winner]
    MO --> ER[endReason]
    MO --> D[date]
    
    Root --> UV[User Value]
    UV --> R[replay]
    UV --> PH[profile history]
    UV --> S[stats]
```

### Why this matters
The subject explicitly asks for user history, statistics, and matchmaking. We shouldn't treat Game B's history as an afterthought. Designing Three Men's Morris with a persistable match story in mind from the start will save us a lot of headaches later.

### Practical implication
We can try to pick a history representation that will be easy to understand later:
- which phase the move belongs to
- what the move meant
- how the final match can be reconstructed or summarized for the user profile

---

## Persistence and Stats Direction For Three Men's Morris

```mermaid
flowchart LR
    A[TMM match ends] --> B[Finalize match]
    B --> C[(Persist Match)]
    C --> D[Link to real users]
    D --> E[Update stats]
    E --> F[Expose history]
```

### Expected direction
For Three Men's Morris, let's aim for the same persistence story we have planned for the current game: the finished match becomes a DB record, links to real users, updates stats, and appears in the user history.

Even if Game A and Game B have different rules, keeping their database logic consistent will make our backend much cleaner.

---

## Matchmaking Direction For Three Men's Morris

The project module requires a matchmaking system for the second game, but we don't necessarily need to overcomplicate it with a massive multi-queue architecture. 

A minimal and completely valid direction could simply be:
- a user chooses Three Men's Morris
- the user enters a waiting state for that game
- when another compatible player is available, our backend creates a Three Men's Morris match
- both players are assigned to that match
- the finished match eventually contributes to user history and statistics

```mermaid
flowchart LR
    A[User chooses TMM] --> B[Enter waiting state]
    B --> C{Compatible player found?}
    C -- No --> D[Keep waiting]
    C -- Yes --> E[Create TMM match]
    E --> F[Assign players & Join live room]
```

---

## Spectators and Three Men's Morris

Our current architecture already supports spectators at the room level (extra clients can join, receive live `game_updated` events, but cannot play). We can likely reuse that exact same spectator model for Three Men's Morris without too much extra effort.

---

## Files / Layers We Will Likely Touch

```mermaid
flowchart TD
    A[Three Men's Morris work]
    A --> B[Game B rules / logic]
    A --> C[Game B types / move model]
    A --> D[Game B service / orchestration]
    A --> E[Frontend Game B UX]
    A --> F[Persistence integration]
    A --> G[Matchmaking integration]
```

**Likely Game B specific work:** logic helpers, types, move handling, phase-aware validation, board rendering.
**Likely shared evolution:** identity model, persistence / match finalization, stats direction, matchmaking infrastructure, history exposure.
**Areas to protect:** Let's try to be careful not to accidentally break our current working game while adding this one (especially the live flow, replay, and spectator behavior).

---

## Potential Traps to Avoid

```mermaid
flowchart TD
    A[Potential traps]
    A --> B[Feeling too close to current game]
    A --> C[Over-abstracting too early]
    A --> D[Unclear phase transitions]
    A --> E[Unclear move representation]
    A --> F[Forgetting history/stats]
```

1. **Feeling too similar to our first game:** If Three Men's Morris doesn't visibly differ in its phases, movement, and win logic, our "distinct game" argument might fall flat during the evaluation.
2. **Over-abstracting before Game B is playable:** If we try to build a universal multi-game engine right away, we might slow ourselves down. Let's build the game first!
3. **Unclear phase transitions:** If the code doesn't strictly separate the placement and movement phases, bugs will likely creep in.
4. **Unclear move format:** It's worth deciding early whether Game B moves are represented as "placement only" vs "source + destination" so the front and back end stay aligned.
5. **Leaving persistence for the very end:** Since the subject requires it, Game B shouldn't be built as a completely disconnected toy feature.

---

## A Suggested Work Order

```mermaid
flowchart TD
    A[Stabilize identity direction]
    B[Stabilize finished-match persistence direction]
    C[Write down our chosen TMM rules]
    D[Model TMM phases and moves]
    E[Build live TMM gameplay]
    F[Connect TMM to persistence/history]
    G[Connect TMM to matchmaking]
    H[Polish UX and evaluation demo path]

    A --> B --> C --> D --> E --> F --> G --> H
```

**Why this order makes sense:** Identity and persistence affect both of our games. It's safer to have those stable first. Also, matchmaking is much easier to implement once the live game actually works.

---

## What Would Be a Great Outcome?

A really strong outcome for us would be:
- our first game still works perfectly
- Three Men's Morris is clearly recognizable as a different game
- it works live in realtime (players and spectators)
- finished matches can be linked to users
- history / stats direction is in place
- we have a working matchmaking entry for it

This gives us a much stronger story for the evaluation than having a heavily abstracted but unfinished multi-game system. Good luck team!

---

## Suggested Next Reading

After this page, the recommended next page is:
1. **Vacation Handoff / Suggested Work Order**