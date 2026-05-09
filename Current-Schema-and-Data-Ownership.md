# Current Schema and Data Ownership

## TL;DR
- Real Prisma schema file: `backend/prisma/schema.prisma`
- Current models:
  - `User`
  - `OAuthAccount`
  - `Game`
  - `Move`
  - `UserAchievement`
- Live game state is still in memory in `backend/src/modules/game/game.service.ts`
- Finished matches and move history are persisted through `backend/src/modules/game/matches.service.ts`

## Technical Contract

| Model | Real file | Owned by | Written from |
|---|---|---|---|
| `User` | `backend/prisma/schema.prisma` | auth, users, matches | `AuthService`, `UsersService`, `MatchesService` |
| `OAuthAccount` | `backend/prisma/schema.prisma` | OAuth | `OAuthService` |
| `Game` | `backend/prisma/schema.prisma` | finished match persistence | `MatchesService.recordMatch()` |
| `Move` | `backend/prisma/schema.prisma` | finished move history | `MatchesService.recordMatch()` |
| `UserAchievement` | `backend/prisma/schema.prisma` | achievement persistence | `AchievementService` |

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
| `totalGames` | `Int` | `MatchesService` transaction |
| `achievements` | relation | `UserAchievement[]` |

| `Game` field | Type | Current source of truth |
|---|---|---|
| `id` | `Int` | persisted DB id |
| `player1Id` | `Int` | `saveGameToDB()` -> `recordMatch()` |
| `player2Id` | `Int` | `saveGameToDB()` -> `recordMatch()` |
| `player1` | relation | explicit `User` relation |
| `player2` | relation | explicit `User` relation |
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

| `UserAchievement` field | Type | Current source of truth |
|---|---|---|
| `userId` | `Int` | composite PK — part 1 |
| `key` | `String` | composite PK — part 2, maps to achievement identifier |
| `unlockedAt` | `DateTime` | timestamp set on unlock |
| `progress` | `Int?` | optional, for multi-step achievements |

| Runtime id vs persisted id | Real source |
|---|---|
| live room id is a UUID string | `backend/src/modules/game/game.service.ts` `creatGame()` |
| persisted match id is an auto-increment `Int` | `backend/prisma/schema.prisma` model `Game` |

## Updated Data Models & Relationships

### 1. User Statistics & Progression

The `User` model has been expanded to act as a single source of truth for player performance.

- **Persistent stat fields:** `wins`, `losses`, `draws`, and `totalGames`. These are updated atomically via `MatchesService` transactions to ensure high-performance reads for the Leaderboard — no need to `COUNT` games at query time.
- **XP system:** The `xp` field tracks player progression and is incremented alongside stats in the same transaction.
- **Achievement link:** The `achievements` relation connects users to the `UserAchievement` table via a one-to-many relation on `userId`.

### 2. Enhanced Match History (Game Model)

The `Game` model now captures full result details instead of just raw IDs.

- **Scoring:** `scoresP1` and `scoresP2` store the final match score at the time of persistence — the live score object from `game.service.ts` is snapshotted here.
- **Winner tracking:** `winnerId` is an optional foreign key pointing to `User`. If `null`, the match is considered a draw.
- **Termination logic:** `endReason` (String) describes how the game ended. Accepted values: `"point_limit"`, `"surrender"`, `"draw"`. Legacy values `"win"`, `"timeout"`, `"forfeit"` may still appear in older records.
- **Participants:** Explicit Prisma relations `player1` and `player2` link back to the `User` model, enabling typed joins without raw ID lookups.

### 3. Achievement Persistence

We transitioned to a flexible achievement tracking system instead of a hardcoded boolean array.

- **`UserAchievement` model:** Uses a composite primary key `@@id([userId, key])`, so the same user cannot unlock the same achievement twice at the DB level.
- **Key-based system:** The `key` field (String) maps to specific achievement identifiers defined in the backend code (e.g. `"first_win"`, `"win_streak_5"`). Adding new achievements only requires a new key constant — no schema migration needed.
- **Metadata:** `unlockedAt` records the exact unlock timestamp. The optional `progress` field supports multi-step goals (e.g. "play 10 games" tracks `0..10` before unlocking).

## Examples

```bash
sed -n '1,220p' backend/prisma/schema.prisma
```
```bash
rg -n "recordMatch|saveGameToDB|OAuthAccount" backend/src backend/prisma/schema.prisma
```
```bash
rg -n "AchievementKey\|'first_win'" backend/src
```
```ts
// Current write owners
// backend/src/auth/auth.service.ts -> create User
// backend/src/users/users.service.ts -> update User
// backend/src/modules/game/matches.service.ts -> create Game + Move, update User stats
// backend/src/achievements/achievement.service.ts -> create/update UserAchievement
```