# Database Architecture

## 1. Introduction

This document describes the database architecture of the project.

The backend uses:

- PostgreSQL as the relational database
- Prisma as the ORM (Object Relational Mapper)

The goal is to provide:

- a clear structure for data storage
- type-safe access from the backend
- a maintainable schema for future features

## Scope

This document describes the **core database structure and schema** (Prisma + PostgreSQL).
For runtime and game persistence architecture, see:
→ Database Architecture Overview

---

## 2. Database Stack

```mermaid
flowchart LR
	subgraph backend["NestJS Backend"]
		service["Service Layer"]
	end

	subgraph prisma["Prisma ORM"]
		client["Prisma Client"]
	end

	subgraph db["PostgreSQL"]
		user["User Table"]
	end

	service --> client --> user
```

### Explanation

- The backend does **not** query the database directly
- Prisma acts as an abstraction layer
- Prisma provides:
	- type safety
	- schema definition
	- query builder

---

## 3. Prisma Schema Overview

The database structure is defined in:

```
schema.prisma
```

This file defines:

- models (tables)
- fields (columns)
- relations between models

---

## 4. User Model

The core model currently implemented is the **User** model.

```prisma
model User {
	id           Int     @id @default(autoincrement())
	email        String  @unique
	passwordHash String
	username     String  @unique
	bio          String?
	avatar       String
	wins         Int     @default(0)
	losses       Int     @default(0)
	draws        Int     @default(0)
}
```

---

## 5. User Model Explanation

### Core Fields

- `id` → primary key
- `email` → unique identifier for login
- `passwordHash` → hashed password (bcrypt)
- `username` → public identifier

### Optional Fields

- `bio` → optional user description

### Game-related Fields

- `wins`
- `losses`
- `draws`

These fields allow tracking basic player statistics.

---

## 6. Data Flow

```mermaid
sequenceDiagram
	participant S as Service
	participant P as Prisma
	participant DB as Database

	S->>P: Query (find / create / update)
	P->>DB: SQL query
	DB-->>P: Result
	P-->>S: Typed result
```

---

## 7. Why Prisma is Used

Prisma provides:

### Type Safety
- queries return typed objects
- reduces runtime errors

### Schema Centralization
- all models defined in one place
- easier to maintain

### Developer Experience
- autocomplete
- readable queries

---

## 8. Migrations

Database changes are handled through Prisma migrations.

Typical workflow:

```
npx prisma migrate dev
```

This ensures:

- schema changes are tracked
- database stays in sync with code

---

## 9. Relationships (Future Expansion)

The current schema is minimal.

Future models may include:

- Game
- Match history
- Friends / relationships

These would introduce relations such as:

```mermaid
flowchart LR
	User --> Game
	User --> Match
```

These are not fully implemented yet but are expected as the project evolves.

---

## 10. Data Integrity

Key constraints:

- unique email
- unique username
- auto-incremented primary key

These constraints ensure:

- no duplicate users
- consistent identity handling

---

## 11. Security Considerations

- passwords are stored as hashes
- no sensitive data is exposed directly
- backend controls all DB access

---

## 12. Summary

The database architecture:

- uses PostgreSQL for reliability
- uses Prisma for structured access
- defines a clear User model
- is designed to scale with additional features

This provides a solid foundation for authentication, gameplay, and future modules.

---

## 13. Sources

### Database & SQL
- PostgreSQL Documentation: https://www.postgresql.org/docs/

### Prisma ORM
- Prisma Docs: https://www.prisma.io/docs

### Database Design
- Database Design Basics (Microsoft): https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics

---

## 14. Notes on Sources

- PostgreSQL docs used for relational database behavior.
- Prisma docs used for ORM and schema design.
- Database design principles ensure scalability and consistency.
