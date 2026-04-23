# Frontend Architecture Overview

## Purpose

This page explains how the frontend is organized today.

It focuses on the current repository state, not on an ideal future architecture.

---

## Main Stack

The frontend currently uses:

* React 19
* TypeScript
* Vite
* React Router
* Zustand
* Socket.IO client
* Axios
* Tailwind CSS v4
* i18next / react-i18next
* Custom UI system

---

## High-Level Runtime Flow

```mermaid
flowchart TD
    A[main.tsx]
    B[BrowserRouter]
    C[App.tsx]
    D[Dashboard]
    E[Pages]
    F[Header / Footer]
    G[Home]
    H[Game]
    I[Profile]
    J[userService / Axios]
    K[Socket.IO client]
    L[Zustand gameStore]
    M[i18n config]

    A --> M
    A --> B --> C --> D
    D --> F
    D --> E
    E --> G
    E --> H
    E --> I
    G --> J
    I --> J
    H --> K --> L
```

---

## Main Entry Path

The entry point is simple:

1. `main.tsx` loads global CSS and i18n config.
2. `BrowserRouter` wraps the application.
3. `App.tsx` defines the routes.
4. `DashboardLayout` provides the shared frame:
   sidebar, footer, auth modals, and current-user loading.
5. Each page handles its own screen-specific behavior.

---

## Current Folder Mental Model

### `src/pages`

This is the route-level UI:

* `Home.tsx`
* `Game.tsx`
* `Profile.tsx`
* `History.tsx`
* `Leaderboard.tsx`
* `Privacy.tsx`
* `Terms.tsx`

### `src/components`

This is reusable UI and logic :

* `layout/`
-DashboardLayout  
-Sidebar  
-Footer  
-Topbar 

* game components
-Board.tsx
-Square.tsx

* `ui/`
-Avatar  
-Button  
-FormField  
-Input  
-Label  
-LangageSwitcher  
-Level  
-Motion  
-Sonner  
-Card  
-Spinner  
-Winrate

### `src/Store`

This contains the live game state store.

Today, Zustand is used only for game-related state, not for the whole app.

### `src/services`

This contains HTTP service helpers.

The shared HTTP entry points today are `api.ts`, `userService.ts`, and `gameApi.ts`.

### `src/i18n` : Internationalization

This contains the translation setup :

* config.ts
* en.json
* fr.json
* es.json

### `src/type`

This contains shared frontend types for the game state.

---

## Main Architectural Choices

### Layout-centered user loading

The current logged-in user is loaded in the shared dashboard layout, then passed down through `Outlet` context.

That means:

* the app does not use a dedicated auth context provider
* child pages depend on the layout for current-user access

### Zustand only for the live game

The frontend uses global state only where it really needs it today:

* socket client
* current game id
* server-synced game state
* role and error state

Everything else is still page-local state.

### HTTP and WebSocket are split clearly

The frontend currently uses:

* REST calls for auth and user/profile actions
* Socket.IO for the live game

This keeps the responsibilities fairly understandable for a school project.

### Styling is utility-first with a small UI layer

Most screens use Tailwind utility classes directly.
Some form/dialog/button primitives are wrapped in reusable UI components.

---

## Practical Consequences

This architecture is easy to read, but it has tradeoffs:

* simple onboarding for teammates
* low abstraction cost
* fast iteration for a school project

But also:

* some logic is duplicated across pages and components
* auth state is not centralized in a dedicated provider
* API calls are centralized through a shared axios client
* the app is still closer to a working prototype than a finished product shell

---

## Important Current Limits

These are worth knowing before making changes:

* `/game/:gameId` is the real playable route
* `/game` exists, but without a `gameId` it does not provide a full working flow
* there is no frontend test suite yet
* there is no route protection system yet
* the frontend assumes proxy-backed `/api/` and `/socket.io/` routes

---

## Final Note

The frontend is not over-engineered.

That is mostly a good thing here:

* it is readable
* it is easy to onboard onto
* it is still early enough to improve safely

The key is to understand the current ownership boundaries before refactoring them.
