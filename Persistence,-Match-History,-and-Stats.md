## TL;DR

Today, the live game works in memory and can expose finished move history, but it does **not yet persist finished matches** to the database.

The next goal is to move from:

- live game state only
- temporary history endpoint
- socket-centric seats

to:

- persisted finished matches
- user-linked match history
- reliable stats updates
- a clean foundation for matchmaking and a second game

---

## Current State vs Target State

```mermaid
flowchart LR
    subgraph Current Architecture
        A1[Live GameState in memory]
        A2[GET /game/:id/history]
        A3[User profile exists]
        A4[No Match persistence yet]
        A5[Wins/losses/draws exist on User]
        A1 --> A2
        A3 --> A5
    end

    subgraph Target Architecture
        B1[Live GameState in memory]
        B2[(Finished match persisted)]
        B3[Match linked to real users]
        B4[History pages / stats / recap]
        B5[Foundation for matchmaking]
        B1 -->|Game Ends| B2 --> B3 --> B4
        B3 --> B5
    end
```

---

## What Already Exists

### In the live game flow
The game already supports:
- finished game states
- explicit end reasons
- move history capture
- a REST endpoint for finished game history
- replay reset after game end.

### In auth and user management
The project already supports:
- authenticated users
- JWT login
- `GET /auth/me`
- a `User` model
- profile data exposed to the frontend.

### In your schema direction
Based on the schema shared in this handoff:
- `dev` already has `User`
- the work-in-progress schema already moves toward a `Match` model linked to users
- XP / level progression is already being anticipated

So the project already has both sides of the bridge: a working live engine and a persistence direction. What is missing is the connection between them.

---

## Current Persistence Gap

```mermaid
flowchart TD
    LiveGame[Live game ends]
    EndReason[win / draw / timeout / forfeit]
    History[movesGameHistory available]
    Lost((Lost on Server Restart))

    LiveGame --> EndReason
    LiveGame --> History
    EndReason -.->|No DB record created yet| Lost
    History -.->|No DB record created yet| Lost
```

**What this means today:**
When a game finishes, the game state is updated correctly in memory, the UI can show the result, and the move history can be returned via REST. But the match is not yet stored as a persistent DB record. 

History exists only as long as the live game exists in memory. User-linked match history cannot yet be considered reliable.

---

## Target Persistence Flow

```mermaid
sequenceDiagram
    participant Player as Player Action / Timeout
    participant Gateway as GameGateway
    participant Service as GameService
    participant Logic as game.logic.ts
    participant Prisma as Prisma DB
    participant UserStats as User Stats Update

    Player->>Gateway: play_move / disconnect
    Gateway->>Service: playMove(...) or processPlayerDisconnection(...)
    Service->>Logic: apply rules / compute final state
    Logic-->>Service: GameState finished
    
    rect rgb(200, 255, 200)
    Note over Service,Prisma: New Persistence Block
    Service->>Prisma: create Match record
    Service->>UserStats: update wins/losses/draws/xp/level
    end
    
    Service-->>Gateway: updated GameState
    Gateway-->>Clients: game_updated
```

**Important idea:**
Persistence should happen after the game reaches a terminal state (`win`, `draw`, `timeout`, `forfeit`). Not during low-level rule helpers.

---

## Recommended Responsibility Split

```mermaid
flowchart LR
    Logic[game.logic.ts] -->|pure game rules| Service[GameService]
    Service -->|orchestration| DB[(Prisma persistence)]
    Service -->|orchestration| Stats[User stats update]
    Front[Frontend] -->|render only| Service
```

### Keep this separation

**`game.logic.ts`**
Should stay responsible for winner detection, draw detection, move application, replay reset, queue/disappearing logic.

**`GameService`**
Should be the orchestration layer for detecting terminal state, deciding when to persist, deciding which users are linked to the finished match, updating user stats, and coordinating match history behavior.

**Prisma / DB layer**
Should be responsible for creating a match record, linking users to a match, storing scores, result, date, and later exposing user history / stats APIs.

**Strong recommendation:**
Do not put Prisma writes directly into `game.logic.ts`.

---

## What Should Be Persisted

Instead of abstract concepts, here is the exact data shape the team should aim to persist when a match finishes. 

