# Current Schema and Data Ownership

## Purpose

This page explains the Prisma schema after the persistence branch and what the stored fields are actually used for.

This is the page to read before adding new tables or trying to connect new product features to persistence.

---

## Current Prisma Schema Reality

The schema is no longer user-only.

It now contains three models:

* `User`
* `Game`
* `Move`

---

## Current `User` Model

The current `User` fields are:

| Field          | Type     | Meaning |
| -------------- | -------- | ------- |
| `id`           | `Int`    | Primary key, auto-increment |
| `email`        | `String` | Unique login identity |
| `passwordHash` | `String` | Stored hashed password |
| `username`     | `String` | Unique public username |
| `bio`          | `String?`| Optional profile text |
| `avatar`       | `String` | Avatar path or string value |
| `wins`         | `Int`    | Persistent win counter |
| `losses`       | `Int`    | Persistent loss counter |
| `draws`        | `Int`    | Persistent draw counter |
| `xp`           | `Int`    | Persistent XP counter |

It also now owns relations to persisted games and moves.

Important note:

* the branch removed `level`
* XP remains

---

## Current `Game` Model

The current `Game` fields are:

| Field       | Type       | Meaning |
| ----------- | ---------- | ------- |
| `id`        | `Int`      | Persisted match primary key |
| `player1Id` | `Int`      | First player user id |
| `player2Id` | `Int`      | Second player user id |
| `winnerId`  | `Int?`     | Winner user id, nullable for draw |
| `scoresP1`  | `Int`      | Final score for player 1 |
| `scoresP2`  | `Int`      | Final score for player 2 |
| `date`      | `DateTime` | Persisted creation date |

This is the new durable match record.

---

## Current `Move` Model

The current `Move` fields are:

| Field       | Type   | Meaning |
| ----------- | ------ | ------- |
| `id`        | `Int`  | Primary key |
| `position`  | `Int`  | Board position played |
| `moveOrder` | `Int`  | Order of the move in the match |
| `gameId`    | `Int`  | Related persisted game id |
| `playerId`  | `Int`  | User who played the move |

This is the durable move-history model.

---

## Important Identifiers to Not Confuse

There are now two very different game identifiers in the project:

### Runtime room id

The live game module still uses a string UUID-like `gameId` in memory for rooms and sockets.

### Persisted database id

The Prisma `Game.id` is an auto-increment integer for the stored finished match.

These are not the same identifier.

That distinction matters a lot when reading the code.

---

## Data Ownership by Feature

### Auth

Owned DB fields:

* `email`
* `passwordHash`
* `username`

### Profile

Owned DB fields:

* `username`
* `bio`
* `avatar`

### Persistent stats and progression

Owned DB fields:

* `wins`
* `losses`
* `draws`
* `xp`

### Finished match persistence

Owned DB model:

* `Game`

### Full move history persistence

Owned DB model:

* `Move`

### Live session state

Still not owned by the database:

* active sockets
* replay votes
* current in-progress board state
* live room UUID ownership

---

## What the Database Enforces Today

At the DB/model level, the strongest consistency rules are:

* `User.id` is primary key
* `User.email` is unique
* `User.username` is unique
* `Game` references valid `User` rows
* `Move` references valid `Game` and `User` rows

This is a real step up from the older user-only schema.

---

## Important Schema Detail

The relation field name `wonGamees` exists as written in the branch schema.

That means:

* it is currently the real field name in Prisma
* but it is also a naming cleanup candidate later

It is worth documenting because teammates will trip on it otherwise.

---

## What Is Still Missing from the Schema

If the project wants to persist more of the product, the schema will still eventually need models for things like:

* runtime-to-persisted match key mapping
* DB-backed match queries by user
* friendships
* messages
* tournament state
* second-game specific persistence
* leaderboard-specific or ranking-specific structures

None of that exists yet in Prisma today.

---

## Important Truth for Future Work

The schema is now enough for:

* users
* auth
* basic profile editing
* persistent finished games
* persistent move history
* persistent XP and outcome counters

It is still not enough for:

* a fully queryable game history product
* richer social systems
* second-game persistence
