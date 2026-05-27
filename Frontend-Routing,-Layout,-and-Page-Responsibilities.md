# Frontend Routing, Layout, and Page Responsibilities

## TL;DR

- Real route file: `frontend/src/App.tsx`.
- Real shared layout file: `frontend/src/components/layout/Dashboard.tsx`.
- All visible pages are mounted inside `Dashboard`.
- `Dashboard` is also responsible for:
  - session check
  - presence socket connection
  - friends and active game preload
  - chat drawer
  - auth modal

## Route Tree

```mermaid
flowchart TD
    App["App.tsx"] --> Dashboard["Dashboard.tsx"]
    Dashboard --> Home["/"]
    Dashboard --> Play["/play"]
    Dashboard --> Spectate["/spectate"]
    Dashboard --> Game["/game/:gameId"]
    Dashboard --> Profile["/profile and /profile/:username"]
    Dashboard --> Settings["/settings"]
    Dashboard --> Friends["/friends"]
    Dashboard --> History["/history"]
    Dashboard --> Leaderboard["/leaderboard"]
    Dashboard --> Rules["/rules"]
    Dashboard --> Static["/privacy and /terms"]
    Dashboard --> TwoFactor["/two-factor"]
    Dashboard --> NotFound["*"]
```

## Page Responsibilities

| Route | Page file | Main API/store usage |
|---|---|---|
| `/` | `frontend/src/pages/Home.tsx` | home cards, active game display |
| `/play` | `frontend/src/pages/Play.tsx` | `gameApi`, `liveGamesStore`, `activeGameStore` |
| `/spectate` | `frontend/src/pages/LiveGames.tsx` | `liveGamesStore` |
| `/game/:gameId` | `frontend/src/pages/Game.tsx` | `/game` socket, `gameStore` |
| `/profile` | `frontend/src/pages/Profile.tsx` | user service, achievements, rank, friends actions |
| `/profile/:username` | `frontend/src/pages/Profile.tsx` | `getUserByUsername()` |
| `/settings` | `frontend/src/pages/Settings.tsx` | update profile, avatar, 2FA, email, password |
| `/leaderboard` | `frontend/src/pages/Leaderboard.tsx` | `getLeaderboard()` |
| `/friends` | `frontend/src/pages/Friends.tsx` | friends service, friends store, presence store |
| `/history` | `frontend/src/pages/History.tsx` | `getUserHistory()` |
| `/rules` | `frontend/src/pages/Rules.tsx` | static rules UI |
| `/privacy` | `frontend/src/pages/Privacy.tsx` | translated static policy |
| `/terms` | `frontend/src/pages/Terms.tsx` | translated static terms |
| `/two-factor` | `frontend/src/pages/TwoFactorLogin.tsx` | `completeTwoFactorLogin()` |

## Layout Responsibilities

| Responsibility | Real file | Notes |
|---|---|---|
| session check | `Dashboard.tsx` | calls `userService.getSession()` |
| user context | `Dashboard.tsx` | passes `[user, setUser]` through `Outlet` context |
| auth modal | `Dashboard.tsx`, `AuthModal.tsx`, `AuthForm.tsx` | login/register |
| presence socket | `Dashboard.tsx`, `presenceSocket.ts` | connects only when user exists |
| friends preload | `Dashboard.tsx`, `friendsStore.ts` | loads friends and requests |
| active game preload | `Dashboard.tsx`, `activeGameStore.ts` | used to redirect when game starts |
| chat drawer | `Dashboard.tsx`, `Chatbar.tsx`, `BasicChat.tsx` | available only for logged-in users |
| responsive sidebar | `Sidebar.tsx` | desktop fixed, mobile drawer |

## Current Limits

- Some pages show a "not connected" state instead of redirecting.
- Route protection is mostly UI-level. Backend auth is still the real protection.
- `Sidebar.tsx` uses `/Rules` with uppercase `R`; React Router generally matches paths case-insensitively in normal usage, but the mounted route is `/rules`.

## Examples

```bash
rg -n "Route path|Dashboard" frontend/src/App.tsx frontend/src/components/layout/Dashboard.tsx
rg -n "Outlet context|useOutletContext" frontend/src
```
