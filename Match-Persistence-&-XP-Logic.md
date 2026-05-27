# Match Persistence & XP Logic

## TL;DR

- Finished matches are saved in `backend/src/modules/game/matches.service.ts`.
- `recordMatch()` runs a Prisma transaction.
- The transaction writes:
  - `Game`
  - `Move[]`
  - user stats
  - XP
  - achievements
- User history is read through `GET /api/users/:id/history`.

## Transaction Flow

```mermaid
flowchart TD
    Finished["Game finished"] --> Save["GameService.saveGameToDB()"]
    Save --> Record["MatchesService.recordMatch()"]
    Record --> Tx["Prisma transaction"]
    Tx --> Game["create Game"]
    Tx --> Moves["create Move rows"]
    Tx --> Stats["update User stats and XP"]
    Tx --> Ach["AchievementsService.handleMatchAchievements()"]
```

## Validation Before Save

| Check | Error |
|---|---|
| `player1Id === player2Id` | `ERR_MATCH_SELF_PLAY` |
| `winnerId` is not one of the two players | `ERR_MATCH_INVALID_WINNER` |
| unexpected save error | `ERR_MATCH_SAVE_FAILED` |

## XP Rules

| Result | User update |
|---|---|
| Winner | `wins + 1`, `xp + 100`, `totalGames + 1` |
| Loser | `losses + 1`, `xp + 25`, `totalGames + 1` |
| Draw | `draws + 1`, `xp + 50`, `totalGames + 1` for both |

## Move Persistence

`movesGameHistory` stores flat board indexes:

```txt
position = r * 3 + c
```

`recordMatch()` maps move order to player:

| Move index | Persisted player |
|---|---|
| even | `player1Id` |
| odd | `player2Id` |

## History Formatting

`getFinishedGamesHistory(userId)` returns matches from the requested user's point of view.

| Returned field | Source |
|---|---|
| `id` | `Game.id` |
| `date` | `Game.date` |
| `result` | computed as `win`, `loss`, or `draw` |
| `myScore` | `scoresP1` or `scoresP2` depending on side |
| `oppScore` | the other score |
| `opponent.username` | other user's username |
| `opponent.avatar` | other user's avatar |

## Leaderboard

`getGameLeaderboard(sortBy)` returns top 10 users sorted by:

- `xp`
- `wins`
- `totalGames`

The controller allowlists the sort value and defaults to `xp`.

## Current Limits

- Only finished matches are saved.
- Live in-progress game state is not persisted.
- Scores are currently saved as 1/0 style values based on winner, not full board score history.

## Examples

```bash
curl -i -b cookies.txt http://127.0.0.1:1024/api/users/1/history
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users/leaderboard?sortBy=wins"
```
