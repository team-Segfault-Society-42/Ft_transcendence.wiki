# Frontend Real-Time Game Flow

## Purpose

This page explains how the frontend creates, joins, and renders a live game.

## High-Level Flow

1. `Play.tsx` calls `POST /api/game/create`.
2. Backend returns a `gameId`.
3. The user opens `/game/:gameId`.
4. `Game.tsx` connects to Socket.IO namespace `/game`.
5. On socket `connect`, it emits `join_game { gameId }`.
6. Backend emits `joined_as` and `game_updated`.
7. `gameStore.ts` stores the latest server state.
8. `Board.tsx` renders the board from the store.
9. Clicking a square emits `play_move { gameId, r, c }`.

## Runtime Sequence

```mermaid
sequenceDiagram
    participant Play as Play.tsx
    participant API as gameApi.ts
    participant Game as Game.tsx
    participant WS as Socket.IO /game
    participant Store as gameStore.ts
    participant Board as Board.tsx

    Play->>API: createGame()
    API-->>Play: { gameId }
    Play->>Game: navigate /game/:gameId
    Game->>WS: connect with credentials
    WS-->>Game: connect
    Game->>Store: setGameId, setClient
    Game->>WS: join_game { gameId }
    WS-->>Game: joined_as { role }
    Game->>Store: setPlayerRole(role)
    WS-->>Game: game_updated
    Game->>Store: syncFromServer(game)
    Store-->>Board: rerender
    Board->>Store: playMove(index)
    Store->>WS: play_move { gameId, r, c }
```

## Important Files

| File | Role |
|---|---|
| `frontend/src/pages/Play.tsx` | create game, list waiting games, cancel waiting game |
| `frontend/src/pages/LiveGames.tsx` | list playing games for spectating |
| `frontend/src/pages/Game.tsx` | socket lifecycle page |
| `frontend/src/Store/gameStore.ts` | game socket and state store |
| `frontend/src/Store/activeGameStore.ts` | user's active game summary |
| `frontend/src/Store/liveGamesStore.ts` | waiting/playing games list |
| `frontend/src/components/game/Board.tsx` | board UI and click handling |
| `frontend/src/components/hooks/useGameTimer.ts` | mirrors backend turn timer |
| `frontend/src/lib/gameErrorMsg.ts` | maps game error codes to display text |

## Role of `Game.tsx`

`Game.tsx`:
- reads `gameId` from the route
- resets game store on mount
- opens the `/game` socket
- configures `path: "/socket.io/"`
- enables `withCredentials: true`
- listens for `joined_as`, `game_updated`, `role_updated`, `game_error`
- disconnects and resets state on cleanup

## Role of `gameStore.ts`

The Zustand store owns:
- `gameId`
- `client`
- `game`
- `error`
- `playerRole`

It exposes:
- `playMove(index)`
- `requestReplay()`
- `leaveGame()`
- `syncFromServer(game)`

## Role of `Board.tsx`

`Board.tsx` renders only server state:
- player cards
- turn timer
- board cells
- spectator count
- game status banner
- end-game popup
- replay controls

It does not own game rules.

## Current Limits

- Frontend countdown is only a mirror of `game.lastMove`; backend timer is authoritative.
- The frontend does not stop a user from opening any `/game/:gameId`; backend assigns player or spectator role.
- Error handling is socket-specific, using `game_error.code`.

## Examples

```bash
rg -n "join_game|game_updated|role_updated|game_error" frontend/src/pages/Game.tsx
rg -n "playMove|requestReplay|leaveGame" frontend/src/Store/gameStore.ts
```
