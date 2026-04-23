# Database Architecture

## TL;DR

- Real schema file: `backend/prisma/schema.prisma`
- Current models:
  - `User`
  - `OAuthAccount`
  - `Game`
  - `Move`
- Current schema process:
  - no `backend/prisma/migrations/` directory
  - runtime uses `npx prisma db push` in `backend/docker-entrypoint.sh`

## Technical Contract

| Model | Key fields | Relations |
|---|---|---|
| `User` | `email`, `passwordHash`, `username`, `bio`, `avatar`, `wins`, `losses`, `draws`, `xp` | `gameAsP1`, `gameAsP2`, `wonGamees`, `moves`, `oauthAccounts` |
| `OAuthAccount` | `provider`, `providerUserId`, `userId`, `createdAt` | belongs to one `User` |
| `Game` | `player1Id`, `player2Id`, `winnerId`, `scoresP1`, `scoresP2`, `date`, `endReason` | belongs to 2 players + optional winner, has many `Move` |
| `Move` | `position`, `moveOrder`, `gameId`, `playerId` | belongs to one `Game` and one `User` |

```mermaid
flowchart LR
    User --> OAuthAccount
    User --> Game
    Game --> Move
    User --> Move
```

| Real schema fact | Real source |
|---|---|
| `passwordHash` is nullable | `backend/prisma/schema.prisma` |
| `xp` exists on `User` | `backend/prisma/schema.prisma` |
| `endReason` exists on `Game` | `backend/prisma/schema.prisma` |
| relation field name is currently `wonGamees` | `backend/prisma/schema.prisma` |
| no migrations directory today | repo state + `backend/docker-entrypoint.sh` |

## Examples

```prisma
model Game {
  id        Int      @id @default(autoincrement())
  player1Id Int
  player2Id Int
  winnerId  Int?
  scoresP1  Int      @default(0)
  scoresP2  Int      @default(0)
  date      DateTime @default(now())
  endReason String?
}
```

```bash
sed -n '1,220p' backend/prisma/schema.prisma
test -d backend/prisma/migrations && echo exists || echo missing
```

```bash
rg -n "prisma db push|PrismaPg|Pool" backend/docker-entrypoint.sh backend/src/prisma/prisma.service.ts
```
