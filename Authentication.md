# Authentication

## 1. Introduction

This document explains the authentication architecture currently documented for the backend of the ft_transcendence project.

The authentication system is centered around:

- email and password authentication
- password hashing with bcrypt
- JWT-based session validation
- HttpOnly cookie transport
- route protection with NestJS guards
- OAuth 2.0 integration for 42 authentication

The goal of this document is to explain how authentication is structured, why certain design decisions were made, and how authenticated requests move through the backend.

---

## 2. Authentication Goals

The authentication layer is responsible for:

- allowing users to register securely
- allowing users to log in securely
- validating credentials
- creating authenticated sessions
- protecting private routes
- supporting remote authentication through OAuth 2.0
- keeping authentication logic separated from controllers and business logic

---

## 3. High-Level Authentication Architecture

At a high level, the authentication flow is:

```mermaid
flowchart LR
	client["Browser / Client"] --> nginx["nginx"]
	nginx --> backend["Backend (NestJS)"]

	subgraph auth_system["Authentication System"]
		controller["Auth Controller"]
		service["Auth Service"]
		guard["JwtAuthGuard"]
		jwt["JwtService"]
		db[("PostgreSQL via Prisma")]
	end

	backend --> controller
	controller --> service
	service --> db
	guard --> jwt
```

### Explanation

- The **Auth Controller** receives login, register, OAuth callback, and session-related requests.
- The **Auth Service** contains authentication logic such as credential validation, token generation, and user resolution.
- The **JwtAuthGuard** protects private routes and validates the JWT.
- The **JwtService** signs and verifies JWTs.
- Prisma is used to fetch and store user data in PostgreSQL.

---

## 4. Local Authentication Flow

The standard authentication path is based on email and password.

### Main Steps

1. User sends credentials to `POST /auth/login`
2. Backend looks up the user by email
3. Backend compares the submitted password with the stored bcrypt hash
4. If valid, backend generates a JWT
5. JWT is sent back as an **HttpOnly cookie**
6. Browser stores the cookie and sends it automatically on future requests
7. Protected endpoints validate the JWT through `JwtAuthGuard`

## 4.1 End-to-End Authentication Flow

The following diagram summarizes how authentication behaves across login and protected requests:

```mermaid
flowchart LR
    user["User (Browser)"] --> login["POST /auth/login"]
    login --> backend["Auth Controller"]
    backend --> service["Auth Service"]
    service --> db[("Database")]

    service --> jwt["Generate JWT"]
    jwt --> cookie["Set HttpOnly Cookie"]

    cookie --> browser["Browser stores cookie"]

    browser --> request["GET /api/protected"]
    request --> guard["JwtAuthGuard"]
    guard --> verify["Verify JWT"]

    verify --> controller["Controller"]
    controller --> service2["Service"]
    service2 --> db

    db --> response["Response"]
    response --> user
```

---

## 5. Registration Flow

The registration flow is based on secure user creation.

```mermaid
sequenceDiagram
	participant C as Client
	participant CTRL as Auth Controller
	participant S as Auth Service
	participant DB as Database

	C->>CTRL: POST /auth/register
	CTRL->>S: Pass validated register DTO
	S->>DB: Check existing email / username
	DB-->>S: Existing user or none
	S->>S: Hash password with bcrypt
	S->>DB: Create user
	DB-->>S: User created
	S-->>CTRL: Safe response
	CTRL-->>C: Registration result
```

### Notes

- Passwords are **not stored in plain text**
- Passwords are hashed using **bcrypt**
- Registration should validate required fields before creating the user
- Uniqueness checks are part of protecting data integrity

---

## 6. Login Flow

```mermaid
sequenceDiagram
	participant C as Client
	participant CTRL as Auth Controller
	participant S as Auth Service
	participant DB as Database
	participant JWT as JwtService

	C->>CTRL: POST /auth/login
	CTRL->>S: Validate credentials
	S->>DB: Find user by email
	DB-->>S: User record
	S->>S: Compare password with bcrypt hash
	S->>JWT: Sign JWT payload
	JWT-->>S: Token
	S-->>CTRL: Authenticated user + token
	CTRL-->>C: Set HttpOnly cookie
```

### Expected Result

If credentials are valid:

- a JWT is created
- the cookie is set on the response
- the browser becomes authenticated for future protected routes

If credentials are invalid:

- backend returns an unauthorized response

---

## 7. Password Hashing

Passwords are hashed with **bcrypt** before being stored in the database.

