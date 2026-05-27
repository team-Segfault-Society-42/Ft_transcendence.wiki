# Database Architecture

## TL;DR

- Database engine: PostgreSQL.
- ORM: Prisma.
- Real schema file: `backend/prisma/schema.prisma`.
- Main runtime models:
  - `User`
  - `OAuthAccount`
  - `Game`
  - `Move`
  - `UserAchievement`
  - `Friend`
- Runtime schema apply:
  - `backend/docker-entrypoint.sh` runs `npx prisma db push`.

## Model Overview

```mermaid
erDiagram
    User ||--o{ OAuthAccount : has
    User ||--o{ UserAchievement : unlocks
    User ||--o{ Move : plays
    User ||--o{ Game : player1
    User ||--o{ Game : player2
    User ||--o{ Game : winner
    Game ||--o{ Move : contains
    User ||--o{ Friend : sends
    User ||--o{ Friend : receives
```

| Model | Key fields | Main owner |
|---|---|---|
| `User` | `email`, `passwordHash`, `username`, `bio`, `avatar`, stats, XP, 2FA fields | auth, users, game stats |
| `OAuthAccount` | `provider`, `providerUserId`, `userId` | OAuth 42 account linking |
| `Game` | `player1Id`, `player2Id`, `winnerId`, scores, date, `endReason` | finished match persistence |
| `Move` | `position`, `moveOrder`, `gameId`, `playerId` | persisted move history |
| `UserAchievement` | `userId`, `key`, `unlockedAt`, `progress` | unlocked achievements |
| `Friend` | sender/receiver ids, normalized pair ids, `status` | friend requests and friendships |

## Important Relations

| Relation | Real schema detail |
|---|---|
| OAuth account -> user | `OAuthAccount.userId` references `User.id` with `onDelete: Cascade` |
| Game player 1 | `Game.player1Id` references `User.id` through relation `"player1"` |
| Game player 2 | `Game.player2Id` references `User.id` through relation `"player2"` |
| Game winner | `Game.winnerId` is nullable and references `User.id` through relation `"asWinner"` |
| Move -> game | `Move.gameId` references `Game.id` |
| Move -> user | `Move.playerId` references `User.id` |
| UserAchievement | composite primary key `@@id([userId, key])` |
| Friend pair | unique normalized pair `@@unique([userAId, userBId])` |

## Write Paths

| Data | Written by | Real file |
|---|---|---|
| Local user | `AuthService.register()` | `backend/src/auth/auth.service.ts` |
| OAuth user/link | `OAuthService` | `backend/src/auth/oauth.service.ts` |
| Profile fields | `UsersService.updateUser()` | `backend/src/users/users.service.ts` |
| Avatar | `UsersService.updateAvatar()` | `backend/src/users/users.service.ts` |
| Friend request | `FriendsService.sendFriendRequest()` | `backend/src/friends/friends.service.ts` |
| Finished game | `MatchesService.recordMatch()` | `backend/src/modules/game/matches.service.ts` |
| Moves | `MatchesService.recordMatch()` | `backend/src/modules/game/matches.service.ts` |
| Stats and XP | `MatchesService.recordMatch()` | `backend/src/modules/game/matches.service.ts` |
| Achievements | `AchievementsService.unlockAchievement()` | `backend/src/modules/game/achievement/achievements.service.ts` |

## Prisma Runtime

| File | Role |
|---|---|
| `backend/src/prisma/prisma.service.ts` | Creates a `pg` pool and `PrismaPg` adapter |
| `backend/docker-entrypoint.sh` | Exports `DATABASE_URL`, runs `prisma db push`, runs seed |
| `database/init.sh` | Creates backend DB user and grants permissions |
| `backend/prisma/seed.ts` | Creates dummy users and sample games |

## Current Limits

- Live game state is not stored in the DB until the match ends.
- Chat messages have no DB model.
- Presence has no DB model.
- A migration folder exists, but container startup uses `prisma db push`.
- The existing migration SQL is older than the current schema, so `schema.prisma` is the current source to read first.

## Examples

```bash
sed -n '1,220p' backend/prisma/schema.prisma
sed -n '1,220p' backend/src/prisma/prisma.service.ts
```

```bash
rg -n "recordMatch|updateAvatar|sendFriendRequest|unlockAchievement" backend/src
```
