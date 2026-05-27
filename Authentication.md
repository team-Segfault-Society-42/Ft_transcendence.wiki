# Authentication

## TL;DR

- Auth uses HttpOnly cookies.
- Main cookie:
  - `access_token`
  - `httpOnly: true`
  - `sameSite: "lax"`
  - `secure: process.env.NODE_ENV === "production"`
  - `maxAge: 8 * 60 * 60 * 1000`
- 2FA pending login uses a short cookie:
  - `2fa_pending`
  - `maxAge: 5 * 60 * 1000`
- Public session check:
  - `GET /api/auth/session`
- 42 OAuth route:
  - `GET /api/auth/oauth/42`
  - `GET /api/auth/oauth/42/callback`
- Google OAuth is not wired in the current backend.

## Local Login Flow

```mermaid
sequenceDiagram
    participant Browser
    participant Proxy
    participant AuthController
    participant AuthService
    participant DB

    Browser->>Proxy: POST /api/auth/login
    Proxy->>AuthController: POST /auth/login
    AuthController->>AuthService: validate email/password
    AuthService->>DB: find user by email
    AuthService->>AuthService: bcrypt.compare(password)
    alt 2FA disabled
        AuthService-->>AuthController: access token
        AuthController-->>Browser: Set-Cookie access_token
    else 2FA enabled
        AuthService-->>AuthController: 2FA pending token
        AuthController-->>Browser: Set-Cookie 2fa_pending
    end
```

## 42 OAuth Flow

```mermaid
sequenceDiagram
    participant Browser
    participant Backend
    participant API42 as 42 API
    participant DB

    Browser->>Backend: GET /api/auth/oauth/42
    Backend-->>Browser: Set oauth_state cookie + redirect to 42
    Browser->>API42: User logs in on 42
    API42-->>Browser: redirect with code and state
    Browser->>Backend: GET /api/auth/oauth/42/callback?code=...&state=...
    Backend->>Backend: compare state with oauth_state cookie
    Backend->>API42: exchange code for access token
    Backend->>API42: GET /v2/me
    Backend->>DB: find, link, or create local user
    Backend-->>Browser: Set auth cookie or 2FA pending cookie
```

## Routes

| Browser route | Method | Auth | Real file | Result |
|---|---|---|---|---|
| `/api/auth/register` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Creates user, hashes password, sets `access_token` |
| `/api/auth/login` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Sets `access_token` or `2fa_pending` |
| `/api/auth/logout` | `POST` | Public | `backend/src/auth/auth.controller.ts` | Clears cookies and disconnects presence sockets |
| `/api/auth/session` | `GET` | Public | `backend/src/auth/auth.controller.ts` | Returns `{ authenticated, user }` |
| `/api/auth/me` | `GET` | JWT cookie | `backend/src/auth/auth.controller.ts` | Returns private safe account shape |
| `/api/auth/2fa/enable` | `POST` | JWT cookie | `backend/src/auth/auth.controller.ts` | Returns QR code data URL |
| `/api/auth/2fa/verify` | `POST` | JWT cookie | `backend/src/auth/auth.controller.ts` | Enables 2FA |
| `/api/auth/2fa/login` | `POST` | `2fa_pending` cookie | `backend/src/auth/auth.controller.ts` | Upgrades pending login to `access_token` |
| `/api/auth/2fa/disable` | `POST` | JWT cookie | `backend/src/auth/auth.controller.ts` | Disables 2FA |
| `/api/auth/me/password` | `PATCH` | JWT cookie | `backend/src/auth/auth.controller.ts` | Updates or sets local password |
| `/api/auth/me/email` | `PATCH` | JWT cookie | `backend/src/auth/auth.controller.ts` | Updates email |
| `/api/auth/oauth/42` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Starts 42 OAuth |
| `/api/auth/oauth/42/callback` | `GET` | Public | `backend/src/auth/oauth.controller.ts` | Handles 42 callback |

## Validation

| DTO | Real file | Important fields |
|---|---|---|
| Register | `backend/src/auth/dto/register.dto.ts` | email, password, username, optional bio |
| Login | `backend/src/auth/dto/login.dto.ts` | email, password |
| 2FA code | `backend/src/auth/dto/twofa-code.dto.ts` | exactly 6 digits |
| Password update | `backend/src/auth/dto/update-password.dto.ts` | optional current password, new password |
| Email update | `backend/src/auth/dto/update-email.dto.ts` | new email, optional current password |

Password rules are enforced by DTO decorators:
- minimum 8 characters
- maximum 72 characters
- at least one lowercase letter
- at least one uppercase letter
- at least one number

## Important Files

| File | Role |
|---|---|
| `backend/src/auth/auth.controller.ts` | HTTP routes and cookie handling |
| `backend/src/auth/auth.service.ts` | bcrypt, JWT signing, account updates |
| `backend/src/auth/twofa.service.ts` | TOTP setup, verification, pending tokens |
| `backend/src/auth/oauth.controller.ts` | 42 OAuth redirect/callback |
| `backend/src/auth/oauth.service.ts` | 42 token exchange and local user linking |
| `backend/src/auth/jwt-auth.guard.ts` | HTTP and WebSocket cookie authentication |
| `frontend/src/services/userService.ts` | Frontend auth API calls |
| `frontend/src/components/auth/AuthForm.tsx` | Login/register form |
| `frontend/src/pages/TwoFactorLogin.tsx` | 2FA login page |
| `frontend/src/pages/Settings.tsx` | 2FA, email, password, avatar/profile settings |

## Current Limits

- 2FA failed-attempt lockout is in memory and resets on backend restart.
- OAuth provider tokens are not stored, which is good for privacy, but means the app only keeps the local account link.
- The current frontend 42 OAuth button depends on `VITE_OAUTH_42_START_URL`.
- Google OAuth routes are not present in the current `OAuthController`.

## Examples

```bash
curl -i -X POST http://127.0.0.1:1024/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123","username":"nico42","bio":"hello"}'
```

```bash
curl -i -c cookies.txt -X POST http://127.0.0.1:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"Secret123"}'
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/session
curl -i -b cookies.txt http://127.0.0.1:1024/api/auth/me
curl -i -b cookies.txt -X POST http://127.0.0.1:1024/api/auth/logout
```
