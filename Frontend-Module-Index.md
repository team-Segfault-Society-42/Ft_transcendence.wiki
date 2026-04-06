# Frontend Module Index

## Purpose

This page is the entry point for the frontend documentation.

The goal is simple:
- help a teammate understand the current frontend quickly
- show the best reading order
- explain where to look depending on the task
- make handoff easier in a school-project context

This is a practical map, not a formal spec.

---

## Recommended Reading Order

```mermaid
flowchart TD
    A[Frontend Architecture Overview]
    B[Frontend Routing, Layout, and Page Responsibilities]
    C[Frontend Auth, User, i18n, and API Layer]
    D[Frontend Real-Time Game Flow]
    E[Frontend Current State, Missing Pieces, and Planned Next Steps]
    F[Where to Start in the Frontend Code]

    A --> B --> C --> D --> E --> F
```

---

## Suggested Order

1. **Frontend Architecture Overview**
   Start here if you want the big picture.

2. **Frontend Routing, Layout, and Page Responsibilities**
   Read this if you want to understand how the app is split across routes and pages.

3. **Frontend Auth, User, i18n, and API Layer**
   Read this if you want to understand login, profile loading, translations, and HTTP calls.

4. **Frontend Real-Time Game Flow**
   Read this if you want to understand the live game page, Socket.IO flow, and Zustand store.

5. **Frontend Current State, Missing Pieces, and Planned Next Steps**
   Read this if you want a clear view of what is done, partial, or still missing.

6. **Where to Start in the Frontend Code**
   Use this as the practical shortcut when you are ready to edit code.

---

## Which Page Should I Read?

### If I want the overall frontend structure

Read:

* **Frontend Architecture Overview**
* **Frontend Routing, Layout, and Page Responsibilities**

### If I want to work on login, profile, or translations

Read:

* **Frontend Auth, User, i18n, and API Layer**
* **Where to Start in the Frontend Code**

### If I want to work on the live game UI

Read:

* **Frontend Real-Time Game Flow**
* **Where to Start in the Frontend Code**

### If I want to know what is missing

Read:

* **Frontend Current State, Missing Pieces, and Planned Next Steps**

### If I only need the fastest practical entry point

Read:

* **Where to Start in the Frontend Code**

---

## Quick Page Summary

| Page                                               | Best for                                                |
| -------------------------------------------------- | ------------------------------------------------------- |
| Frontend Architecture Overview                     | High-level frontend understanding                       |
| Frontend Routing, Layout, and Page Responsibilities| Understanding routes, layout, and page ownership        |
| Frontend Auth, User, i18n, and API Layer           | Login, profile, translations, and HTTP flow             |
| Frontend Real-Time Game Flow                       | Socket flow, game state, and board rendering            |
| Frontend Current State, Missing Pieces, and Planned Next Steps | Honest status and roadmap                    |
| Where to Start in the Frontend Code                | Practical starting points for implementation work       |

---

## If You Only Have 10 Minutes

Read in this order:

1. **Frontend Architecture Overview**
2. **Frontend Real-Time Game Flow**
3. **Frontend Current State, Missing Pieces, and Planned Next Steps**
4. **Where to Start in the Frontend Code**

That is the fastest path to become operational.

---

## Final Note

This documentation is intentionally practical.

It is meant to help someone:

* come back after a break
* continue another teammate's work
* prepare a clean handoff
* avoid losing time searching through files without a map
