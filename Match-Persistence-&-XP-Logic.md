# Match Persistence & XP Logic

This page describes how games are finalized and how user progression is calculated in the backend.

> Real file: `backend/src/modules/game/matches.service.ts`

## 💾 The Record Transaction

When a match ends, `MatchesService.recordMatch()` executes a Prisma `$transaction` to ensure that either everything is saved correctly, or nothing is changed (preventing corrupted stats).

### 1. Data Atomicity

The transaction performs four key actions in order:

1. **Game Creation** — saves `player1Id`, `player2Id`, `scoresP1`, `scoresP2`, `winnerId`, and `endReason` into the `Game` table.
2. **Move Logging** — iterates through the match history array to insert every move into the `Move` table. `playerId` is derived from move order parity: even index → `player1`, odd index → `player2`.
3. **Stats & XP Update** — increments `wins`/`losses`/`draws`, `xp`, and `totalGames` for both players depending on the outcome.
4. **Achievement Check** — calls `AchievementsService.handleMatchAchievements()` inside the same transaction so achievement unlocks are atomic with the rest of the match data.

```
Match Ends
  -> MatchesService.recordMatch()
      -> tx.game.create()
      -> tx.move.createMany()
      -> tx.user.update() x2  (stats + XP)
      -> AchievementsService.handleMatchAchievements()
```

### 2. Validation Guards

Before the transaction runs, two checks are enforced:

- A player **cannot play against himself** (`player1Id === player2Id` → `400 BadRequestException`).
- The `winnerId`, if provided, **must be one of the two players** → `400 BadRequestException`.
- Any unexpected error inside the transaction is caught and re-thrown as `500 InternalServerErrorException`.

## 📈 XP & Rewards System

XP is awarded inside the transaction immediately after the game record is created:

| Result | XP Gained | Stat Updated |
| :--- | :--- | :--- |
| **Winner** | +20 XP | `wins` |
| **Loser** | +5 XP | `losses` |
| **Draw (both players)** | +10 XP | `draws` |

`totalGames` is always incremented by 1 for both players regardless of outcome.

## 📊 History Formatting (`getFinishedGamesHistory`)

`getFinishedGamesHistory(userId)` returns matches ordered by date descending. It does not return raw DB rows — it reformats each match from the caller's perspective:

- **`result`** — computed as `WIN`, `LOSS`, or `DRAW` based on whether `winnerId === userId` or `winnerId === null`.
- **`myScore` / `oppScore`** — dynamically mapped so the frontend never needs to know if the user was `player1` or `player2`.
- **`opponent`** — returns `{ username, avatar }` of the other player via Prisma `include`.

| Returned field | Source |
|---|---|
| `id` | `Game.id` |
| `date` | `Game.date` |
| `result` | computed from `Game.winnerId` vs `userId` |
| `myScore` | `scoresP1` or `scoresP2` depending on side |
| `oppScore` | the other score |
| `opponent.username` | `player1.username` or `player2.username` |
| `opponent.avatar` | `player1.avatar` or `player2.avatar` |

## 📋 Leaderboard (`getGameLeaderboard`)

`getGameLeaderboard(sortBy)` returns the **top 10 users** sorted by the chosen criteria. Accepted values: `xp` (default), `wins`, `totalGames`.

| Returned field | Source |
|---|---|
| `id` | `User.id` |
| `username` | `User.username` |
| `xp` | `User.xp` |
| `wins` | `User.wins` |
| `totalGames` | `User.totalGames` |

## Examples

```bash
# Get match history for user 1
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1/history

# Get leaderboard sorted by wins
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=wins"

# Get leaderboard sorted by total games played
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=totalGames"
```