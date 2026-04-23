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
| `/history`    | `History.tsx`| Historic of every games played               |
| `/privacy`    | `Privacy.tsx`| Static legal page                            |
| `/terms`      | `Terms.tsx`  | Static legal page                            |

---

## DashboardLayout Responsibilities

`DashboardLayout` is the shared shell of the frontend.

Today it is responsible for:

* rendering `Sidebar`
* rendering `Topbar`
* rendering `Every cards`
* rendering `Footer`
* loading the current user on mount with `getMe()`
* keeping the current user in local state
* exposing `[user, setUser]` to child pages through `Outlet` context
* opening and closing login/signup modals
* handling logout
* showing the main loading spinner before the app shell is ready

This means `DashboardLayout` currently acts like a lightweight app controller.

---

## Topbar Responsibilities

The topbar currently handles:

* primary navigation
* language switcher
* login button if no user is connected (normal + 42 login)
* logout button and greeting if a user is connected

It is intentionally simple and does not own any auth logic itself.

---

## Sidebar Responsibilities

The sidebar currently handles:

- navigation between main pages:
  - Home
  - Game
  - Profile
  - History
  - Privacy
  - Terms

## Footer Responsibilities

The footer currently handles:

* project label
* links to privacy and terms pages

It is static UI only.

---

## Page Responsibilities

### `Home.tsx`

This page now acts as the **main entry dashboard** of the application.

It is structured around the global layout:

- topbar (user info, actions, language)
- sidebar (navigation)
- main content (cards)

### Current responsibilities

The Home page:

- serves as the main landing page after login  
- provides quick access to main features via interactive cards  
- acts as a navigation hub rather than a simple entry point  

### UI Structure

The main content is composed of **cards**, each representing a primary action:

- start / join a game  
- access profile  
- view match history  
- other future features (friends, chat, etc.)  

### Behavior

- navigation is handled through cards instead of buttons or modals  
- game creation is triggered from the UI and redirects to `/game/:gameId`  
- no longer relies on a local signup modal (handled globally in layout)  

### Notes

- the page is no longer just a "launchpad"  
- it is evolving toward a **dashboard-style interface**  
- UI/UX is now more consistent with the rest of the application layout 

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
* showing wins, losses, level and winrate
* editing username and bio
* calling `updateUser()`

This is currently a profile page for the connected user, not a full public profile system.

### `Privacy.tsx` and `Terms.tsx`

These are simple static translated pages.

---

## What Lives Where

Use this rule of thumb:

* route choice belongs in `App.tsx`
* navigation display belongs in `Sidebar` and `Footer`
* screen-specific behavior belongs in each page
* reusable UI pieces belong in `components/`
* live game synchronization belongs in `gameStore` and `Game.tsx`

---

## Current Caveats

### `/game` is not a full flow yet

The route exists, but the actual real-time join flow needs a `gameId`.
So the practical route today is `/game/:gameId`.

### Profile depends on layout context

`Profile.tsx` expects user data from `DashboardLayout`.
That is simple, but it means the profile page is tightly coupled to the layout's current-user logic.

### Modal ownership is not fully unified yet

`DashboardLayout` manages login/signup modals globally, but `Home.tsx` also opens a signup modal locally.
This is workable, but not fully clean.

---

## Safe Refactor Principle

Before moving logic around, keep these boundaries stable:

* routing in `App.tsx`
* shared shell in `DashboardLayout`
* socket lifecycle in `Game.tsx`
* game state in Zustand

Those boundaries are the current backbone of the frontend.
