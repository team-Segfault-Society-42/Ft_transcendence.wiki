# API Testing

## 1. Purpose

This page describes the recommended way to test the backend API in its **current authenticated state**.

It covers:

- fresh project setup
- environment preparation
- stack startup in development or production mode
- authentication testing with `curl`
- testing protected endpoints with `cookies.txt`
- user endpoint validation and error cases

This page replaces the older testing flow that assumed all user routes could be called directly without authentication.

---

## 2. Important Note About Cookies

If you log in from the **browser**, the authentication cookie is stored in the browser cookie jar.

It is **not** automatically written into your local `cookies.txt` file.

That means:

- login in browser → good for manual UI testing
- login with `curl -c cookies.txt` → required for terminal-based API tests

If you try to call protected endpoints with `-b cookies.txt` without first creating that file through a `curl` login, you will get an authentication error.

---

## 3. Recommended Full Test Flow

## Step 1 — Full cleanup

Run:

```bash
make nuke
```

This ensures:

- old containers are removed
- volumes are removed
- stale local env / secret setup is cleared if your Makefile is configured that way

---

## Step 2 — Recreate local setup files

Run:

```bash
make setup
```

Then update the generated local files as needed.

---

## Step 3 — Configure `.env`

Review and update `.env` with the correct values for the environment you want to test.

This includes, depending on your current project setup:

- backend / frontend base URLs
- secrets file paths
- database-related values
- OAuth values such as:
  - `FORTYTWO_CLIENT_ID`
  - `FORTYTWO_CLIENT_SECRET`
  - redirect URI
  - Vite-side auth / redirect values if used by the frontend

Use **development values** when testing with `make up`  
Use **production values** when testing with `make prod`

### Important

- no spaces around `=`
- secret files must not contain trailing spaces or accidental line issues
- dev and prod values must match the mode you are starting

---

## Step 4 — Start the stack

### Development

```bash
make up
```

### Production

```bash
make prod
```

You can also use other Make targets when needed, for example:

```bash
make build
make logs
make logs-back
make logs-db
make ps
```

---

## Step 5 — Confirm services are up

Examples:

```bash
make ps
make logs
make logs-back
```

If something fails early, check:

- backend logs
- database logs
- proxy logs
- `.env` values
- OAuth redirect values
- DB secret file contents

---

## 4. Authentication Test Flow

## 4.1 Register a local user

Use a real register request to create a test account.

```bash
curl -i -X POST http://localhost:1024/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret12","username":"nico","bio":"hello","avatar":"default.png"}'
```

### What to verify

- request succeeds
- user is created
- duplicate attempts later are rejected correctly

---

## 4.2 Login with `curl` and save cookies

This is the important step for protected API testing:

```bash
curl -i -c cookies.txt -X POST http://localhost:1024/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nico@example.com","password":"secret12"}'
```

### What to verify

- response is successful
- a `Set-Cookie` header is returned
- `cookies.txt` is created locally
- the auth cookie is present in that file

---

## 4.3 Check the authenticated session

Use the cookie file on a protected route:

```bash
curl -i -b cookies.txt http://localhost:1024/api/auth/me
```

### Expected result

- `200 OK` with authenticated user data

This confirms:

- login worked
- cookie storage worked
- the guard accepted the session
- `/auth/me` is correctly protected and session-aware

---

## 4.4 Protected route without cookie

```bash
curl -i http://localhost:1024/api/auth/me
```

### Expected result

- `401 Unauthorized`

This confirms the route is protected.

---

## 4.5 Protected route with invalid or missing cookie file

```bash
curl -i -b cookies.txt http://localhost:1024/api/auth/me
```

If `cookies.txt` was **not created from a curl login**, this should fail with an auth error.

This is expected.

---

## 5. Users API Tests (Current Auth-Aware Flow)

Depending on your current route protection, these routes may now require a valid authenticated cookie.

For that reason, the safest current testing pattern is to use:

```bash
-b cookies.txt
```

for user route tests.

---

## 5.1 Get all users

```bash
curl -i -b cookies.txt http://localhost:1024/api/users
```

### Verify

- successful response if route is protected and cookie is valid
- `401` if auth is required and cookie is missing / invalid

---

## 5.2 Get invalid id

```bash
curl -i -b cookies.txt http://localhost:1024/api/users/asda
```

### Expected result

- `400 Bad Request`

This confirms route parameter validation is active.

---

## 5.3 Get non-existing user

```bash
curl -i -b cookies.txt http://localhost:1024/api/users/999999
```

### Expected result

- `404 Not Found`

---

## 5.4 Create valid user

If your current backend still exposes `POST /api/users`, test it explicitly:

```bash
curl -i -b cookies.txt -X POST http://localhost:1024/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"alex@example.com","password":"secret12","username":"alex","bio":"hola","avatar":"default.png"}'
```

