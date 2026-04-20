# Sources & References

## Introduction

This document aggregates all sources used across the project.

Each module also includes its own sources section, but this page provides a **global index** of references used throughout the backend and overall system design.

---

## Authentication

### JWT
- RFC 7519 (JSON Web Token): https://datatracker.ietf.org/doc/html/rfc7519
- Auth0 JWT Guide: https://auth0.com/docs/secure/tokens/json-web-tokens

### OAuth 2.0
- RFC 6749 (OAuth 2.0): https://datatracker.ietf.org/doc/html/rfc6749
- 42 API OAuth Flow: https://api.intra.42.fr/apidoc/guides/web_application_flow

### NestJS Authentication
- https://docs.nestjs.com/security/authentication
- https://docs.nestjs.com/guards

### Password Security
- bcrypt (npm): https://www.npmjs.com/package/bcrypt
- OWASP Password Storage: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

### Cookies / HTTP
- MDN Cookies: https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
- Set-Cookie Header: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

---

## Backend Architecture

### NestJS Core
- https://docs.nestjs.com/first-steps
- https://docs.nestjs.com/controllers
- https://docs.nestjs.com/providers

### Request Lifecycle & Guards
- https://docs.nestjs.com/guards
- https://docs.nestjs.com/fundamentals/execution-context

### Validation (DTO / Pipes)
- https://docs.nestjs.com/techniques/validation

### General Architecture
- Layered Architecture (Martin Fowler): https://martinfowler.com/bliki/LayeredArchitecture.html

---

## API Design

### HTTP & REST
- MDN HTTP Overview: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Microsoft REST API Design: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design

### Swagger / OpenAPI
- NestJS Swagger: https://docs.nestjs.com/openapi/introduction
- OpenAPI Spec: https://swagger.io/specification/

### API Testing (curl)
- curl man page: https://curl.se/docs/manpage.html

---

## Database

### PostgreSQL
- https://www.postgresql.org/docs/

### Prisma
- https://www.prisma.io/docs

### Database Design
- https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics

---

## DevOps & Infrastructure

### Docker
- https://docs.docker.com/

### Docker Compose
- https://docs.docker.com/compose/

### nginx
- https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

### Configuration Principles
- Twelve-Factor App: https://12factor.net/config

---

## Notes

- Sources are grouped by system (auth, backend, API, database, DevOps)
- Each wiki page references a subset of these sources locally
- This page provides a global view for evaluation and traceability

---

## Future Contributions

Team members can extend this file by adding:

- frontend documentation sources
- game logic references
- websocket / real-time architecture sources

This ensures the documentation evolves alongside the project.