### Why bcrypt is used

- passwords must never be stored as plain text
- bcrypt is designed for password hashing
- it includes salting and is intentionally slow enough to reduce brute-force efficiency

### Security value

Even if the database were exposed, raw passwords would not be directly recoverable from the stored hash.

---

## 8. JWT Structure and Purpose

JWTs are used to identify the authenticated user across requests.

A typical JWT payload includes:

```json
{
	"sub": 1,
	"email": "user@example.com"
}
```

### Purpose of each field

- `sub` → user identifier
- `email` → user reference for application logic

### Why JWT is used

- stateless validation
- easy integration with guards
- good fit for route protection in NestJS

---

## 9. HttpOnly Cookie Transport

One of the important decisions in the authentication system is that JWTs are transported using **HttpOnly cookies**.

### Why not expose the token to frontend JavaScript?

If the token is stored in a place accessible to JavaScript, such as localStorage, it is more exposed to token theft in XSS scenarios.

### Why HttpOnly cookies were chosen

- browser sends them automatically
- frontend does not need to manage the token manually
- token is not accessible from normal JavaScript
- cleaner separation between auth storage and UI logic

### Conceptual comparison

| Method | Accessible from JavaScript | Browser sends automatically | Better protection against token theft via XSS |
|---|---:|---:|---:|
| localStorage | Yes | No | No |
| HttpOnly cookie | No | Yes | Better |

---

## 10. Cookie Security and Environment Behavior

Cookie security depends on runtime environment.

A typical configuration pattern is:

```ts
secure: process.env.NODE_ENV === 'production'
```

### Why this matters

- in development, the project may still run over plain HTTP
- in production, cookies should only be sent over HTTPS
- this allows local development to work without weakening production behavior

This environment-based behavior is part of the broader deployment and configuration strategy documented elsewhere in the wiki.

---

## 11. Protected Route Flow

Protected routes use a guard instead of manually verifying tokens in every controller.

```mermaid
sequenceDiagram
	participant C as Client
	participant N as nginx
	participant G as JwtAuthGuard
	participant CTRL as Protected Controller
	participant S as Service
	participant DB as Database

	C->>N: GET /api/auth/me
	N->>G: Forward protected request
	G->>G: Extract token from HttpOnly cookie
	G->>G: Verify JWT
	G-->>CTRL: Attach user to request
	CTRL->>S: Use authenticated user data
	S->>DB: Query database
	DB-->>S: Result
	S-->>CTRL: Safe user response
	CTRL-->>C: User data
```

---

## 12. JwtAuthGuard

The `JwtAuthGuard` is responsible for centralizing route protection.

### Main responsibilities

- determine whether the route is public or protected
- extract the JWT from the request
- verify the token
- attach authenticated user data to the request object
- reject unauthorized access

### Why this is important

Without a guard, token parsing and verification would be repeated in multiple controllers or services, which would:

- duplicate security logic
- increase inconsistency risk
- make the code harder to maintain

The guard moves authentication checks into a dedicated layer.

---

## 13. Public Routes and the `@Public()` Pattern

Because a global or shared guard strategy protects private routes, some endpoints must explicitly remain public.

Examples of public routes typically include:

- login
- register
- OAuth entry route
- OAuth callback route

These routes are marked with a `@Public()` decorator so they bypass authentication checks.

### Why this pattern is useful

- all routes are protected by default unless intentionally opened
- easier to reason about system security
- reduces risk of accidentally exposing private routes

---

## 14. `/auth/me` and Authenticated Identity Lookup

A route such as `GET /auth/me` is used to return the current authenticated user.

### Typical behavior

1. Browser sends request with cookie
2. Guard validates token
3. Guard attaches user payload to request
4. Controller or service uses `req.user`
5. Backend returns safe user data

### Why this route is important

- lets frontend confirm whether the user is authenticated
- provides session-aware user information
- avoids frontend guessing session state blindly

---

## 15. OAuth 2.0 Integration

The backend also supports OAuth 2.0 remote authentication with 42.

This allows users to authenticate without manually entering a local password in the normal login form.

---

## 16. OAuth 2.0 Flow

```mermaid
sequenceDiagram
	participant C as Client
	participant B as Backend
	participant O as 42 OAuth Server
	participant U as 42 User API
	participant DB as Database

	C->>B: Start OAuth login
	B->>B: Generate state
	B-->>C: Redirect to 42 authorization page
	C->>O: Authorize
	O-->>B: Callback with code + state
	B->>B: Validate state
	B->>O: Exchange code for access token
	O-->>B: Access token
	B->>U: Fetch user info
	U-->>B: OAuth profile
	B->>DB: Find or create local user
	DB-->>B: Local user
	B-->>C: Set auth cookie and redirect
```

