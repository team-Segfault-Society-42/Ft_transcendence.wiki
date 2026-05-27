# User Profile, Friends, and Presence

## TL;DR

- Users/profile code:
  - `backend/src/users/*`
  - `frontend/src/pages/Profile.tsx`
  - `frontend/src/pages/Settings.tsx`
- Friends code:
  - `backend/src/friends/*`
  - `frontend/src/pages/Friends.tsx`
  - `frontend/src/services/friendsService.ts`
- Presence code:
  - `backend/src/presence/*`
  - `frontend/src/services/presenceSocket.ts`
  - `frontend/src/Store/presenceStore.ts`
- Friend relationships are stored in PostgreSQL.
- Presence state is in memory.

## Profile Flow

```mermaid
flowchart LR
    Profile["Profile.tsx"] --> UserService["userService.ts"]
    Settings["Settings.tsx"] --> UserService
    UserService --> API["/api/users and /api/auth"]
    API --> UsersController["UsersController"]
    API --> AuthController["AuthController"]
    UsersController --> UsersService["UsersService"]
    AuthController --> AuthService["AuthService"]
    UsersService --> DB["User table"]
    AuthService --> DB
```

## User Routes

| Route | Method | Purpose |
|---|---|---|
| `/api/users` | `GET` | list/search public users |
| `/api/users/:id` | `GET` | public profile by id |
| `/api/users/by-username/:username` | `GET` | public profile by username |
| `/api/users/:id` | `PATCH` | self-only username/bio update |
| `/api/users/me/avatar` | `POST` | upload current user's avatar |
| `/api/users/:id/history` | `GET` | persisted match history |
| `/api/users/:id/rank` | `GET` | XP rank |
| `/api/users/:id/achievements` | `GET` | unlocked achievements |
| `/api/users/allAchievements` | `GET` | all achievement definitions |

## Avatar Upload

| Rule | Real file |
|---|---|
| multipart field is `avatar` | `backend/src/users/users.controller.ts` |
| max size is 200 KB | `backend/src/users/avatar.constants.ts` |
| allowed types are PNG, JPEG, WebP | `backend/src/users/avatar.constants.ts` |
| file type is detected from buffer | `backend/src/users/users.service.ts` |
| per-user upload rate limit is 10/min | `backend/src/users/avatar-upload-rate-limit.guard.ts` |
| stored value is a base64 data URL | `backend/src/users/users.service.ts` |

## Friends Flow

```mermaid
sequenceDiagram
    participant A as User A
    participant API as FriendsController
    participant FS as FriendsService
    participant DB as Friend table
    participant P as PresenceService
    participant B as User B sockets

    A->>API: POST /api/friends/requests/:userId
    API->>FS: sendFriendRequest(sender, receiver)
    FS->>DB: create PENDING Friend row
    FS->>P: emit friend_request_received
    P-->>B: realtime event
```

## Friends Routes

| Route | Method | Purpose |
|---|---|---|
| `/api/friends/requests/:userId` | `POST` | send request |
| `/api/friends/requests/incoming` | `GET` | pending requests received |
| `/api/friends/requests/outgoing` | `GET` | pending requests sent |
| `/api/friends/requests/:requestId` | `PATCH` | accept or decline |
| `/api/friends` | `GET` | accepted friends |
| `/api/friends/status` | `GET` | realtime friend status snapshot |
| `/api/friends/:friendshipId` | `DELETE` | remove friend |

## Friend Data Model

| Field | Meaning |
|---|---|
| `senderId` | user who sent the request |
| `receiverId` | user who received the request |
| `userAId`, `userBId` | normalized pair, prevents duplicate inverse requests |
| `status` | `PENDING` or `ACCEPTED` |

## Presence Flow

```mermaid
flowchart LR
    Dashboard["Dashboard.tsx"] --> Socket["connectPresenceSocket()"]
    Socket --> Gateway["PresenceGateway /presence"]
    Gateway --> Service["PresenceService"]
    Service --> Store["presenceStore.ts"]
    Store --> FriendsUI["Friends.tsx / FriendRow"]
```

Presence tracks:
- multiple sockets per user
- online/offline status
- friend status changes
- active game updates

Friend activity values:
- `offline`
- `available`
- `waiting`
- `playing`

## Current Limits

- Presence data is not persisted.
- Presence supports up to 20 sockets per user in memory.
- Friend request events only tell the frontend to reload data; they do not include full request payloads.
- Avatar files are stored in the database as base64 data URLs, not on disk/object storage.

## Examples

```bash
curl -i -b cookies.txt "http://127.0.0.1:1024/api/users?search=dummy&limit=10"
curl -i -b cookies.txt http://127.0.0.1:1024/api/friends/status
```

```bash
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/users/me/avatar \
  -F "avatar=@/path/to/avatar.png"
```
