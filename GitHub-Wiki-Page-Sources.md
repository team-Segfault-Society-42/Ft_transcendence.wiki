# GitHub Wiki Page Sources

Use one file per wiki page.

Current frontend wiki source files:

* `docs/frontend/wiki-frontend-module-index.md`
* `docs/frontend/wiki-frontend-architecture-overview.md`
* `docs/frontend/wiki-frontend-routing-layout-and-pages.md`
* `docs/frontend/wiki-frontend-auth-user-i18n-and-api.md`
* `docs/frontend/wiki-frontend-real-time-game-flow.md`
* `docs/frontend/wiki-frontend-current-state-gaps-and-roadmap.md`
* `docs/frontend/wiki-where-to-start-in-the-frontend-code.md`
# Where to Start in the Frontend Code

## Purpose

This page answers the practical question:

**"If I want to work on a frontend feature, which files should I open first?"**

This is the shortest path between:

* "I know what we need"
* "I know where to code"

---

## 1. App Shell, Routing, and Layout

### Open these files first

* `frontend/src/main.tsx`
* `frontend/src/App.tsx`
* `frontend/src/components/layout/MainLayout.tsx`
* `frontend/src/components/layout/Header.tsx`
* `frontend/src/components/layout/Footer.tsx`

### Why these matter

This is the backbone of the frontend:

* app bootstrap
* router setup
* shared layout
* navigation
* global current-user loading

---

## 2. Auth, Signup, Login, and Logout

### Open these files first

* `frontend/src/components/layout/MainLayout.tsx`
* `frontend/src/components/layout/LoginModal.tsx`
* `frontend/src/components/layout/SignupModal.tsx`
* `frontend/src/services/userService.ts`

### Why these matter

This is where the current frontend auth flow lives:

* fetch current user
* open auth modals
* login
* register
* logout
* refresh local user state

---

## 3. Profile and User Editing

### Open these files first

* `frontend/src/pages/Profile.tsx`
* `frontend/src/services/userService.ts`
* `frontend/src/components/layout/MainLayout.tsx`

### Why these matter

This is where profile data is loaded, edited, and refreshed.

---

## 4. Live Game Flow

### Open these files first

* `frontend/src/pages/Home.tsx`
* `frontend/src/pages/Game.tsx`
* `frontend/src/Store/gameStore.ts`
* `frontend/src/components/Board.tsx`
* `frontend/src/components/Square.tsx`
* `frontend/src/type/game.types.ts`

### Why these matter

This is the full path for the current game:

* create a game
* navigate using `gameId`
* connect socket
* join room
* receive updates
* render board
* send moves

---

## 5. Translations

### Open these files first

* `frontend/src/i18n/config.ts`
* `frontend/src/i18n/en.json`
* `frontend/src/i18n/fr.json`
* `frontend/src/i18n/es.json`
* `frontend/src/components/ui/languageSwitcher.tsx`

### Why these matter

This is where:

* language selection happens
* translations are loaded
* missing keys need to be added

---

## 6. Styling and Reusable UI

### Open these files first

* `frontend/src/styles/index.css`
* `frontend/components.json`
* `frontend/src/components/ui/button.tsx`
* `frontend/src/components/ui/input.tsx`
* `frontend/src/components/ui/dialog.tsx`
* `frontend/src/components/ui/form.tsx`

### Why these matter

This is where the frontend visual language and reusable primitives start.

---

## 7. Best Entry Path by Task

### If you want to fix auth UX

Open in this order:

1. `MainLayout.tsx`
2. `LoginModal.tsx`
3. `SignupModal.tsx`
4. `userService.ts`

### If you want to fix profile behavior

Open in this order:

1. `Profile.tsx`
2. `MainLayout.tsx`
3. `userService.ts`

### If you want to fix game behavior

Open in this order:

1. `Home.tsx`
2. `Game.tsx`
3. `gameStore.ts`
4. `Board.tsx`
5. backend game socket docs alongside them

### If you want to fix translations

Open in this order:

1. `config.ts`
2. `en.json`
3. `fr.json`
4. `es.json`
5. the page/component using `t(...)`

### If you want to clean API configuration

Open in this order:

1. `userService.ts`
2. `Home.tsx`
3. `Game.tsx`
4. Vite environment/config setup

---

## What Not to Refactor First

Avoid starting with these before you understand the current flow:

* moving current-user ownership out of `MainLayout`
* rewriting the game socket flow
* rewriting routing and page structure at the same time
* introducing too much abstraction too early

These are sensitive because they connect multiple screens at once.

---

## Final Note

If you are new to this frontend, the fastest safe reading path is:

1. `App.tsx`
2. `MainLayout.tsx`
3. `Home.tsx`
4. `Game.tsx`
5. `gameStore.ts`
6. `Profile.tsx`
7. `userService.ts`

After that, the project stops feeling “hidden”.

GitHub Wiki rule for these sources:

* `Title` = the page name
* `Body` = the content of exactly one source file
* never paste multiple top-level pages into the same wiki page
