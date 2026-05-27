# Socket.IO Architecture

## TL;DR

- All Socket.IO traffic goes through `/socket.io/` in Nginx.
- Backend namespaces:
  - `/game`
  - `/chat`
  - `/presence`
- Auth is cookie-based.
- Frontend clients use `withCredentials: true`.
- Game and chat use `JwtAuthGuard`.
- Presence manually verifies the JWT in `PresenceGateway`.

## Global Flow

```mermaid
flowchart LR
    Browser["Browser Socket.IO client"]
    Proxy["Nginx /socket.io/"]
    Backend["NestJS backend"]
    Game["/game gateway"]
    Chat["/chat gateway"]
    Presence["/presence gateway"]

    Browser --> Proxy --> Backend
    Backend --> Game
    Backend --> Chat
    Backend --> Presence
```

## Namespaces

| Namespace | Backend file | Frontend file | Purpose |
|---|---|---|---|
| `/game` | `backend/src/modules/game/game.gateway.ts` | `frontend/src/pages/Game.tsx` | live board, roles, replay, game errors |
| `/chat` | `backend/src/modules/chat/chat.gateway.ts` | `frontend/src/components/BasicChat.tsx` | global realtime chat |
| `/presence` | `backend/src/presence/presence.gateway.ts` | `frontend/src/services/presenceSocket.ts` | online status, friend events, active game events |

## Auth

| Gateway | Auth mechanism |
|---|---|
| Game | `@UseGuards(JwtAuthGuard)` reads `access_token` from handshake cookie |
| Chat | `@UseGuards(JwtAuthGuard)` reads `access_token` from handshake cookie |
| Presence | `PresenceGateway.getUserFromSocket()` verifies `access_token` manually |

The important identity is always the user id from the JWT:

```txt
client.data.user.sub
```

Do not use `client.id` as user identity. `client.id` changes on reconnect.

## Game Events

| Event | Direction | Payload |
|---|---|---|
| `join_game` | client -> server | `{ gameId }` |
| `joined_as` | server -> client | `{ role }` |
| `game_updated` | server -> room | full `GameState` |
| `play_move` | client -> server | `{ gameId, r, c }` |
| `request_replay` | client -> server | `{ gameId }` |
| `role_updated` | server -> player sockets | `{ role }` |
| `leave_game` | client -> server | `{ gameId }` |
| `game_error` | server -> client | `{ code }` |

## Chat Events

| Event | Direction | Payload |
|---|---|---|
| `chat_send` | client -> server | `{ content }` |
| `chat_message` | server -> all chat clients | `{ id, content, createdAt, user }` |
| `exception` | server -> client | validation error payload |

## Presence Events

| Event | Direction | Payload |
|---|---|---|
| `friend_status_changed` | server -> friend sockets | `{ userId, online, inGame, activity }` |
| `active_game_updated` | server -> user sockets | active game summary or `null` |
| `friend_request_sent` | server -> affected user sockets | none |
| `friend_request_received` | server -> receiver sockets | none |
| `friend_request_accepted` | server -> affected user sockets | none |
| `friend_request_declined` | server -> affected user sockets | none |
| `friend_removed` | server -> affected user sockets | none |

## Current Limits

- Socket payload types are not generated from a shared schema.
- Presence state is stored in memory.
- Chat is broadcast-only and has no room or persistence.
- Game state is stored in memory until finished.

## Examples

```ts
io(`${window.location.origin}/game`, {
  path: "/socket.io/",
  transports: ["websocket"],
  withCredentials: true,
});
```

```bash
rg -n "@WebSocketGateway|@SubscribeMessage|emit\\(" backend/src
rg -n "io\\(" frontend/src
```