### Main stages

- generate OAuth state
- redirect user to provider
- receive callback
- validate returned state
- exchange authorization code for provider token
- fetch remote user information
- normalize provider data
- resolve or create local user
- generate local JWT session
- set local auth cookie

---

## 17. OAuth State Validation

State is used as a security measure in the OAuth flow.

### Why state exists

It helps protect the authentication process against request forgery and mismatched callback flows.

### Flow role

- backend generates a random state before redirect
- state is stored temporarily
- callback must return the same state
- if state does not match, authentication is rejected

This is one of the most important security parts of the OAuth flow.

---

## 18. Local User Resolution and Linking

After the backend receives the provider profile, it must resolve that OAuth identity to a local project user.

### Possible outcomes

- existing local user found by email → link OAuth identity
- no matching user found → create new local user

### Why this matters

The project should authenticate a **local application user**, not depend only on the external provider response.

This keeps the project database and authorization model coherent.

---

## 19. Why OAuth Still Ends in Local JWT Authentication

Even after OAuth succeeds, the project still creates its own local authenticated session.

### Reason

OAuth proves identity with the provider.
The local backend still needs its own session mechanism for:

- protecting internal routes
- identifying users consistently
- integrating with local database records
- keeping one unified auth system for both local and OAuth logins

This is why OAuth does not replace JWT inside the backend architecture.
It feeds into it.

---

## 20. Validation and DTOs

Authentication endpoints should rely on DTO validation for incoming data.

This helps ensure:

- required fields exist
- email format is correct
- passwords meet basic constraints
- invalid input is rejected before business logic runs

This keeps authentication logic safer and cleaner.

---

## 21. Error Cases

Common authentication-related error cases include:

- invalid email or password
- missing JWT
- expired or malformed token
- unauthorized access to protected route
- OAuth callback with invalid state
- missing OAuth code
- duplicate user registration attempt

### Why documenting this matters

A good authentication system is not defined only by success paths, but also by how clearly and safely it rejects invalid states.

---

## 22. Security Design Summary

The authentication system combines several layers of protection:

- bcrypt for password hashing
- JWT for user session identity
- HttpOnly cookies for token transport
- NestJS guard-based protection
- public route marking with `@Public()`
- OAuth state validation
- local user resolution after remote authentication

Together, these decisions create a cleaner and safer authentication architecture than manually checking tokens route by route.

---

## 23. Related Documentation

For additional context, see:

- `Architecture Overview.md`
- `Backend Overview.md`
- `API.md`
- `Environment Variables & Secrets.md`

If Swagger documentation is available in the project, the auth endpoints should also be cross-checked there for request and response details.

---

## 24. Summary

The authentication system is designed to:

- authenticate users securely
- keep passwords protected
- centralize route protection
- support both local and OAuth login
- integrate cleanly with the NestJS architecture
- maintain a consistent local session model through JWT and HttpOnly cookies

This makes authentication a core and structured subsystem of the backend rather than scattered logic across controllers.

---

## 25. Sources

### Authentication & JWT
- JWT Specification (RFC 7519): https://datatracker.ietf.org/doc/html/rfc7519
- Introduction to JWT (Auth0): https://auth0.com/docs/secure/tokens/json-web-tokens

### OAuth 2.0
- OAuth 2.0 Specification (RFC 6749): https://datatracker.ietf.org/doc/html/rfc6749
- 42 API OAuth Documentation: https://api.intra.42.fr/apidoc/guides/web_application_flow

### NestJS Authentication
- NestJS Authentication Guide: https://docs.nestjs.com/security/authentication
- NestJS Guards: https://docs.nestjs.com/guards

### Password Hashing
- bcrypt documentation (npm): https://www.npmjs.com/package/bcrypt
- OWASP Password Storage Guidelines: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

### HTTP & Cookies
- MDN HttpOnly Cookies: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
- MDN Set-Cookie Header: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

---

## 26. Notes on Sources

- JWT and OAuth specifications were used to design authentication flows.
- NestJS documentation was used for implementing guards and auth structure.
- OWASP guidelines were referenced for secure password handling.
- MDN documentation was used for correct cookie behavior and security considerations.