### Verify

- request succeeds only if the route is still active in the current backend
- if user creation now belongs only to `/auth/register`, document that and prefer register tests instead

---

## 5.5 Create user with forbidden field

```bash
curl -i -b cookies.txt -X POST http://localhost:1024/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"alex2@example.com","password":"secret12","username":"alex2","wins":999}'
```

### Expected result

- `400 Bad Request`

This confirms `ValidationPipe` whitelist / forbidNonWhitelisted behavior.

---

## 5.6 Create user with missing required fields

```bash
curl -i -b cookies.txt -X POST http://localhost:1024/api/users \
  -H "Content-Type: application/json" \
  -d '{"bio":"hola"}'
```

### Expected result

- `400 Bad Request`

---

## 5.7 Duplicate user check

```bash
curl -i -b cookies.txt -X POST http://localhost:1024/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"alex@example.com","password":"secret12","username":"alex"}'
```

### Expected result

- `409 Conflict`

If uniqueness is enforced on email and/or username, this should confirm that duplicate protection works.

---

## 5.8 Valid user update

```bash
curl -i -b cookies.txt -X PATCH http://localhost:1024/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"bio":"updated"}'
```

### Expected result

- successful update response

---

## 5.9 PATCH with forbidden field

```bash
curl -i -b cookies.txt -X PATCH http://localhost:1024/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"wins":10}'
```

### Expected result

- `400 Bad Request`

---

## 6. Browser-Based Testing

Browser testing is still useful for:

- frontend login flow
- session persistence in the UI
- OAuth redirect flow
- checking whether `/auth/me` works through the frontend

### But remember

Browser login does **not** create `cookies.txt`.

So:

- browser login → use browser / frontend tests
- curl login → use terminal API tests

Do not mix those two expectations.

---

## 7. OAuth Testing

OAuth testing is partly manual because it includes browser redirection.

### Recommended checks

#### 7.1 Start OAuth from the application
- click “Login with 42”
- confirm redirect goes to the expected 42 authorization page

#### 7.2 Complete OAuth flow
- approve login
- confirm callback returns to the expected frontend / backend path
- confirm local session is created

#### 7.3 Verify authenticated state after OAuth
- after successful OAuth login, confirm the frontend behaves as authenticated
- if needed, manually inspect browser cookies / network requests
- confirm protected pages or `/auth/me` now work in the browser session

### Important

Do not expect browser-based OAuth login to write into `cookies.txt`.

If you need terminal-based cookie testing, use the local login flow with `curl`.

---

## 8. Swagger Checks

If Swagger is enabled, also verify:

```bash
http://localhost:1024/api/api-docs
```

### Confirm

- auth routes appear
- user routes appear
- request bodies match DTO expectations

Swagger is useful for quick route inspection, but terminal `curl` tests remain important for cookie behavior.

---

## 9. Recommended Validation Checklist

A good test pass should confirm all of the following:

- stack boots correctly after fresh setup
- `.env` values are valid for the selected mode
- DB starts correctly
- backend connects to DB
- register works
- login returns `Set-Cookie`
- `cookies.txt` is created when login is done via `curl`
- `/auth/me` works with cookie
- `/auth/me` fails without cookie
- user route validation returns `400` on invalid input
- missing resources return `404`
- duplicates return `409`
- protected routes reject unauthenticated requests with `401`

---

## 10. Troubleshooting

### `401 Unauthorized` on protected routes

Check:

- did you login with `curl -c cookies.txt`?
- does `cookies.txt` actually contain the auth cookie?
- are you using `-b cookies.txt` in the next request?
- did you accidentally login only from the browser?

---

### OAuth redirect problems

Check:

- `.env` redirect values
- frontend URL / backend URL consistency
- `FORTYTWO_CLIENT_ID`
- `FORTYTWO_CLIENT_SECRET`
- redirect URI configured both locally and in the 42 app settings

---

### Database connection errors

Check:

- secret files exist
- DB password files are correct
- `DATABASE_URL` points to `db`
- containers are running
- backend waits correctly for DB startup

---

## 11. Sources

### HTTP / Cookies
- MDN HTTP Overview: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- MDN Cookies: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
- MDN Set-Cookie Header: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

### curl
- curl documentation: https://curl.se/docs/manpage.html

### NestJS
- NestJS Authentication: https://docs.nestjs.com/security/authentication
- NestJS Validation: https://docs.nestjs.com/techniques/validation
- NestJS Swagger: https://docs.nestjs.com/openapi/introduction

---

## 12. Notes on Sources

- MDN was used for correct HTTP and cookie behavior.
- curl docs were used for cookie jar and cookie reuse behavior.
- NestJS docs were used for auth, validation, and Swagger-related checks.
