# Database Consistency and Persistence Boundaries

## TL;DR

- Durable today:
  - users
  - OAuth links
  - friend relationships
  - finished games
  - finished moves
  - stats and XP
  - user achievements
- Not durable today:
  - active game rooms
  - socket ownership
  - replay votes
  - in-progress board
  - online presence
  - chat messages
- Finished match save is transactional in `backend/src/modules/game/matches.service.ts`.

## Persistence Boundary

```mermaid
flowchart LR
    LiveGame["GameService activeGame Map"] -->|finished only| Save["saveGameToDB()"]
    Save --> Record["MatchesService.recordMatch()"]
    Record --> Postgres

    Presence["PresenceService maps"] -.not persisted.-> Memory["backend memory"]
    Chat["Chat messages"] -.not persisted.-> Client["frontend component state"]
```

| Data | Durable after backend restart? | Real source |
|---|---|---|
| user profile | yes | Prisma `User` |
| OAuth link | yes | Prisma `OAuthAccount` |
| friend relationship | yes | Prisma `Friend` |
| finished match | yes | Prisma `Game` |
| finished move history | yes | Prisma `Move` |
| achievements | yes | Prisma `UserAchievement` |
| active room UUID | no | `GameService.activeGame` |
| current board state | no | `GameService.activeGame` |
| replay votes | no | `GameState.replayVotes` |
| socket ids | no | `GameState.players.*.socketIds` |
| online status | no | `PresenceService.onlineUsers` |
| chat history | no | `BasicChat` local state |

## Transaction Rule

`MatchesService.recordMatch()` writes these inside one Prisma transaction:

| Transaction step | Current behavior |
|---|---|
| create `Game` row | yes |
| create `Move` rows | yes |
| update `wins/losses/draws` | yes |
| update `xp` and `totalGames` | yes |
| unlock achievements | yes |
| rollback on failure | yes |

## Current Assumptions

| Assumption | Real file |
|---|---|
| move `playerId` is derived from move order parity | `backend/src/modules/game/matches.service.ts` |
| active match must have X and O profiles before save | `backend/src/modules/game/game.service.ts` |
| live game state is not restored from DB | `backend/src/modules/game/game.service.ts` |
| schema startup uses `prisma db push` | `backend/docker-entrypoint.sh` |

## Current Limits

- Backend restart loses active games and presence.
- Chat refresh/close loses current chat messages.
- Finished match history is durable because it is read from PostgreSQL.

## Examples

```bash
rg -n "saveGameToDB|recordMatch|\\$transaction|getFinishedGamesHistory" backend/src/modules/game
rg -n "onlineUsers|usersBySocket|chat_message" backend/src
```
