# Database Consistency and Persistence Boundaries

## TL;DR

- Durable today:
  - `User`
  - `OAuthAccount`
  - finished `Game`
  - finished `Move`
  - user `wins`, `losses`, `draws`, `xp`
- Not durable today:
  - active game room state
  - socket ownership
  - replay votes
  - in-progress board
- Finished match save is transactional in `backend/src/modules/game/matches.service.ts`
- Current gap:
  - frontend wants per-user history HTTP
  - `MatchesService.getFinishedGamesHistory(userId)` exists
  - `UsersController` does not expose it

## Technical Contract

```mermaid
flowchart LR
    LiveGame["GameService activeGame Map"] -->|finished only| Save["saveGameToDB()"]
    Save --> Record["MatchesService.recordMatch()"]
    Record --> Postgres
```

| Data | Durable after backend restart? | Real source |
|---|---|---|
| user profile | yes | Prisma `User` |
| OAuth link | yes | Prisma `OAuthAccount` |
| finished match | yes | Prisma `Game` |
| finished move history | yes | Prisma `Move` |
| active room UUID | no | `GameService.activeGame` |
| current board state | no | `GameService.activeGame` |
| replay votes | no | `GameState.replayVotes` |
| current socket owner | no | `GameState.players.*.socketId` |

| Transaction rule in `MatchesService.recordMatch()` | Current behavior |
|---|---|
| create `Game` row | yes |
| create `Move` rows | yes |
| update `wins/losses/draws` | yes |
| update `xp` | yes |
| rollback on failure | yes, through Prisma transaction |

| Current persistence assumption | Real file |
|---|---|
| move history `playerId` is derived from move order parity | `backend/src/modules/game/matches.service.ts` |
| active match must have both `playerProfiles.X` and `playerProfiles.O` before save | `backend/src/modules/game/game.service.ts` |
| schema process still uses `prisma db push` | `backend/docker-entrypoint.sh` |

## Examples

```bash
rg -n "saveGameToDB|recordMatch|\\$transaction|getFinishedGamesHistory" backend/src/modules/game
```

```ts
// Current write-side boundary
// GameService.saveGameToDB() -> MatchesService.recordMatch()
// If this path is not reached, no finished match row is written
```

```bash
test -d backend/prisma/migrations && echo migrations-present || echo migrations-missing
```
