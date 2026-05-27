# Achievements System

## TL;DR

- Achievement metadata is code-first.
- Metadata file:
  - `backend/src/modules/game/achievement/achievements.lists.ts`
- Persistence table:
  - `UserAchievement`
- Unlock logic:
  - `backend/src/modules/game/achievement/achievements.service.ts`
- Achievements are checked after finished matches inside the match transaction.

## Architecture

```mermaid
flowchart LR
    Match["MatchesService.recordMatch()"]
    AchService["AchievementsService"]
    Lists["achievements.lists.ts"]
    DB["UserAchievement table"]
    Frontend["Profile.tsx"]

    Match --> AchService
    AchService --> Lists
    AchService --> DB
    Frontend --> DB
    Frontend --> Lists
```

## Current Achievement Keys

| Key | Trigger |
|---|---|
| `FIRST_GAME` | user finishes a match |
| `FIRST_WIN` | user wins a match |
| `DRAW_GAME` | user finishes a draw |
| `LOSE_BY_TIME` | user loses by timeout |
| `WIN_5` | user reaches 5 wins |
| `WIN_10` | user reaches 10 wins |
| `WIN_50` | user reaches 50 wins |
| `GET_ALL` | user unlocks all other achievements |

## API

| Route | Purpose |
|---|---|
| `GET /api/users/allAchievements` | all achievement definitions |
| `GET /api/users/:id/achievements` | achievements unlocked by one user |

## Persistence

`UserAchievement` stores:

- `userId`
- `key`
- `unlockedAt`
- optional `progress`

The primary key is:

```prisma
@@id([userId, key])
```

This prevents duplicate unlocks for the same user/key.

## Frontend

| File | Role |
|---|---|
| `frontend/src/pages/Profile.tsx` | loads all achievements and unlocked achievements |
| `frontend/src/components/ui/AchievementIcons.tsx` | renders icon and locked/unlocked state |
| `frontend/src/type/achievements.types.ts` | maps backend icon names to lucide icons |
| `frontend/src/i18n/*.json` | translates achievement names/descriptions |

## How To Add An Achievement

1. Add the key to `AchievementKey` in `achievements.lists.ts`.
2. Add metadata to `ACHIEVEMENTS`.
3. Add unlock condition in `AchievementsService.handleMatchAchievements()`.
4. Add frontend translations for the title/description keys.
5. Add or reuse an icon mapping in `frontend/src/type/achievements.types.ts`.

## Current Limits

- Achievement metadata is not stored in the database.
- Progress is supported in the schema but is not heavily used by current unlock logic.
- Achievement checks are currently tied to match completion.
