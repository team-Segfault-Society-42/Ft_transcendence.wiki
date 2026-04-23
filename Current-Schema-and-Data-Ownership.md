# Current Schema and Data Ownership

## TL;DR

- Real Prisma schema file: `backend/prisma/schema.prisma`
- Current models:
  - `User`
  - `OAuthAccount`
  - `Game`
  - `Move`
- Live game state is still in memory in `backend/src/modules/game/game.service.ts`
- Finished matches and move history are persisted through `backend/src/modules/game/matches.service.ts`

## Technical Contract

| Model | Real file | Owned by | Written from |
|---|---|---|---|
| `User` | `backend/prisma/schema.prisma` | auth, users, matches | `AuthService`, `UsersService`, `MatchesService` |
| `OAuthAccount` | `backend/prisma/schema.prisma` | OAuth | `OAuthService` |
| `Game` | `backend/prisma/schema.prisma` | finished match persistence | `MatchesService.recordMatch()` |
| `Move` | `backend/prisma/schema.prisma` | finished move history | `MatchesService.recordMatch()` |

| `User` field | Type | Current source of truth |
|---|---|---|
| `id` | `Int` | Postgres primary key |
| `email` | `String` | auth login identity |
| `passwordHash` | `String?` | local auth only, nullable for OAuth-only users |
| `username` | `String` | public user identity |
| `bio` | `String?` | profile edit |
| `avatar` | `String` | profile / OAuth |
| `wins` | `Int` | `MatchesService` transaction |
| `losses` | `Int` | `MatchesService` transaction |
| `draws` | `Int` | `MatchesService` transaction |
| `xp` | `Int` | `MatchesService` transaction |

| `Game` field | Type | Current source of truth |
|---|---|---|
| `id` | `Int` | persisted DB id |
| `player1Id` | `Int` | `saveGameToDB()` -> `recordMatch()` |
| `player2Id` | `Int` | `saveGameToDB()` -> `recordMatch()` |
| `winnerId` | `Int?` | nullable for draw |
| `scoresP1` | `Int` | final persisted score |
| `scoresP2` | `Int` | final persisted score |
| `date` | `DateTime` | default `now()` |
| `endReason` | `String?` | `win`, `draw`, `timeout`, `forfeit` in current game flow |

| `Move` field | Type | Current source of truth |
|---|---|---|
| `id` | `Int` | DB primary key |
| `position` | `Int` | move index `r * 3 + c` history |
| `moveOrder` | `Int` | order in finished match |
| `gameId` | `Int` | persisted `Game.id` |
| `playerId` | `Int` | derived in `MatchesService` from move order parity |

| Runtime id vs persisted id | Real source |
|---|---|
| live room id is a UUID string | `backend/src/modules/game/game.service.ts` `creatGame()` |
| persisted match id is an auto-increment `Int` | `backend/prisma/schema.prisma` model `Game` |

## Examples

```bash
sed -n '1,220p' backend/prisma/schema.prisma
```

```bash
rg -n "recordMatch|saveGameToDB|OAuthAccount" backend/src backend/prisma/schema.prisma
```

```ts
// Current write owners
// backend/src/auth/auth.service.ts -> create User
// backend/src/users/users.service.ts -> update User
// backend/src/modules/game/matches.service.ts -> create Game + Move, update User stats
```
