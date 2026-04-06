# Frontend Current State, Missing Pieces, and Planned Next Steps

## Purpose

This page gives an honest picture of the frontend today.

It is meant for teammates who need to know:

* what already exists
* what is only partial
* what is still missing
* what would be the safest next steps

This is especially useful in a 42 project, where the real issue is often not coding, but not getting lost.

---

## What Is Already Implemented on the Frontend

### Core stack

* React + TypeScript + Vite
* React Router
* Tailwind CSS
* basic reusable UI primitives

### Internationalization

* three languages are wired into the frontend:
  * English
  * French
  * Spanish
* language choice is persisted in `localStorage`

### Authentication and user basics

* signup modal
* login modal
* logout flow
* current-user fetch on app load
* editable profile basics:
  * username
  * bio

### Live game UI

* game creation from the frontend
* route-based game access through `gameId`
* socket connection to the backend
* live board updates
* turn display
* win/draw/timeout/forfeit UI
* replay request UI
* score display

### Basic legal/static pages

* privacy page
* terms page

---

## What Is Partial

### Design system

There are reusable components, but the frontend is not yet a fully organized design system.

What exists:

* button
* input
* dialog
* form helpers
* spinner
* language switcher

What is still partial:

* no documented component catalog
* no strong page composition rules
* styling is still mixed between shared primitives and page-local Tailwind

### User profile and stats

The frontend already shows:

* wins
* losses
* computed winrate

But it does not yet show:

* match history
* draws in the profile UI
* opponent history
* ranking
* leaderboard
* achievements

### Spectator support

The board can display the `spectator` role.

But the frontend still has no complete spectator product flow:

* no live matches list
* no discover screen
* no dedicated spectate route UX

### Translation coverage

The translation system exists, but some texts still rely on fallback `defaultValue`.

So the architecture is there, but the content coverage is incomplete.

---

## What Is Not Implemented Yet

From the frontend side, these areas are still missing:

* OAuth login UI
* 2FA UI
* friends UI
* chat UI
* proper matchmaking UI
* second game UI
* AI opponent UI
* reconnect/resume UX
* protected-route behavior
* environment-based API and socket configuration
* frontend tests

---

## Important Current Risks and Friction Points

These are not just “future improvements”.
They are useful to know before continuing development.

### Hardcoded backend URLs

The frontend uses `http://localhost:1024` directly in multiple places.

That makes environment changes harder than necessary.

### `/game` route is misleading

The route exists, but the actual playable flow needs `/game/:gameId`.

### Profile page unauthenticated UX is weak

If no user is available, `Profile.tsx` currently falls back to a spinner instead of a clean redirect or message.

### Modal ownership is split

`MainLayout` owns auth modals, but `Home.tsx` also opens signup locally.

That makes the flow understandable, but not fully clean.

### API style is inconsistent

The code uses:

* Axios in `userService.ts`
* raw `fetch()` in `Home.tsx`

This is not catastrophic, but it is inconsistent.

### Translation keys are uneven

Some keys are missing or inconsistent across language files, so translations are only partially normalized.

### No frontend test coverage

There are currently no frontend `test` or `spec` files in the repo.

---

## Practical Roadmap

If the goal is to improve the frontend safely, this is a sensible order:

1. Clean the basics:
   unify API config, remove hardcoded URLs, normalize modal ownership.

2. Fix navigation behavior:
   handle unauthenticated profile access and clarify the `/game` route.

3. Improve translation coverage:
   replace fallback `defaultValue` usage where possible with real JSON keys.

4. Strengthen game UX:
   reconnect flow, spectator access flow, better pre-game entry flow.

5. Extend product features:
   history, leaderboard, matchmaking, second game, social features.

---

## School-Project Reality Check

For a 42 project, the frontend is already in a workable state:

* there is a real app shell
* auth exists
* multilingual support exists
* a real-time multiplayer game UI exists

The main missing value now is not “starting from zero”.
It is making the current structure cleaner, safer, and more complete.
