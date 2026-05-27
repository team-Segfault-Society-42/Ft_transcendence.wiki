# Frontend Architecture Overview

## TL;DR

- Frontend stack:
  - React
  - Vite
  - React Router
  - Tailwind CSS v4
  - Zustand
  - Socket.IO client
  - i18next
- Real entry:
  - `frontend/src/main.tsx`
  - `frontend/src/App.tsx`
- Shared shell:
  - `frontend/src/components/layout/Dashboard.tsx`
- HTTP client:
  - `frontend/src/services/api.ts`
- Global stores:
  - `frontend/src/Store/gameStore.ts`
  - `frontend/src/Store/activeGameStore.ts`
  - `frontend/src/Store/liveGamesStore.ts`
  - `frontend/src/Store/friendsStore.ts`
  - `frontend/src/Store/presenceStore.ts`

## Technical Contract

```mermaid
flowchart TD
    Main["main.tsx"] --> Router["BrowserRouter"]
    Router --> App["App.tsx"]
    App --> Dashboard["Dashboard.tsx"]
    Dashboard --> Pages["pages/*"]
    Pages --> Services["services/*"]
    Pages --> Stores["Store/*"]
    Services --> API["/api/* through Nginx"]
    Stores --> Sockets["Socket.IO clients"]
```

| Frontend part | Real file | Current role |
|---|---|---|
| App mount | `frontend/src/main.tsx` | Loads CSS, i18n config, router, app |
| Route tree | `frontend/src/App.tsx` | Mounts all pages inside `Dashboard` |
| Shell layout | `frontend/src/components/layout/Dashboard.tsx` | Session load, presence socket, friends preload, active game sync, chat drawer |
| Sidebar | `frontend/src/components/layout/Sidebar.tsx` | Main navigation |
| Topbar | `frontend/src/components/layout/Topbar.tsx` | Mobile menu, title link, login/profile button |
| HTTP client | `frontend/src/services/api.ts` | Axios base `/api/`, credentials, response translation |
| Game socket page | `frontend/src/pages/Game.tsx` | Connects to `/game` namespace and joins room |
| Chat drawer | `frontend/src/components/BasicChat.tsx` | Connects to `/chat` namespace |
| Presence socket | `frontend/src/services/presenceSocket.ts` | Singleton `/presence` namespace connection |

## Routes

| Route | Real page file | Purpose |
|---|---|---|
| `/` | `frontend/src/pages/Home.tsx` | Home dashboard |
| `/play` | `frontend/src/pages/Play.tsx` | Create or join waiting game |
| `/spectate` | `frontend/src/pages/LiveGames.tsx` | Watch playing games |
| `/game/:gameId` | `frontend/src/pages/Game.tsx` | Live game board |
| `/profile` | `frontend/src/pages/Profile.tsx` | Current user profile |
| `/profile/:username` | `frontend/src/pages/Profile.tsx` | Public profile by username |
| `/settings` | `frontend/src/pages/Settings.tsx` | Profile, avatar, 2FA, email, password |
| `/leaderboard` | `frontend/src/pages/Leaderboard.tsx` | Top players |
| `/friends` | `frontend/src/pages/Friends.tsx` | Friend search and requests |
| `/history` | `frontend/src/pages/History.tsx` | Current user's match history |
| `/rules` | `frontend/src/pages/Rules.tsx` | Game rules |
| `/privacy` | `frontend/src/pages/Privacy.tsx` | Privacy policy page |
| `/terms` | `frontend/src/pages/Terms.tsx` | Terms of service page |
| `/two-factor` | `frontend/src/pages/TwoFactorLogin.tsx` | Complete 2FA login |
| `*` | `frontend/src/pages/NotFound.tsx` | Not found page |

## State Ownership

| Store | Real file | Owns |
|---|---|---|
| Game store | `frontend/src/Store/gameStore.ts` | current socket, game state, role, game errors |
| Active game store | `frontend/src/Store/activeGameStore.ts` | current active game summary |
| Live games store | `frontend/src/Store/liveGamesStore.ts` | waiting and playing games list |
| Friends store | `frontend/src/Store/friendsStore.ts` | accepted friends and pending requests |
| Presence store | `frontend/src/Store/presenceStore.ts` | friend status map |

## Current Limits

- The app relies on frontend state refresh after many actions instead of a generated API client.
- Presence and active game updates depend on the `/presence` socket being connected.
- Chat messages disappear when the chat component is closed or the page reloads.

## Examples

```bash
rg -n "Route path" frontend/src/App.tsx
rg -n "create\\(" frontend/src/Store
rg -n "io\\(" frontend/src
```
