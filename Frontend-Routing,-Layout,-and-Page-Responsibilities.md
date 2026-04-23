# Frontend Routing, Layout, and Page Responsibilities

## TL;DR

- Real route file: `frontend/src/App.tsx`
- Real shared layout file: `frontend/src/components/layout/Dashboard.tsx`
- Mounted routes:
  - `/`
  - `/game`
  - `/game/:gameId`
  - `/profile`
  - `/history`
  - `/privacy`
  - `/terms`
  - `/leaderboard`
- `Sidebar.tsx` still contains `/friends` and `/chat`, but those routes are not mounted

## Technical Contract

| Route | Real page file | Current status |
|---|---|---|
| `/` | `frontend/src/pages/Home.tsx` | mounted and used |
| `/game` | `frontend/src/pages/Game.tsx` | mounted, but no `gameId` in URL |
| `/game/:gameId` | `frontend/src/pages/Game.tsx` | real playable route |
| `/profile` | `frontend/src/pages/Profile.tsx` | mounted and uses outlet user context |
| `/history` | `frontend/src/pages/History.tsx` | mounted, but calls missing backend history route |
| `/privacy` | `frontend/src/pages/Privacy.tsx` | mounted static page |
| `/terms` | `frontend/src/pages/Terms.tsx` | mounted static page |
| `/leaderboard` | `frontend/src/pages/Leaderboard.tsx` | mounted and calls leaderboard endpoint |

| Layout responsibility | Real file | Current behavior |
|---|---|---|
| current user load | `frontend/src/components/layout/Dashboard.tsx` | `getMe()` on mount |
| login/signup modal state | `frontend/src/components/layout/Dashboard.tsx` | local `activeModal` |
| outlet user context | `frontend/src/components/layout/Dashboard.tsx` | passes `[user, setUser]` |
| sidebar nav | `frontend/src/components/layout/Sidebar.tsx` | renders links, including non-mounted `/friends` and `/chat` |
| top bar actions | `frontend/src/components/layout/Topbar.tsx` | login, logout, 42 OAuth, language switch |
| footer links | `frontend/src/components/layout/Footer.tsx` | `/privacy` and `/terms` |

```mermaid
flowchart TD
    App["App.tsx"] --> Dashboard["Dashboard.tsx"]
    Dashboard --> Home["Home.tsx"]
    Dashboard --> Game["Game.tsx"]
    Dashboard --> Profile["Profile.tsx"]
    Dashboard --> History["History.tsx"]
    Dashboard --> Leaderboard["Leaderboard.tsx"]
    Dashboard --> Privacy["Privacy.tsx"]
    Dashboard --> Terms["Terms.tsx"]
```

## Examples

```ts
<Route element={<Dashboard />}>
  <Route path="/" element={<Home />} />
  <Route path="/game/:gameId" element={<Game />} />
  <Route path="/leaderboard" element={<LeaderBoard />} />
</Route>
```

```ts
const [user, setUser] = useOutletContext<[User | null, React.Dispatch<React.SetStateAction<User | null>>]>();
```

```bash
rg -n "friends|chat|leaderboard" frontend/src/components/layout/Sidebar.tsx frontend/src/App.tsx
```
