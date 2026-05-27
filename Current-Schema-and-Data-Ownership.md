# Current Schema and Data Ownership

## TL;DR

- Real Prisma schema: `backend/prisma/schema.prisma`.
- Current models:
  - `User`
  - `OAuthAccount`
  - `Game`
  - `Move`
  - `UserAchievement`
  - `Friend`
- Live game state is still in memory in `backend/src/modules/game/game.service.ts`.
- Finished matches and move history are persisted by `backend/src/modules/game/matches.service.ts`.

## Technical Contract

| Model | Owned by | Written from |
|---|---|---|
| `User` | auth, users, game stats | `AuthService`, `OAuthService`, `UsersService`, `MatchesService`, `TwoFactorService` |
| `OAuthAccount` | OAuth | `OAuthService` |
| `Game` | finished match persistence | `MatchesService.recordMatch()` |
| `Move` | finished move history | `MatchesService.recordMatch()` |
| `UserAchievement` | achievement persistence | `AchievementsService` |
| `Friend` | friendship system | `FriendsService` |

## User Fields

| Field | Type | Current source |
|---|---|---|
| `id` | `Int` | Postgres primary key |
| `email` | `String` | login identity, account settings |
| `passwordHash` | `String?` | bcrypt hash for local auth, nullable for OAuth-only users |
| `username` | `String` | public identity |
| `bio` | `String?` | profile/settings |
| `avatar` | `String` | profile, OAuth avatar, uploaded base64 data URL |
| `wins`, `losses`, `draws` | `Int` | `MatchesService` transaction |
| `xp`, `totalGames` | `Int` | `MatchesService` transaction |
| `isTwoFactorEnabled` | `Boolean` | `TwoFactorService` |
| `twoFactorSecret`, `twoFactorTempSecret` | `String?` | `TwoFactorService` |

## Game And Move Fields

| Model | Field | Meaning |
|---|---|---|
| `Game` | `player1Id`, `player2Id` | persisted players, mapped from live X/O seats |
| `Game` | `winnerId` | nullable for draw |
| `Game` | `scoresP1`, `scoresP2` | persisted final score |
| `Game` | `endReason` | `win`, `draw`, `timeout`, or seeded/legacy values |
| `Move` | `position` | flat board index `r * 3 + c` |
| `Move` | `moveOrder` | order in finished match |
| `Move` | `playerId` | derived from move order parity |

## Friend Fields

| Field | Meaning |
|---|---|
| `senderId`, `receiverId` | original request direction |
| `userAId`, `userBId` | normalized pair used for unique constraint |
| `status` | `PENDING` or `ACCEPTED` |
| `createdAt`, `updatedAt` | request/friendship timestamps |

## Runtime ID vs Persisted ID

| ID | Type | Source |
|---|---|---|
| live game id | UUID string | `GameService.createGame()` |
| persisted game id | auto-increment `Int` | Prisma `Game.id` |
| socket id | Socket.IO string | active WebSocket connection |
| user id | auto-increment `Int` | Prisma `User.id` |

## Current Limits

- Live game ids and persisted game ids are different concepts.
- Runtime game state is not restored from DB after restart.
- `Friend` stores relationship state, but chat messages are not stored.

## Examples

```bash
sed -n '1,220p' backend/prisma/schema.prisma
rg -n "recordMatch|saveGameToDB|FriendStatus|UserAchievement" backend/src
```
