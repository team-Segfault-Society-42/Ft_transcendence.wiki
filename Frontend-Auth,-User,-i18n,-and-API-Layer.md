# Frontend Auth, User, i18n, and API Layer

## TL;DR

- Auth shell: `frontend/src/components/layout/Dashboard.tsx`.
- Auth form: `frontend/src/components/auth/AuthForm.tsx`.
- HTTP client: `frontend/src/services/api.ts`.
- User service: `frontend/src/services/userService.ts`.
- Friends service: `frontend/src/services/friendsService.ts`.
- Game service: `frontend/src/services/gameApi.ts`.
- i18n config: `frontend/src/i18n/config.ts`.
- Languages: `en`, `fr`, `es`.

## API Layer

```mermaid
sequenceDiagram
    participant Page
    participant Service
    participant Axios as api.ts
    participant Nginx
    participant Backend

    Page->>Service: call helper
    Service->>Axios: api.get/post/patch/delete
    Axios->>Nginx: /api/*
    Nginx->>Backend: stripped backend path
    Backend-->>Axios: JSON
    Axios-->>Page: data or translated error
```

| Helper | Real file | Notes |
|---|---|---|
| `api` | `frontend/src/services/api.ts` | Axios base `/api/`, `withCredentials: true` |
| `userService` | `frontend/src/services/userService.ts` | auth, users, achievements, avatar, leaderboard |
| `friendsService` | `frontend/src/services/friendsService.ts` | friend requests, friends, statuses, search |
| `gameApi` | `frontend/src/services/gameApi.ts` | create, active game, live games, leave |
| `presenceSocket` | `frontend/src/services/presenceSocket.ts` | singleton `/presence` socket |

## Auth Flow In Frontend

| Step | Real file | Behavior |
|---|---|---|
| Initial session | `Dashboard.tsx` | calls `userService.getSession()` |
| Login/register modal | `AuthModal.tsx`, `AuthForm.tsx` | opens from topbar/sidebar |
| Local login | `AuthForm.tsx` | calls `userService.userLogin()` |
| 2FA required | `AuthForm.tsx` | navigates to `/two-factor` when backend returns `twoFactorRequired` |
| 2FA login | `TwoFactorLogin.tsx` | calls `completeTwoFactorLogin(code)` |
| Logout | `Dashboard.tsx` | calls `userLogout()`, clears stores, disconnects presence socket |

## User Service Map

| Function | Request |
|---|---|
| `getSession()` | `GET /api/auth/session` |
| `getMe()` | `GET /api/auth/me` |
| `userLogin(data)` | `POST /api/auth/login` |
| `createUser(data)` | `POST /api/auth/register` |
| `completeTwoFactorLogin(code)` | `POST /api/auth/2fa/login` |
| `enableTwoFactor()` | `POST /api/auth/2fa/enable` |
| `verifyTwoFactorSetup(code)` | `POST /api/auth/2fa/verify` |
| `disableTwoFactor(code)` | `POST /api/auth/2fa/disable` |
| `updatePassword(data)` | `PATCH /api/auth/me/password` |
| `updateEmail(data)` | `PATCH /api/auth/me/email` |
| `getUser(id)` | `GET /api/users/:id` |
| `getUserByUsername(username)` | `GET /api/users/by-username/:username` |
| `updateUser(id, data)` | `PATCH /api/users/:id` |
| `uploadAvatar(file)` | `POST /api/users/me/avatar` |
| `getUserHistory(id)` | `GET /api/users/:id/history` |
| `getLeaderboard(sortBy)` | `GET /api/users/leaderboard` |
| `getAchievements(id)` | `GET /api/users/:id/achievements` |
| `getAllAchievements()` | `GET /api/users/allAchievements` |
| `getUserRank(id)` | `GET /api/users/:id/rank` |

## i18n

| File | Role |
|---|---|
| `frontend/src/i18n/config.ts` | initializes i18next |
| `frontend/src/i18n/en.json` | English translations |
| `frontend/src/i18n/fr.json` | French translations |
| `frontend/src/i18n/es.json` | Spanish translations |
| `frontend/src/components/ui/LanguageSwitcher.tsx` | language UI |

The selected language is read from `localStorage["lang"]`, with fallback to `en`.

## Error Display

| Error source | Frontend handling |
|---|---|
| HTTP backend message key | `api.ts` tries to translate `backend.<key>` |
| Unknown HTTP error | page components call `getBackendErrorMessage()` |
| Game socket error | `Game.tsx` stores `game_error.code`, `Board.tsx` uses `gameErrorMsg()` |
| Chat validation error | `BasicChat.tsx` listens to Socket.IO `exception` |

## Current Limits

- Frontend form validation in `AuthForm.tsx` is looser than backend password rules.
- API types are handwritten, not generated from Swagger.
- Some success messages are translated by Axios interceptors, so callers may receive translated text instead of the raw backend key.

## Examples

```bash
rg -n "baseURL|getSession|completeTwoFactorLogin|getUserHistory" frontend/src/services
rg -n "localStorage.*lang|fallbackLng|resources" frontend/src/i18n/config.ts
```
