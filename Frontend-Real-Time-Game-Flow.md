# Frontend Real-Time Game Flow

## Purpose

This page explains the current frontend live-game flow:

- create a runtime game
- navigate to `/game/:gameId`
- open the authenticated socket connection
- synchronize state through Zustand
- render the board from server state

---

## High-Level Flow

1. `Home.tsx` requests `POST /api/game/create`.
2. The frontend navigates to `/game/:gameId`.
3. `Game.tsx` opens a Socket.IO client against `window.location.origin`.
4. The socket emits `join_game { gameId }`.
5. The backend authenticates the socket through cookies / JWT guard.
6. The frontend receives `joined_as` and `game_updated`.
7. Zustand stores the latest game state.
8. `Board.tsx` rerenders from server state.

---

## Runtime Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant H as Home.tsx
    participant G as Game.tsx
    participant WS as Socket.IO client
    participant ST as Zustand gameStore
    participant B as Board.tsx
    participant API as Backend

    U->>H: click "Find Opponent"
    H->>API: POST /api/game/create
    API-->>H: { gameId }
    H->>G: navigate to /game/:gameId

    G->>WS: connect to /socket.io/ with credentials
    WS-->>G: connect
    G->>ST: setGameId(gameId)
    G->>ST: setClient(socket)
    G->>WS: emit join_game { gameId }

    WS-->>G: joined_as
    G->>ST: setPlayerRole(role)

    WS-->>G: game_updated
    G->>ST: syncFromServer(game)
    ST-->>B: rerender with latest state

    U->>B: click board square
    B->>ST: playMove(index)
    ST->>WS: emit play_move { gameId, r, c }
```

---

## Role of `Game.tsx`

`Game.tsx` is the socket lifecycle page.

It currently:
- reads `gameId` from the route
- opens the Socket.IO connection
- configures `path: "/socket.io/"`
- enables `withCredentials: true`
- listens for `connect`, `joined_as`, `game_updated`, `game_error`, and connection errors
- disconnects the socket on cleanup

The page stays intentionally thin.

---

## Role of `gameStore.ts`

The Zustand store owns the shared live-game session state:

- `gameId`
- `client`
- `game`
- `error`
- `playerRole`

It also exposes:
- `setGameId`
- `setClient`
- `setPlayerRole`
- `syncFromServer`
- `setError`
- `resetGameState`
- `playMove`
- `requestReplay`

This is the bridge between socket events and rendered UI.

---

## Role of `Board.tsx`

`Board.tsx` renders the live game from the latest server state.

It currently:
- reads the current `game` and `playerRole` from Zustand
- derives player names and avatars
- renders `X`, `O`, or `spectator`
- renders waiting / draw / timeout / forfeit states
- renders replay UI
- renders the score display
- maps the 3x3 board into clickable `Square` components

This component does not own the game rules.

---

## Important Current Rule

The frontend does not decide game legality.

It only:
- sends actions
- receives the authoritative backend state
- rerenders from that backend state

---

## What Works Today

The frontend live flow already supports:

- room-based navigation through `gameId`
- authenticated socket connection through cookie-backed auth
- live board updates
- role display
- spectator display
- replay request UI
- score display
- backend error display

---

## Current Limits

Current product limits:

- there is no matchmaking UI yet
- `Home.tsx` creates a game directly instead of joining a queue
- spectator support is still passive on the UI side
- there is no spectator discovery screen
- there is no dedicated reconnect / resume UX

Technical note:
- the `join_game` payload only sends `gameId`
- authentication comes from the socket session, not from a user object in the payload

---

## Practical Reading Order in Code

Open these files in this order:

1. `pages/Home.tsx`
2. `pages/Game.tsx`
3. `Store/gameStore.ts`
4. `components/Board.tsx`
5. `components/Square.tsx`
6. `type/game.types.ts`

That gives the full frontend path from button click to rerender.
