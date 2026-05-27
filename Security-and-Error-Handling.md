# Security and Error Handling

## TL;DR

- Auth uses HttpOnly cookies.
- Passwords are hashed with bcrypt.
- Backend validation uses NestJS `ValidationPipe`.
- Socket auth uses the same JWT cookie idea.
- Env values and secrets are split between `.env.dev`, `.env.prod`, and `secrets/*`.
- Production-like mode uses HTTPS through Nginx.
- Frontend translates backend error keys.

## Security Map

| Concern | Real implementation |
|---|---|
| Password hashing | `bcrypt.hash(password, 10)` in `backend/src/auth/auth.service.ts` |
| Login check | `bcrypt.compare()` in `AuthService.login()` |
| Auth cookie | `access_token`, HttpOnly, SameSite lax |
| Cookie secure flag | true when `NODE_ENV=production` |
| 2FA | TOTP through `backend/src/auth/twofa.service.ts` |
| OAuth CSRF state | `oauth_state` cookie in `backend/src/auth/oauth.controller.ts` |
| Global auth guard | `backend/src/auth/jwt-auth.guard.ts` |
| HTTP validation | `ValidationPipe` in `backend/src/main.ts` |
| Socket validation | DTO pipe in chat gateway, DTO checks in game events |
| CORS | `CORS_ORIGINS` read in `backend/src/main.ts` |
| HTTPS | `proxy/nginx.conf` and generated self-signed certificate |
| Docker secrets | `compose.yaml` and `backend/docker-entrypoint.sh` |

In prod-like mode, the browser talks to Nginx over HTTPS. Inside the Docker network, Nginx proxies to `frontend:80` and `backend:3000` over HTTP.

## Error Flow

```mermaid
flowchart LR
    Backend["NestJS exception or socket error"] --> Code["ERR_* message key"]
    Code --> Frontend["frontend helper/interceptor"]
    Frontend --> I18n["i18n backend.<key>"]
    I18n --> UI["toast, banner, or form error"]
```

## Backend Error Style

Most backend errors use stable message keys:

```txt
ERR_AUTH_INVALID_CREDENTIALS
ERR_GAME_NOT_FOUND
ERR_FRIEND_REQUEST_EXISTS
ERR_USER_AVATAR_INVALID_TYPE
```

This helps frontend translate errors without depending on long English strings.

## Frontend Error Handling

| Area | Real file | Behavior |
|---|---|---|
| Axios responses | `frontend/src/services/api.ts` | translates `response.data.message` when possible |
| Unknown backend errors | `frontend/src/utils/getBackendErrorMessage.ts` | extracts first server message key |
| Game socket errors | `frontend/src/lib/gameErrorMsg.ts` | maps `game_error.code` |
| Chat socket validation | `frontend/src/components/BasicChat.tsx` | listens for `exception` |
| Toast UI | `frontend/src/components/ui/Sonner.tsx` | global toaster in `App.tsx` |

## Expected Errors vs Real Bugs

| Expected error | Example |
|---|---|
| Auth missing | user is not logged in and calls protected route |
| Invalid login | wrong email/password |
| 2FA invalid code | wrong TOTP code |
| Friend conflict | request already exists |
| Game action rejected | spectator tries to play |
| Avatar invalid | unsupported file type or too large |

Real bugs are different:
- backend throws an unhandled error
- frontend calls a route that does not exist
- socket connects to wrong namespace
- CORS or cookie config blocks a valid session
- Nginx routes to the wrong service

## Current Limits

- There is no global custom exception filter for all HTTP errors.
- 2FA attempt limits are in memory.
- Avatar upload rate limits are in memory.
- HTTPS in prod-like mode uses a self-signed certificate.
- Frontend validation does not perfectly match all backend DTO rules.
- Browser console checks are still manual. After frontend changes, open Chrome and verify there are no unexpected console errors.

## Examples

```bash
rg -n "ERR_AUTH|ERR_GAME|ERR_FRIEND|ERR_USER" backend/src frontend/src/i18n
rg -n "ValidationPipe|enableCors|cookieParser" backend/src/main.ts
rg -n "bcrypt|httpOnly|sameSite|secure" backend/src/auth
```
