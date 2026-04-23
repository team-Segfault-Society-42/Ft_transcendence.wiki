# Frontend Auth, User, i18n, and API Layer

## TL;DR

- Current auth shell is `frontend/src/components/layout/Dashboard.tsx`
- Current auth form is `frontend/src/components/auth/AuthForm.tsx`
- Current auth modal is `frontend/src/components/auth/AuthModal.tsx`
- Current HTTP client is `frontend/src/services/api.ts`
- Current user service is `frontend/src/services/userService.ts`
- Current i18n config is `frontend/src/i18n/config.ts`
- Current user state is local state inside `Dashboard.tsx`, then passed through `Outlet` context

## Technical Contract

| Frontend flow | Real file | Current behavior |
|---|---|---|
| Load current user | `frontend/src/components/layout/Dashboard.tsx` | calls `userService.getMe()` on mount |
| Login modal open/close | `frontend/src/components/layout/Dashboard.tsx` | stores `activeModal` in local state |
| Signup/login form | `frontend/src/components/auth/AuthForm.tsx` | uses `react-hook-form` + `zod` |
| Logout | `frontend/src/components/layout/Dashboard.tsx` | calls `userService.userLogout()`, clears local user, redirects to `/` |
| OAuth 42 button | `frontend/src/components/layout/Topbar.tsx` | uses `import.meta.env.VITE_OAUTH_42_START_URL ?? "http://localhost:1024/api/auth/42"` |
| Language switch | `frontend/src/i18n/config.ts` | languages `en`, `fr`, `es`, key stored in `localStorage["lang"]` |

| Helper | Real file | Request |
|---|---|---|
| `userLogin(data)` | `frontend/src/services/userService.ts` | `POST /api/auth/login` |
| `createUser(data)` | `frontend/src/services/userService.ts` | `POST /api/auth/register` |
| `getMe()` | `frontend/src/services/userService.ts` | `GET /api/auth/me` |
| `userLogout()` | `frontend/src/services/userService.ts` | `POST /api/auth/logout` |
| `getUser(id)` | `frontend/src/services/userService.ts` | `GET /api/users/:id` |
| `updateUser(id, data)` | `frontend/src/services/userService.ts` | `PATCH /api/users/:id` |
| `getLeaderboard(sortBy)` | `frontend/src/services/userService.ts` | `GET /api/users/leaderboard?sortBy=...` |
| `getUserHistory(id)` | `frontend/src/services/userService.ts` | calls `GET /api/users/:id/history`, but backend does not expose it today |

| AuthForm mode | Payload built in frontend |
|---|---|
| `signup` | `{ username, email, password }` |
| `login` | `{ email, password }` |

```mermaid
sequenceDiagram
    participant Dashboard
    participant AuthModal
    participant AuthForm
    participant userService
    participant Backend

    Dashboard->>AuthModal: open login/signup
    AuthModal->>AuthForm: pass mode
    AuthForm->>userService: login or register
    userService->>Backend: /api/auth/*
    Backend-->>Dashboard: cookie + user fetch on success
```

## Examples

```ts
import { userService } from "@/services/userService";

await userService.createUser({
  username: "nico42",
  email: "nico@example.com",
  password: "secret123",
});
```

```ts
const [user, setUser] = useOutletContext<[User | null, React.Dispatch<React.SetStateAction<User | null>>]>();

await userService.updateUser(user!.id, {
  username: "new_name",
  bio: "updated bio",
});
```

```bash
rg -n "getMe|userLogin|createUser|userLogout|getLeaderboard|getUserHistory" frontend/src/services/userService.ts
```
