# Frontend Architecture Overview

## TL;DR

- Real frontend entry:
  - `frontend/src/main.tsx`
  - `frontend/src/App.tsx`
- Real shared shell:
  - `frontend/src/components/layout/Dashboard.tsx`
- Real mounted pages:
  - `/`, `/game`, `/game/:gameId`, `/profile`, `/history`, `/privacy`, `/terms`, `/leaderboard`
- Global store is only used for live game:
  - `frontend/src/Store/gameStore.ts`
- Important code reality:
  - `frontend/src/components/layout/MainLayout.tsx` exists but is not mounted by `App.tsx`

## Technical Contract

```mermaid
flowchart TD
    Main["main.tsx"] --> Router["BrowserRouter"]
    Router --> App["App.tsx"]
    App --> Dashboard["Dashboard.tsx"]
    Dashboard --> Pages["Home / Game / Profile / History / Privacy / Terms / Leaderboard"]
    Pages --> Services["api.ts / userService.ts / gameApi.ts"]
    Game --> Store["Store/gameStore.ts"]
```

| Frontend part | Real file | Current role |
|---|---|---|
| App entry | `frontend/src/main.tsx` | loads CSS and i18n, mounts React app |
| Route tree | `frontend/src/App.tsx` | mounts all current routes inside `Dashboard` |
| Shared shell | `frontend/src/components/layout/Dashboard.tsx` | current user load, modal state, topbar, sidebar, footer, outlet context |
| HTTP base client | `frontend/src/services/api.ts` | `baseURL: "/api/"`, `withCredentials: true` |
| Auth/user helpers | `frontend/src/services/userService.ts` | login, register, me, logout, users, leaderboard, history call |
| Game REST helper | `frontend/src/services/gameApi.ts` | `createGame()` |
| Live game store | `frontend/src/Store/gameStore.ts` | socket, current game, role, server state, replay, play move |

| Current gap | Real file |
|---|---|
| `Sidebar.tsx` links `/friends` and `/chat`, but `App.tsx` has no such routes | `frontend/src/components/layout/Sidebar.tsx`, `frontend/src/App.tsx` |
| `Leaderboard.tsx` route exists in `App.tsx`, but sidebar has no leaderboard link | `frontend/src/App.tsx`, `frontend/src/components/layout/Sidebar.tsx` |
| history UI calls a backend route not exposed today | `frontend/src/services/userService.ts`, `backend/src/users/users.controller.ts` |

## Examples

```bash
rg -n "Route path|Dashboard" frontend/src/App.tsx frontend/src/components/layout/Dashboard.tsx
```

```ts
import { api } from "@/services/api";

const response = await api.get("auth/me");
console.log(response.data);
```

```bash
rg -n "friends|chat|leaderboard" frontend/src/components/layout/Sidebar.tsx frontend/src/App.tsx
```
