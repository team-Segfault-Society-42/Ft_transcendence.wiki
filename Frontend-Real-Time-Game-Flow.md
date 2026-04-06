# Frontend Real-Time Game Flow

## Purpose

This page explains how the frontend live game works today.

It is the most important page if you want to understand:

* how a game starts from the frontend
* how the socket connects
* how state is synchronized
* how the board decides what to render

---

## High-Level Flow

The frontend real-time flow is currently:

1. `Home.tsx` asks the backend to create a game.
2. The app navigates to `/game/:gameId`.
3. `Game.tsx` connects to Socket.IO.
4. The client emits `join_game`.
5. The backend sends role and game updates.
6. Zustand stores the latest game state.
7. `Board.tsx` rerenders from server state.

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

    G->>WS: connect to /socket.io/
    WS-->>G: connect
    G->>ST: setGameId(gameId)
    G->>ST: setClient(socket)
    G->>WS: emit join_game

    WS-->>G: joined_as
    G->>ST: setPlayerRole(role)

    WS-->>G: game_updated
    G->>ST: syncFromServer(game)
    ST-->>B: rerender with latest state

    U->>B: click board square
    B->>ST: playMove(index)
    ST->>WS: emit play_move

    WS-->>G: game_updated
    G->>ST: syncFromServer(game)
    ST-->>B: rerender again
```

---

## Role of `Game.tsx`

`Game.tsx` is the socket lifecycle page.

It currently handles:

* reading `gameId` from the route
* opening the socket connection
* configuring the Socket.IO path
* listening for:
  * `connect`
  * `joined_as`
  * `game_updated`
  * `game_error`
  * connection errors
* disconnecting the socket on cleanup

The page itself stays thin on purpose.

---

## Role of `gameStore.ts`

The Zustand store owns the shared frontend game session state:

* `gameId`
* `client`
* `game`
* `error`
* `playerRole`

It also exposes the main actions:

* `setGameId`
* `setClient`
* `setPlayerRole`
* `syncFromServer`
* `setError`
* `resetGameState`
* `playMove`
* `requestReplay`

This is the main bridge between socket events and rendered UI.

---

## Role of `Board.tsx`

`Board.tsx` is the real display layer of the live game.

It currently:

* reads the current game state from Zustand
* derives player names and avatars
* shows current role:
  * `X`
  * `O`
  * `spectator`
* decides if the local client can play
* renders waiting, draw, timeout, and forfeit states
* renders replay UI
* renders the score display
* maps the 3x3 board into clickable `Square` components

This component is a UI adapter over server-driven state.

---

## Important Current Rule

The frontend does not decide the game logic.

It only:

* sends actions
* receives the authoritative game state from the backend
* renders what the backend says

This is the correct direction for a multiplayer game.

---

## What Works Today

On the frontend side, the live game already supports:

* room-based navigation through `gameId`
* socket connection
* live board updates
* player role display
* spectator role display
* replay request UI
* score display
* error display

---

## Current Limits

These limits matter before adding more game features:

* there is no proper matchmaking UI yet
* `Home.tsx` creates a game directly instead of joining a queue
* the frontend does not currently send authenticated user data in `join_game`
* spectator support is only passive on the UI side
* there is no spectator discovery screen
* there is no reconnect/resume UX
* there is no second game selector yet

---

## Practical Reading Order in Code

Open these files in this order:

1. `pages/Home.tsx`
2. `pages/Game.tsx`
3. `Store/gameStore.ts`
4. `components/Board.tsx`
5. `components/Square.tsx`
6. `type/game.types.ts`

That gives you the full frontend live-game path from button click to rerender.
