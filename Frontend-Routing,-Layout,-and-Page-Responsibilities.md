# Frontend Routing, Layout, and Page Responsibilities

## Purpose

This page explains which route renders what, and where each part of the frontend should logically live.

This is useful before adding features or moving code around.

---

## Route Map

The current routes are defined in `App.tsx`.

| Route         | Page         | Main purpose                                 |
| ------------- | ------------ | -------------------------------------------- |
| `/`           | `Home.tsx`   | Landing page and entry actions               |
| `/game`       | `Game.tsx`   | Generic game page route, currently incomplete |
| `/game/:gameId` | `Game.tsx` | Actual live match route                      |
| `/profile`    | `Profile.tsx`| Current user profile and stats               |
| `/privacy`    | `Privacy.tsx`| Static legal page                            |
| `/terms`      | `Terms.tsx`  | Static legal page                            |

All of these routes currently render inside `MainLayout`.

---

## MainLayout Responsibilities

`MainLayout` is the shared shell of the frontend.

Today it is responsible for:

* rendering `Header`
* rendering `Footer`
* loading the current user on mount with `getMe()`
* keeping the current user in local state
* exposing `[user, setUser]` to child pages through `Outlet` context
* opening and closing login/signup modals
* handling logout
* showing the main loading spinner before the app shell is ready

This means `MainLayout` currently acts like a lightweight app controller.

---

## Header Responsibilities

The header currently handles:

* primary navigation
* language switcher
* login button if no user is connected
* logout button and greeting if a user is connected

It is intentionally simple and does not own any auth logic itself.

---

## Footer Responsibilities

The footer currently handles:

* project label
* links to privacy and terms pages

It is static UI only.

---

## Page Responsibilities

### `Home.tsx`

This page currently does three main things:

* acts as a landing page
* opens signup from a local modal state
* creates a game through the backend and redirects to `/game/:gameId`

This page is more of a launchpad than a rich dashboard.

### `Game.tsx`

This page is the Socket.IO bridge page.

It is responsible for:

* reading `gameId` from the URL
* opening the socket connection
* joining the game room
* registering socket listeners
* pushing server events into Zustand
* rendering the `Board`

The page itself is intentionally thin.

### `Profile.tsx`

This page is responsible for:

* reading the current user from the layout outlet context
* showing wins, losses, and winrate
* editing username and bio
* calling `updateUser()`

This is currently a profile page for the connected user, not a full public profile system.

### `Privacy.tsx` and `Terms.tsx`

These are simple static translated pages.

---

## What Lives Where

Use this rule of thumb:

* route choice belongs in `App.tsx`
* shared app chrome belongs in `MainLayout`
* navigation display belongs in `Header` and `Footer`
* screen-specific behavior belongs in each page
* reusable UI pieces belong in `components/`
* live game synchronization belongs in `gameStore` and `Game.tsx`

---

## Current Caveats

### `/game` is not a full flow yet

The route exists, but the actual real-time join flow needs a `gameId`.
So the practical route today is `/game/:gameId`.

### Profile depends on layout context

`Profile.tsx` expects user data from `MainLayout`.
That is simple, but it means the profile page is tightly coupled to the layout's current-user logic.

### Modal ownership is not fully unified yet

`MainLayout` manages login/signup modals globally, but `Home.tsx` also opens a signup modal locally.
This is workable, but not fully clean.

---

## Safe Refactor Principle

Before moving logic around, keep these boundaries stable:

* routing in `App.tsx`
* shared shell in `MainLayout`
* socket lifecycle in `Game.tsx`
* game state in Zustand

Those boundaries are the current backbone of the frontend.
