
## Purpose

This page is the entry point for the backend game documentation.

The goal is simple:
- help someone understand the current game module quickly
- show the recommended reading order
- point directly to the right page depending on the task at hand

This is especially useful if you want to continue the game work without reading every page from top to bottom.

---

## Recommended Reading Order

```mermaid
flowchart TD
    A[Game Architecture Overview]
    B[Real-Time Game Flow]
    C[Current State, Gaps, and Extension Points]
    D[Bridging Game Identity with Real Users]
    E[Persistence, Match History, and Stats]
    F[Design Guide for Three Men's Morris]
    G[Vacation Handoff / Suggested Work Order]
    H[Game API and Socket Events Quick Reference]
    I[The Actionable Architecture Map]

    A --> B --> C --> D --> E --> F --> G
    B --> H
    C --> I
```

## Suggested order

1. **Game Architecture Overview**
   Start here if you want the big picture.

2. **Real-Time Game Flow**
   Read this if you want to understand the exact join / play / replay / disconnect lifecycle.

3. **Current State, Gaps, and Extension Points**
   Read this if you want to know what already works and what still needs to be built.

4. **Bridging Game Identity with Real Users**
   Read this if you want to understand the current `socket.id` limitation and the future user-linked direction.

5. **Persistence, Match History, and Stats**
   Read this if you want to connect the live game to Prisma and user history.

6. **Design Guide for Three Men's Morris**
   Read this if you want to work on the second game.

7. **Vacation Handoff / Suggested Work Order**
   Read this if you want the safest suggested order of work.

8. **Game API and Socket Events Quick Reference**
   Use this as a fast reference while coding.

9. **The Actionable Architecture Map**
   Use this if you want to see exactly where future features should plug into the current live play loop.

---

## Which Page Should I Read?

### If I want to understand the existing backend game structure

Read:

* **Game Architecture Overview**
* **Real-Time Game Flow**

### If I want to know what is missing

Read:

* **Current State, Gaps, and Extension Points**
* **Vacation Handoff / Suggested Work Order**

### If I want to connect the game to real authenticated users

Read:

* **Bridging Game Identity with Real Users**
* **The Actionable Architecture Map**

### If I want to persist finished matches / build user history / stats

Read:

* **Persistence, Match History, and Stats**
* **The Actionable Architecture Map**
* **Game API and Socket Events Quick Reference**

### If I want to work on Three Men's Morris

Read:

* **Design Guide for Three Men's Morris**
* **Vacation Handoff / Suggested Work Order**
* **The Actionable Architecture Map**

### If I just need fast technical reference while coding

Read:

* **Game API and Socket Events Quick Reference**

---

## Quick Page Summary

| Page                                       | Best for                                                   |
| ------------------------------------------ | ---------------------------------------------------------- |
| Game Architecture Overview                 | High-level understanding                                   |
| Real-Time Game Flow                        | Exact runtime lifecycle                                    |
| Current State, Gaps, and Extension Points  | What works / what is missing                               |
| Bridging Game Identity with Real Users     | Moving from socket-based authority to user-linked identity |
| Persistence, Match History, and Stats      | Prisma / history / stats direction                         |
| Design Guide for Three Men's Morris        | Second-game design direction                               |
| Vacation Handoff / Suggested Work Order    | Safe execution order                                       |
| Game API and Socket Events Quick Reference | Fast coding reference                                      |
| The Actionable Architecture Map            | Where to plug future features                              |

---

## If You Only Have 10 Minutes

Read in this order:

1. **Game Architecture Overview**
2. **Real-Time Game Flow**
3. **Vacation Handoff / Suggested Work Order**
4. **Game API and Socket Events Quick Reference**

That is the fastest path to become operational.

---

## If You Want To Start Coding Immediately

Go to:

* **Where to Start in the Code**
* **Game API and Socket Events Quick Reference**
* **The Actionable Architecture Map**

Those pages are the most practical starting point for actual implementation work.

---

## Final Note

This section is not meant to force one strict reading order.

It is just a practical map so teammates can:

* understand the current game module faster
* navigate to the right page depending on their task
* avoid losing time in documentation that is not immediately relevant to their work
