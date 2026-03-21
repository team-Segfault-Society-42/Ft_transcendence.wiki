# Next Steps

## Planned improvements

- Add authentication with email, password, and JWT
- Replace `prisma db push` with proper migrations
- Add a `DELETE` endpoint
- Expand user features and profile management
- Improve test coverage
- Continue frontend and backend integration

## Current priorities

### Authentication

The next major step is to secure the backend and user flows.

Planned work:

- email and password authentication
- JWT-based session handling
- protected routes
- user login and registration flow

### Database improvements

The current setup works for development, but it should evolve toward a more production-ready workflow.

Planned work:

- replace `prisma db push` with migrations
- improve schema evolution tracking
- prepare safer database updates

### API improvements

The users module already supports `GET`, `POST`, and `PATCH`.

Next additions:

- `DELETE /api/users/:id`
- more complete profile management
- additional validation and business rules

### Testing and integration

Planned work:

- expand backend endpoint testing
- improve frontend and backend integration
- validate full user flows from UI to database

## Related issues

- closes #62
- closes #93