# Frontend Auth, User, i18n, and API Layer

## Purpose

This page explains how the frontend currently handles:

* signup
* login
* logout
* current user loading
* profile editing
* translations
* HTTP calls

---

## Current Auth Flow

The frontend auth flow is simple and cookie-based.

### On app load

`MainLayout` calls `userService.getMe()` once on mount.

If it succeeds:

* the current user is stored in layout state
* the header switches to the logged-in UI
* child pages can read the user through outlet context

If it fails with `401`:

* the app treats the visitor as logged out

If it fails for another reason:

* the user is cleared
* an error toast is shown

### On signup

`SignupModal`:

* validates the form with `zod`
* calls `createUser()`
* shows a toast
* resets the form
* closes after success

### On login

`LoginModal`:

* validates the form with `zod`
* calls `userLogin()`
* navigates to `/`
* shows a success toast
* triggers `onLoginSuccess()`

Then `onLoginSuccess()` reloads the current user with `getMe()`.

### On logout

`MainLayout` calls `userLogout()`:

* user state is cleared
* a toast is shown
* the app navigates back to `/`

---

## Current User Ownership

Today the current user lives in `MainLayout`.

This is simple and works for the current size of the project, but it also means:

* there is no dedicated auth provider
* there is no global user store
* pages that need the current user depend on outlet context

This is acceptable for a school project, but it is a known scaling limit.

---

## Profile Flow

`Profile.tsx` currently supports:

* showing username
* showing avatar URL
* showing wins and losses
* computing winrate on the frontend
* editing username
* editing bio

The profile page is currently basic but functional.

What it does not do yet:

* avatar upload flow
* public profile browsing
* detailed match history
* ranking or leaderboard display
* protected redirect if no user is connected

---

## API Layer

The current HTTP service layer is `userService.ts`.

It uses Axios with:

* base URL `http://localhost:1024/api/`
* JSON content type
* `withCredentials: true`

Current exported calls:

* `userLogout()`
* `getMe()`
* `userLogin(data)`
* `createUser(data)`
* `getUser(id)`
* `updateUser(id, data)`

This is enough for the current auth/profile feature set.

---

## Important API Limitation

The frontend currently hardcodes the backend URL.

That means:

* local dev is easy
* deployment flexibility is poor
* switching environments is manual

A future cleanup should move this to environment variables or a single frontend config module.

---

## i18n Setup

Internationalization is loaded in `main.tsx` through `i18n/config.ts`.

The app currently supports:

* English
* French
* Spanish

The selected language is stored in `localStorage` under `lang`.

`LanguageSwitcher` simply changes the language and persists it locally.

---

## Translation Reality Today

The frontend does support three languages, which is a real project requirement win.

But the translation layer is still incomplete in practice:

* several UI texts rely on `defaultValue`
* not every page key is fully present in every JSON file
* some translation keys are inconsistent between languages

So the i18n system exists, but the dictionary coverage still needs cleanup.

---

## What Works Well Today

* auth flow is easy to follow
* form validation is understandable
* current-user loading is centralized enough for the current app size
* translations are already wired into the app shell
* cookie-based auth already fits the backend API shape

---

## What Is Still Missing

On the frontend side, these features are not implemented yet:

* OAuth login UI
* 2FA UI
* avatar upload UI
* proper route protection
* full profile history/statistics views
* friends/chat/social UI

---

## Final Note

For the next developer, the important thing to remember is:

* auth is layout-driven
* profile is current-user driven
* translations are present but still uneven
* API access is simple but still hardcoded

That is the current reality to build from.