### 1. Database Visualization (Prisma Model Target)
```mermaid
flowchart LR
    Root((Finished Match))
    
    Root --> Who[Who]
    Who --> P1[player1]
    Who --> P2[player2]
    Who --> W[winner]
    
    Root --> Result[Result]
    Result --> ER[endReason]
    Result --> S[scores]
    Result --> D[date]
    
    Root --> RH[Replay / History]
    RH --> MH[move history]
    RH --> OM[optional metadata]
    
    Root --> FS[Future Stats]
    FS --> XP[xp]
    FS --> LI[level impact]
    FS --> RHooks[ranking hooks]
```

### Minimum useful persisted information
A good minimal finished match record should be able to tell:
- who played
- who won, or whether it was a draw
- why the match ended
- when it happened
- what the score/result was
- optionally the move sequence

The current live engine already exposes or computes all of this.

---

## User and Match Relationship Direction

Based on the schema you shared, the project is moving toward a relationship like this:

```mermaid
erDiagram
    USER ||--o{ MATCH : "as player1"
    USER ||--o{ MATCH : "as player2"
    USER ||--o{ MATCH : "as winner"

    USER {
        int id
        string email
        string username
        int wins
        int losses
        int draws
        int xp
        int level
    }

    MATCH {
        int id
        int player1Id
        int player2Id
        int winnerId
        int scoresP1
        int scoresP2
        datetime date
    }
```

This direction already supports user-linked history, winner tracking, score tracking, progression systems, and future leaderboard logic.

---

## Stats: Current vs Future

**Current stats**
The current `User` model already contains `wins`, `losses`, `draws`. The frontend profile page already reads profile data and displays derived information.

**Future stats**
Stats can evolve toward persistent match count, per-game ratios, XP and level, streaks, recent matches, and leaderboard-ready fields.

**Important design choice:**
The team should decide whether stats are updated directly at match finalization time, derived later from persisted match records, or mixed (fast counters + raw match history).

---

## Three Safe Persistence Strategies

```mermaid
flowchart LR
    A[Strategy 1<br>Persist only finished matches]
    B[Strategy 2<br>Persist finished matches + move history]
    C[Strategy 3<br>Persist full live state progression]

    A --> A1[Simplest]
    B --> B1[Good balance]
    C --> C1[Most complex]
```

**Recommended balance:**
For your current project stage, **Strategy 1 or 2 is the healthiest direction.**

---

## Best Place To Trigger Persistence

**Recommended trigger:**
Persist the match once the game enters a terminal state inside the service/orchestration layer.

**Good candidates:**
- after `playMove(...)` detects finish
- after `processPlayerDisconnection(...)` creates a forfeit result
- possibly inside a dedicated match-finalization helper called by both.

### Suggested Finalization Pattern

```mermaid
flowchart TD
    A[Game action]
    B{Did game become finished?}
    C[Return live state only]
    D[Finalize finished match]
    E[(Persist match to DB)]
    F[Update user stats]
    G[Return final state]

    A --> B
    B -- No --> C
    B -- Yes --> D --> E --> F --> G
```

Why this pattern is useful:
It gives the team a clean mental model. The live loop continues normally while the game is active; special finalization happens only once; persistence and stats remain explicit and centralized.

---

## Risks / Pitfalls

**1. Writing to DB from the wrong layer:** If Prisma writes are pushed too low into the rules helpers, the code will become harder to reason about.
**2. Updating user stats without reliable player identity:** If seat ownership is still socket-centric, stats persistence may become fragile or wrong.
**3. Double-persisting the same match:** If finalization logic is scattered, the same match may be recorded twice.
**4. Treating current history endpoint as full persistence:** `GET /game/:id/history` is useful, but it is not a substitute for DB-backed history.

---

## Suggested Work Order

```mermaid
flowchart TD
    A[Stabilize player identity model]
    B[Define finished match persistence shape]
    C[Create single match finalization path]
    D[(Persist finished matches)]
    E[Update user stats]
    F[Expose user-linked history]
    G[Add replay/history UI if desired]

    A --> B --> C --> D --> E --> F --> G
```

This order reduces the risk of building stats on top of unstable identity assumptions.

---

## Minimal Good Outcome

A good short-term outcome would be:
- finished matches are persisted
- matches are linked to real users
- wins/losses/draws are updated consistently
- the project can expose user-linked match history
- move history is either stored or at least available for future replay work

That would already be a major step toward profile value, evaluation clarity, second-game reuse, and matchmaking readiness.

---

## Suggested Next Reading

After this page, the recommended next pages are:
1. **Design Guide for a Second Game**
2. **Vacation Handoff / Suggested Work Order**