# Achievements System

The achievement system follows a **code-first configuration** approach. Instead of storing static achievement details (names, descriptions) in the database, they are defined as constants in the backend.

## 🛠 Technical Architecture

### 1. Data Source of Truth
The list of available achievements is stored in `backend/src/modules/game/achievement/achievements.lists.ts`.
- **AchievementKey**: A unique string identifier (e.g., `FIRST_WIN`).
- **ACHIEVEMENTS Object**: Contains the display name, description, and icon name for each key.

### 2. Detection Mechanism
Achievements are checked and unlocked automatically at the end of every match via the `handleMatchAchievements()` method in `AchievementsService`.

**Trigger sequence:**
Match Ends -> `MatchesService` -> `AchievementsService.handleMatchAchievements` -> Database Update.

### 3. Persistence
We use a **lazy-loading** database strategy:
- The `UserAchievement` table only stores the `userId`, the `key`, and the `unlockedAt` date.
- When fetching achievements via API, the backend joins the database record with the code-defined metadata (Display Name, Description).

## 📡 API Reference

### Get All Available Achievements
`GET /api/users/allAchievements`
Returns the full list of achievements defined in the system. Useful for displaying a "Locked" state in the UI.

### Get User Unlocked Achievements
`GET /api/users/:id/achievements`
Returns only the achievements earned by a specific user, including the timestamp of when they were unlocked.

## 🚀 How to add a new Achievement

1. **Define the Key**: Add your new key (e.g., `STREAK_3`) to the `AchievementKey` type in `achievements.lists.ts`.
2. **Add Metadata**: Add the corresponding entry in the `ACHIEVEMENTS` object with a title and description.
3. **Implement Logic**: Add the condition in `AchievementsService.handleMatchAchievements`.
   *Example:*
```typescript
   if (winner.wins >= 3) {
       await this.unlockAchievement(winner.id, 'STREAK_3', tx);
   }
```