# Chat System

## TL;DR

- Chat is a global realtime Socket.IO chat.
- Backend namespace: `/chat`.
- Frontend component: `frontend/src/components/BasicChat.tsx`.
- Backend gateway: `backend/src/modules/chat/chat.gateway.ts`.
- Messages are validated and broadcast live.
- Messages are not stored in the database.

## Flow

```mermaid
sequenceDiagram
    participant UI as BasicChat.tsx
    participant WS as /chat socket
    participant Gateway as ChatGateway
    participant Users as UsersService

    UI->>WS: connect with access_token cookie
    UI->>WS: chat_send { content }
    WS->>Gateway: validated SendChatMessageDto
    Gateway->>Users: get public user from JWT user id
    Gateway-->>UI: chat_message broadcast
```

## Where Is The Code?

| Concern | Real file |
|---|---|
| Gateway | `backend/src/modules/chat/chat.gateway.ts` |
| DTO validation | `backend/src/modules/chat/dto/chat.dto.ts` |
| Module wiring | `backend/src/modules/chat/chat.modules.ts` |
| Chat drawer | `frontend/src/components/layout/Chatbar.tsx` |
| Chat UI/socket client | `frontend/src/components/BasicChat.tsx` |
| Chat types | `frontend/src/type/user.types.ts` |
| Chat classes | `frontend/src/styles/gameChatClasses.ts` |

## Socket Events

| Event | Direction | Payload | Notes |
|---|---|---|---|
| `chat_send` | client -> server | `{ content }` | content is trimmed and validated |
| `chat_message` | server -> all clients | `{ id, content, createdAt, user }` | broadcast to namespace |
| `exception` | server -> client | Nest validation error | frontend translates `ERR_CHAT_*` |

## Validation

`SendChatMessageDto` enforces:

- `content` must be a string
- `content` is trimmed
- empty messages are rejected
- max length is 500 characters

## Frontend Behavior

`BasicChat.tsx`:
- opens socket on mount
- closes socket on unmount
- keeps messages in local component state
- shows online/offline dot
- sends on Enter without Shift
- supports local easter egg commands:
  - `/rick`
  - `/matrix`
  - `/neofetch`
  - `/nuke`

Local commands are not sent to the backend.

## Current Limits

- No private messages.
- No chat rooms.
- No message persistence.
- No moderation/blocking system.
- Closing the drawer clears the current message list because messages live in component state.

## Examples

```ts
client.emit("chat_send", {
  content: "hello",
});
```

```bash
rg -n "chat_send|chat_message|ERR_CHAT" backend/src/modules/chat frontend/src
```
