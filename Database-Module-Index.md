# Database Module Index

## Purpose

This page is the entry point for the database and persistence documentation.

The goal is simple:

* help a teammate understand what is persisted today
* explain how Postgres and Prisma are wired into the project
* show where the current consistency boundaries are
* make future DB work easier to continue without guessing

This set is aligned with the persistence branch that introduces match storage, move history storage, and XP updates.

---

## Recommended Reading Order

```mermaid
flowchart TD
    A[Database Architecture Overview]
    B[Postgres and Prisma Bootstrap and Runtime]
    C[Current Schema and Data Ownership]
    D[Database Consistency and Persistence Boundaries]
    E[Database Current State, Gaps, and Roadmap]
    F[Where to Start in the Database Code]

    A --> B --> C --> D --> E --> F
```

---

## Suggested Order

1. **Database Architecture Overview**
   Start here if you want the big picture.

2. **Postgres and Prisma Bootstrap and Runtime**
   Read this if you want to understand startup, secrets, connection, and runtime write flow.

3. **Current Schema and Data Ownership**
   Read this if you want to know which models and fields exist after the persistence branch.

4. **Database Consistency and Persistence Boundaries**
   Read this if you want to understand what is durable, what is still in memory, and where the current bridge works.

5. **Database Current State, Gaps, and Roadmap**
   Read this if you want the honest status and the likely next steps.

6. **Where to Start in the Database Code**
   Use this if you want to begin coding immediately.

---

## Which Page Should I Read?

### If I want to understand the DB setup

Read:

* **Database Architecture Overview**
* **Postgres and Prisma Bootstrap and Runtime**

### If I want to understand the new schema

Read:

* **Current Schema and Data Ownership**

### If I want to understand match persistence

Read:

* **Database Consistency and Persistence Boundaries**
* **Database Current State, Gaps, and Roadmap**

### If I want to extend history, stats, or XP

Read:

* **Current Schema and Data Ownership**
* **Database Consistency and Persistence Boundaries**
* **Where to Start in the Database Code**

---

## Quick Page Summary

| Page                                           | Best for                                              |
| ---------------------------------------------- | ----------------------------------------------------- |
| Database Architecture Overview                 | High-level understanding of DB wiring                 |
| Postgres and Prisma Bootstrap and Runtime      | Startup flow, connection, and transactional runtime   |
| Current Schema and Data Ownership              | What models and fields exist today                    |
| Database Consistency and Persistence Boundaries| What is durable vs still runtime-only                 |
| Database Current State, Gaps, and Roadmap      | Honest status and recommended direction               |
| Where to Start in the Database Code            | Practical starting points for DB and persistence work |

---

## If You Only Have 10 Minutes

Read in this order:

1. **Database Architecture Overview**
2. **Current Schema and Data Ownership**
3. **Database Consistency and Persistence Boundaries**
4. **Where to Start in the Database Code**

That is the fastest way to avoid misunderstanding the current persistence model.

---

## Final Note

The most important current truth is now:

* users are persisted in Postgres
* finished matches and full move history are persisted in Postgres
* active live matches still exist first in memory and are only written at terminal states
