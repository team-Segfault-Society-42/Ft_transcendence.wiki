# GitHub Wiki — Swagger / OpenAPI Documentation Guide for ft_transcendence

**Project:** ft_transcendence  
**Topic:** Keeping API documentation updated with Swagger / OpenAPI  
**Main audience:** Backend developers, frontend developers, reviewers, and evaluators  
**Recommended wiki page title:** `Swagger and API Documentation`

---

# Index

## Part 1 — Purpose and Team Rule
1. Why this page exists
2. What Swagger/OpenAPI is
3. Why this matters for ft_transcendence
4. Team rule: every backend endpoint must update Swagger

## Part 2 — Current Project Context
5. Current stack
6. Where Swagger is useful in this project
7. What frontend needs to know
8. Does frontend need Swagger setup?

## Part 3 — Backend Swagger Setup
9. Main backend files involved
10. Global Swagger setup in `main.ts`
11. Controller-level documentation
12. Endpoint-level documentation
13. DTO-level documentation
14. Response DTO documentation
15. Auth and cookie documentation
16. Error response documentation

## Part 4 — Step-by-Step Workflow for Every New Feature
17. Step 1 — Create or update the route
18. Step 2 — Create or update DTOs
19. Step 3 — Add validation decorators
20. Step 4 — Add Swagger decorators
21. Step 5 — Add response examples
22. Step 6 — Test in Swagger UI
23. Step 7 — Test with curl or frontend
24. Step 8 — Review before PR

## Part 5 — Game Module Examples
25. Recommended game Swagger structure
26. Example: create game endpoint
27. Example: join game endpoint
28. Example: make move endpoint
29. Example: get game status endpoint
30. Example: match history endpoint

## Part 6 — Frontend Usage
31. What frontend should use Swagger for
32. Why frontend usually does not need its own Swagger setup
33. How Swagger helps frontend developers
34. Optional: generating frontend API types later

## Part 7 — Pull Request Checklist
35. Backend PR checklist
36. Frontend PR checklist
37. Game feature checklist
38. Reviewer checklist

## Part 8 — Common Mistakes
39. Route exists but Swagger is outdated
40. DTO validates but has no `@ApiProperty`
41. Swagger says one thing but backend returns another
42. Forgetting auth decorators
43. Forgetting error responses
44. Confusing Swagger with validation

## Part 9 — Sources
45. Official sources

---

# Part 1 — Purpose and Team Rule

## 1. Why this page exists

This wiki page explains how every team member should keep the API documentation updated when adding, changing, or deleting backend endpoints.

In our project, Swagger is not just a nice visual page. It is the living documentation of the backend API.

It should help the team answer questions like:

- What endpoints exist?
- Which routes require login?
- What body does a POST endpoint expect?
- What parameters does a route need?
- What does the backend return?
- What errors can happen?
- How can frontend test the backend before integrating it?
- How can evaluators quickly understand and test the API?

The goal is simple:

> When someone changes backend behavior, the Swagger documentation must change with it.

---

## 2. What Swagger/OpenAPI is

OpenAPI is a standard format used to describe REST APIs.

Swagger is a group of tools around OpenAPI. In our case, Swagger UI gives us a web page where we can see and test the backend endpoints.

In NestJS, Swagger documentation is generated mostly through decorators.

Example:

```ts
@ApiOperation({ summary: 'Create a new game' })
@ApiResponse({ status: 201, description: 'Game created successfully' })
@Post()
createGame() {
	// ...
}
```

This means that the documentation lives close to the code.

That is good because when we modify the endpoint, we can update the documentation in the same file.

---

## 3. Why this matters for ft_transcendence

ft_transcendence is a team project with several backend and frontend features:

- authentication
- users
- profiles
- games
- matchmaking
- game status
- match history
- statistics
- possibly OAuth
- possibly 2FA
- possibly friends or social features

If the API is not documented, frontend developers have to guess how to call the backend.

That creates problems like:

- wrong request body
- wrong route path
- wrong cookie/auth assumption
- wrong response shape
- frontend waiting for backend clarification
- backend changing behavior without frontend knowing

Swagger reduces this problem.

---

## 4. Team rule: every backend endpoint must update Swagger

Every backend PR that adds or modifies an endpoint should include Swagger updates.

Minimum rule:

```txt
If you add or change a controller route, update Swagger in the same PR.
```

This includes:

- new route
- changed route path
- changed request body
- changed query parameter
- changed route parameter
- changed response shape
- changed authentication requirement
- new error case
- removed endpoint

---

# Part 2 — Current Project Context

## 5. Current stack

The project stack is:

```txt
Frontend: React + Vite
Backend: NestJS
Database: PostgreSQL
ORM: Prisma
Proxy: nginx
Documentation: Swagger / OpenAPI on backend
```

The backend uses NestJS, which has official Swagger/OpenAPI support through `@nestjs/swagger`.

The frontend uses React + Vite. React does not normally expose REST API endpoints itself in this project. Therefore, frontend does not need a Swagger setup unless we later decide to generate frontend API types or display the OpenAPI spec inside the frontend.

---

## 6. Where Swagger is useful in this project

Swagger is useful for all backend modules, especially:

```txt
auth
users
game
matches
friends
statistics
2FA
OAuth callback-related routes
avatar upload
admin or moderation routes
```

For the game work, Swagger is especially useful because frontend needs to know:

- how to create a game
- how to join a game
- how to leave a game
- how to send a move
- how to fetch game status
- how to fetch live/waiting games
- how to fetch match history
- how to read win/loss/statistics data

---

## 7. What frontend needs to know

Frontend developers do not usually write Swagger decorators.

But they should use Swagger as a reference when calling the backend.

Frontend should check Swagger for:

- route path
- HTTP method
- body shape
- required fields
- optional fields
- response shape
- authentication requirement
- possible errors

Example:

```txt
Before writing fetch('/api/game/move'), frontend should check Swagger:
- Is the route POST /game/move or POST /games/:id/move?
- Does it need gameId in body or in route param?
- Does it need position, row/col, or index?
- Does it require login cookie?
- What does it return after the move?
```

---

## 8. Does frontend need Swagger setup?

Usually, no.

Swagger documents HTTP APIs. In this project, the HTTP API is mainly exposed by the NestJS backend.

React/Vite frontend does not need its own Swagger setup because it is not the API server.

Frontend can still benefit from Swagger in 3 ways:

1. Use Swagger UI manually during development.
2. Use the generated OpenAPI JSON later to generate TypeScript API types.
3. Use Swagger as the contract between frontend and backend.

Optional future improvement:

```txt
Generate TypeScript client/types from the OpenAPI JSON.
```

That would help frontend avoid manually rewriting backend response types. But this is optional and should not block current work.

---

# Part 3 — Backend Swagger Setup

## 9. Main backend files involved

Swagger work usually touches these files:

```txt
backend/src/main.ts
backend/src/modules/<module>/<module>.controller.ts
backend/src/modules/<module>/dto/*.dto.ts
backend/src/modules/<module>/entities/*.entity.ts
backend/src/modules/<module>/dto/*response.dto.ts
```

For the game module, likely files are:

```txt
backend/src/modules/game/game.controller.ts
backend/src/modules/game/game.service.ts
backend/src/modules/game/dto/create-game.dto.ts
backend/src/modules/game/dto/join-game.dto.ts
backend/src/modules/game/dto/make-move.dto.ts
backend/src/modules/game/dto/game-state-response.dto.ts
backend/src/modules/game/dto/match-history-response.dto.ts
```

The service file usually does not need Swagger decorators because Swagger documents the API layer, not the internal logic.

The controller and DTOs are the most important.

---

## 10. Global Swagger setup in `main.ts`

Swagger should be configured once globally in `backend/src/main.ts`.

A typical setup looks like this:

```ts
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

const config = new DocumentBuilder()
	.setTitle('ft_transcendence API')
	.setDescription('API documentation for the ft_transcendence backend')
	.setVersion('1.0')
	.addCookieAuth('access_token')
	.build();

const document = SwaggerModule.createDocument(app, config);

SwaggerModule.setup('api-docs', app, document);
```

Important notes:

- `DocumentBuilder` defines the general API documentation.
- `SwaggerModule.createDocument()` creates the OpenAPI document.
- `SwaggerModule.setup('api-docs', app, document)` exposes the Swagger UI route.
- `.addCookieAuth('access_token')` is useful because the project uses a JWT inside an HttpOnly cookie.

Because this project uses nginx with `/api` as a prefix, the visible URL may be:

```txt
http://localhost:1024/api/api-docs
```

depending on the current proxy and backend prefix configuration.

---

## 11. Controller-level documentation

Every controller should have an `@ApiTags()` decorator.

Example:

```ts
import { ApiTags } from '@nestjs/swagger';

@ApiTags('Game')
@Controller('game')
export class GameController {
	// endpoints here
}
```

Recommended tags:

```txt
Auth
Users
Game
Matches
Friends
Statistics
Two-Factor Authentication
OAuth
Avatar
```

This keeps the Swagger UI organized.

---

## 12. Endpoint-level documentation

Every endpoint should document:

- what it does
- what it receives
- what it returns
- whether it needs login
- what errors can happen

Common decorators:

```ts
@ApiOperation()
@ApiOkResponse()
@ApiCreatedResponse()
@ApiBadRequestResponse()
@ApiUnauthorizedResponse()
@ApiForbiddenResponse()
@ApiNotFoundResponse()
@ApiBody()
@ApiParam()
@ApiQuery()
@ApiCookieAuth()
```

Example:

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Join an existing game' })
@ApiParam({
	name: 'gameId',
	description: 'ID of the game to join',
	example: 'game_123',
})
@ApiOkResponse({
	description: 'The player joined the game successfully',
	type: GameStateResponseDto,
})
@ApiNotFoundResponse({
	description: 'Game not found',
})
@ApiBadRequestResponse({
	description: 'Game is already full or cannot be joined',
})
@Post(':gameId/join')
joinGame(
	@Param('gameId') gameId: string,
	@Req() req: AuthenticatedRequest,
) {
	return this.gameService.joinGame(req.user.sub, gameId);
}
```

---

## 13. DTO-level documentation

DTO means Data Transfer Object.

DTOs describe request bodies.

Example:

```ts
export class MakeMoveDto {
	@ApiProperty({
		example: 'game_123',
		description: 'ID of the game where the move is played',
	})
	@IsString()
	@IsNotEmpty()
	gameId: string;

	@ApiProperty({
		example: 4,
		description: 'Board position selected by the player. For Tic-Tac-Toe, valid values are 0 to 8.',
		minimum: 0,
		maximum: 8,
	})
	@IsInt()
	@Min(0)
	@Max(8)
	position: number;
}
```

Important:

- `@ApiProperty()` documents the field.
- `class-validator` decorators validate the field.
- Swagger documentation and validation are not the same thing.

---

## 14. Response DTO documentation

If an endpoint returns a complex object, create a response DTO.

Example:

```ts
export class GamePlayerDto {
	@ApiProperty({ example: 1 })
	id: number;

	@ApiProperty({ example: 'nico' })
	username: string;

	@ApiProperty({
		example: '/uploads/avatars/default.png',
		nullable: true,
	})
	avatar: string | null;
}
```

Then use it inside another response:

```ts
export class GameStateResponseDto {
	@ApiProperty({ example: 'game_123' })
	id: string;

	@ApiProperty({
		example: 'in_progress',
		enum: ['waiting', 'in_progress', 'finished'],
	})
	status: 'waiting' | 'in_progress' | 'finished';

	@ApiProperty({
		example: ['X', null, 'O', null, 'X', null, null, null, null],
		description: 'Current Tic-Tac-Toe board state',
	})
	board: Array<'X' | 'O' | null>;

	@ApiProperty({ type: GamePlayerDto })
	player1: GamePlayerDto;

	@ApiProperty({ type: GamePlayerDto, nullable: true })
	player2: GamePlayerDto | null;

	@ApiProperty({
		example: 1,
		nullable: true,
		description: 'User ID of the player whose turn it is',
	})
	currentTurnUserId: number | null;
}
```

Then in the controller:

```ts
@ApiOkResponse({
	description: 'Returns the current game state',
	type: GameStateResponseDto,
})
```

---

## 15. Auth and cookie documentation

If an endpoint requires login, add:

```ts
@ApiCookieAuth()
```

Example:

```ts
@ApiCookieAuth()
@Get('me')
getMe(@Req() req: AuthenticatedRequest) {
	return this.authService.getMe(req.user.sub);
}
```

This tells Swagger that the endpoint requires cookie authentication.

However, remember:

- `@ApiCookieAuth()` only documents the requirement.
- The real protection comes from the NestJS guard.
- In this project, protected routes are likely handled by the global `JwtAuthGuard`.
- Public routes are likely marked with `@Public()`.

So for protected routes:

```txt
Guard protects the endpoint.
Swagger explains that the endpoint is protected.
```

---

## 16. Error response documentation

Do not only document success.

Document common errors too.

Examples:

```ts
@ApiBadRequestResponse({
	description: 'Invalid request body',
})
@ApiUnauthorizedResponse({
	description: 'User is not authenticated',
})
@ApiForbiddenResponse({
	description: 'User is not allowed to perform this action',
})
@ApiNotFoundResponse({
	description: 'Game not found',
})
```

For game endpoints, common errors include:

```txt
400 Bad Request:
- invalid move
- game already full
- game already finished
- position already taken

401 Unauthorized:
- user is not logged in

403 Forbidden:
- user is not a player in this game
- user tries to play when it is not their turn

404 Not Found:
- game does not exist
- match history target does not exist
```

---

# Part 4 — Step-by-Step Workflow for Every New Feature

## 17. Step 1 — Create or update the route

When adding backend behavior, first identify the route.

Example:

```ts
@Post('move')
makeMove() {
	// ...
}
```

Ask:

```txt
What is the HTTP method?
What is the route path?
Is the route public or protected?
Does it use params?
Does it use query?
Does it use body?
What does it return?
```

---

## 18. Step 2 — Create or update DTOs

If the route receives a body, use a DTO.

Example:

```ts
export class MakeMoveDto {
	gameId: string;
	position: number;
}
```

Do not leave request body data as untyped `any`.

Bad:

```ts
@Post('move')
makeMove(@Body() body: any) {
	// ...
}
```

Better:

```ts
@Post('move')
makeMove(@Body() makeMoveDto: MakeMoveDto) {
	// ...
}
```

---

## 19. Step 3 — Add validation decorators

DTOs should validate incoming data.

Example:

```ts
export class MakeMoveDto {
	@IsString()
	@IsNotEmpty()
	gameId: string;

	@IsInt()
	@Min(0)
	@Max(8)
	position: number;
}
```

This works with the global `ValidationPipe`.

Recommended validation decorators:

```txt
@IsString()
@IsNotEmpty()
@IsOptional()
@IsInt()
@Min()
@Max()
@IsBoolean()
@IsEnum()
@IsEmail()
@MinLength()
@MaxLength()
@Matches()
```

---

## 20. Step 4 — Add Swagger decorators

Add Swagger documentation in the controller and DTO.

DTO example:

```ts
@ApiProperty({
	example: 'game_123',
	description: 'ID of the game where the move is played',
})
@IsString()
@IsNotEmpty()
gameId: string;
```

Controller example:

```ts
@ApiOperation({ summary: 'Play a move in a Tic-Tac-Toe game' })
@ApiBody({ type: MakeMoveDto })
@ApiOkResponse({
	description: 'Move accepted and updated game state returned',
	type: GameStateResponseDto,
})
@Post('move')
makeMove(@Body() makeMoveDto: MakeMoveDto) {
	// ...
}
```

---

## 21. Step 5 — Add response examples

Swagger is much easier to understand when fields have examples.

Example:

```ts
@ApiProperty({
	example: 'finished',
	enum: ['waiting', 'in_progress', 'finished'],
})
status: 'waiting' | 'in_progress' | 'finished';
```

For nullable fields:

```ts
@ApiProperty({
	example: null,
	nullable: true,
})
winnerId: number | null;
```

For arrays:

```ts
@ApiProperty({
	type: [MatchHistoryItemDto],
})
matches: MatchHistoryItemDto[];
```

---

## 22. Step 6 — Test in Swagger UI

After coding, open:

```txt
http://localhost:1024/api/api-docs
```

Check:

```txt
Does the endpoint appear?
Is it under the correct tag?
Is the method correct?
Is the path correct?
Does the request body appear?
Are required fields shown?
Are examples clear?
Are response codes documented?
Does auth appear when needed?
```

---

## 23. Step 7 — Test with curl or frontend

Swagger is documentation and a testing helper, but it should not be the only test.

Also test with:

```txt
curl
browser devtools
frontend fetch
Postman/Insomnia if used by the team
```

Example curl with cookies:

```bash
curl -i \
	-c cookies.txt \
	-H "Content-Type: application/json" \
	-d '{"email":"YOUR_EMAIL","password":"Secret123"}' \
	http://localhost:1024/api/auth/login
```

Then call a protected endpoint:

```bash
curl -i \
	-b cookies.txt \
	-H "Content-Type: application/json" \
	-d '{"gameId":"game_123","position":4}' \
	http://localhost:1024/api/game/move
```

---

## 24. Step 8 — Review before PR

Before opening a PR, check:

```txt
Did I update Swagger?
Did I update DTO examples?
Did I document errors?
Did I test in /api/api-docs?
Did I test the endpoint outside Swagger?
Does the frontend know the final route shape?
```

---

# Part 5 — Game Module Examples

## 25. Recommended game Swagger structure

Recommended files:

```txt
backend/src/modules/game/game.controller.ts
backend/src/modules/game/dto/create-game.dto.ts
backend/src/modules/game/dto/join-game.dto.ts
backend/src/modules/game/dto/make-move.dto.ts
backend/src/modules/game/dto/game-state-response.dto.ts
backend/src/modules/game/dto/live-game-response.dto.ts
backend/src/modules/game/dto/match-history-response.dto.ts
```

Recommended tag:

```ts
@ApiTags('Game')
```

Recommended response DTOs:

```txt
GamePlayerDto
GameStateResponseDto
LiveGameResponseDto
MatchHistoryItemDto
MatchHistoryResponseDto
```

---

## 26. Example: create game endpoint

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Create a new game waiting for another player' })
@ApiCreatedResponse({
	description: 'Game created successfully',
	type: GameStateResponseDto,
})
@ApiUnauthorizedResponse({
	description: 'User must be logged in to create a game',
})
@Post()
createGame(@Req() req: AuthenticatedRequest) {
	return this.gameService.createGame(req.user.sub);
}
```

What this tells the team:

```txt
- The route creates a game.
- The user must be logged in.
- The response is a GameStateResponseDto.
- Frontend can call this route when the player chooses to create or wait for a game.
```

---

## 27. Example: join game endpoint

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Join an existing waiting game' })
@ApiParam({
	name: 'gameId',
	description: 'ID of the game to join',
	example: 'game_123',
})
@ApiOkResponse({
	description: 'Game joined successfully',
	type: GameStateResponseDto,
})
@ApiBadRequestResponse({
	description: 'Game cannot be joined',
})
@ApiNotFoundResponse({
	description: 'Game not found',
})
@Post(':gameId/join')
joinGame(
	@Param('gameId') gameId: string,
	@Req() req: AuthenticatedRequest,
) {
	return this.gameService.joinGame(req.user.sub, gameId);
}
```

---

## 28. Example: make move endpoint

DTO:

```ts
export class MakeMoveDto {
	@ApiProperty({
		example: 'game_123',
		description: 'ID of the game where the move is played',
	})
	@IsString()
	@IsNotEmpty()
	gameId: string;

	@ApiProperty({
		example: 4,
		description: 'Board position. For Tic-Tac-Toe, valid values are 0 to 8.',
		minimum: 0,
		maximum: 8,
	})
	@IsInt()
	@Min(0)
	@Max(8)
	position: number;
}
```

Controller:

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Play a move in the current game' })
@ApiBody({ type: MakeMoveDto })
@ApiOkResponse({
	description: 'Move accepted and updated game state returned',
	type: GameStateResponseDto,
})
@ApiBadRequestResponse({
	description: 'Invalid move, occupied position, finished game, or invalid body',
})
@ApiForbiddenResponse({
	description: 'User is not allowed to play this move',
})
@ApiNotFoundResponse({
	description: 'Game not found',
})
@Post('move')
makeMove(
	@Body() makeMoveDto: MakeMoveDto,
	@Req() req: AuthenticatedRequest,
) {
	return this.gameService.makeMove(req.user.sub, makeMoveDto);
}
```

---

## 29. Example: get game status endpoint

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Get the current status of a game' })
@ApiParam({
	name: 'gameId',
	description: 'ID of the game to inspect',
	example: 'game_123',
})
@ApiOkResponse({
	description: 'Current game state',
	type: GameStateResponseDto,
})
@ApiNotFoundResponse({
	description: 'Game not found',
})
@Get(':gameId/status')
getGameStatus(@Param('gameId') gameId: string) {
	return this.gameService.getGameStatus(gameId);
}
```

---

## 30. Example: match history endpoint

Response DTO:

```ts
export class MatchHistoryItemDto {
	@ApiProperty({ example: 42 })
	id: number;

	@ApiProperty({ example: '2026-05-04T15:30:00.000Z' })
	createdAt: string;

	@ApiProperty({ example: 'win', enum: ['win', 'loss', 'draw'] })
	result: 'win' | 'loss' | 'draw';

	@ApiProperty({ example: 3 })
	myScore: number;

	@ApiProperty({ example: 1 })
	opponentScore: number;

	@ApiProperty({
		example: {
			id: 2,
			username: 'simo',
			avatar: '/uploads/avatars/default.png',
		},
	})
	opponent: {
		id: number;
		username: string;
		avatar: string | null;
	};
}
```

Controller:

```ts
@ApiCookieAuth()
@ApiOperation({ summary: 'Get match history for the logged-in user' })
@ApiOkResponse({
	description: 'Match history returned successfully',
	type: MatchHistoryItemDto,
	isArray: true,
})
@ApiUnauthorizedResponse({
	description: 'User must be logged in',
})
@Get('history/me')
getMyMatchHistory(@Req() req: AuthenticatedRequest) {
	return this.gameService.getMatchHistory(req.user.sub);
}
```

Important project rule:

```txt
Match history responses should return safe public user information only.
Do not expose passwordHash, email, twoFactorSecret, OAuth provider internals, or private fields.
```

---

# Part 6 — Frontend Usage

## 31. What frontend should use Swagger for

Frontend should use Swagger as the backend contract.

Before implementing a frontend call, check:

```txt
1. Correct URL
2. Correct method
3. Correct body
4. Correct auth requirement
5. Correct success response
6. Correct error responses
```

Example frontend fetch:

```ts
async function makeMove(gameId: string, position: number) {
	const response = await fetch('/api/game/move', {
		method: 'POST',
		headers: {
			'Content-Type': 'application/json',
		},
		credentials: 'include',
		body: JSON.stringify({
			gameId,
			position,
		}),
	});

	if (!response.ok) {
		throw new Error('Failed to make move');
	}

	return response.json();
}
```

Important for cookie auth:

```ts
credentials: 'include'
```

This is needed when frontend requests must send cookies.

---

## 32. Why frontend usually does not need its own Swagger setup

Frontend does not usually need Swagger because:

```txt
Swagger documents APIs.
The backend exposes the API.
The frontend consumes the API.
```

React components are not REST endpoints.

Therefore, frontend should not duplicate Swagger documentation manually.

Instead:

```txt
Backend documents the API using Swagger.
Frontend reads Swagger and follows it.
```

---

## 33. How Swagger helps frontend developers

Swagger helps frontend developers avoid guessing.

Example:

Without Swagger:

```txt
Frontend asks:
"Do I send playerId, userId, or nothing?"
"Does move use row/col or index?"
"Does the route return only success true or the whole game state?"
```

With Swagger:

```txt
Frontend checks the route and sees:
POST /game/move
body: { gameId: string, position: number }
response: GameStateResponseDto
auth: access_token cookie required
```

---

## 34. Optional: generating frontend API types later

Later, the team could generate TypeScript types from the OpenAPI JSON.

Possible benefit:

```txt
Backend response DTOs become frontend TypeScript types.
Frontend has fewer manual type mismatches.
```

Possible tools:

```txt
openapi-typescript
swagger-typescript-api
openapi-generator
```

This is optional.

It should not block current development.

The priority now is:

```txt
Keep backend Swagger accurate.
Use Swagger manually as the frontend/backend contract.
```

---

# Part 7 — Pull Request Checklist

## 35. Backend PR checklist

Before opening a backend PR:

```txt
[ ] Every new endpoint has @ApiOperation
[ ] Every new endpoint has success response documentation
[ ] Common errors are documented
[ ] Protected endpoints have @ApiCookieAuth
[ ] Request bodies use DTOs
[ ] DTO fields have validation decorators
[ ] DTO fields have @ApiProperty or @ApiPropertyOptional
[ ] Response shape is documented with response DTOs when useful
[ ] Swagger UI was opened and checked
[ ] curl or frontend test was done
```

---

## 36. Frontend PR checklist

Before opening a frontend PR that calls the backend:

```txt
[ ] I checked Swagger before writing the fetch
[ ] The route path matches Swagger
[ ] The method matches Swagger
[ ] The body matches Swagger
[ ] credentials: 'include' is used when auth cookies are needed
[ ] Error handling exists for non-2xx responses
[ ] The frontend type matches the documented response shape
[ ] I tested with the backend running
```

---

## 37. Game feature checklist

For game work:

```txt
[ ] Create game route is documented
[ ] Join game route is documented
[ ] Leave game route is documented
[ ] Make move route is documented
[ ] Game status route is documented
[ ] Live/waiting games route is documented
[ ] Match history route is documented
[ ] Game response DTO does not expose private user fields
[ ] Error cases are documented
[ ] Swagger examples use realistic values
```

---

## 38. Reviewer checklist

When reviewing a PR:

```txt
[ ] Did the code change the API?
[ ] If yes, did Swagger change too?
[ ] Are examples clear?
[ ] Are DTOs validated?
[ ] Does Swagger match the real response?
[ ] Are protected routes documented as protected?
[ ] Are unsafe fields excluded from response DTOs?
[ ] Can I test the route from Swagger UI?
```

---

# Part 8 — Common Mistakes

## 39. Route exists but Swagger is outdated

Problem:

```txt
Backend route was changed, but Swagger still shows the old body or old path.
```

Result:

```txt
Frontend calls the wrong API.
Reviewers get confused.
Testing takes longer.
```

Fix:

```txt
Update the controller decorators and DTO @ApiProperty fields in the same PR.
```

---

## 40. DTO validates but has no `@ApiProperty`

Problem:

```ts
@IsString()
@IsNotEmpty()
username: string;
```

This validates, but Swagger may not clearly show the field.

Fix:

```ts
@ApiProperty({
	example: 'nico',
	description: 'Public username displayed in the app',
})
@IsString()
@IsNotEmpty()
username: string;
```

---

## 41. Swagger says one thing but backend returns another

Problem:

```txt
Swagger says the endpoint returns { success: true }
but the backend returns a full game object.
```

Fix:

```txt
Create or update the response DTO.
Use @ApiOkResponse({ type: CorrectResponseDto }).
```

---

## 42. Forgetting auth decorators

Problem:

```txt
The route is protected by JwtAuthGuard, but Swagger does not show that auth is required.
```

Fix:

```ts
@ApiCookieAuth()
```

Add it on protected endpoints or possibly on the whole controller if every route is protected.

---

## 43. Forgetting error responses

Problem:

```txt
Swagger only shows 200 OK, but the endpoint can return 400, 401, 403, or 404.
```

Fix:

```ts
@ApiBadRequestResponse({ description: 'Invalid move' })
@ApiUnauthorizedResponse({ description: 'User is not authenticated' })
@ApiForbiddenResponse({ description: 'Not allowed to play this move' })
@ApiNotFoundResponse({ description: 'Game not found' })
```

---

## 44. Confusing Swagger with validation

Swagger does not protect the backend.

This:

```ts
@ApiProperty({ example: 'nico' })
username: string;
```

documents the field.

This:

```ts
@IsString()
@IsNotEmpty()
username: string;
```

validates the field.

Use both.

Correct:

```ts
@ApiProperty({
	example: 'nico',
	description: 'Public username',
})
@IsString()
@IsNotEmpty()
username: string;
```

---

# Part 9 — Sources

## 45. Official sources

1. NestJS Documentation — OpenAPI Introduction  
   https://docs.nestjs.com/openapi/introduction

2. NestJS Documentation — OpenAPI Operations  
   https://docs.nestjs.com/openapi/operations

3. NestJS Documentation — OpenAPI Decorators  
   https://docs.nestjs.com/openapi/decorators

4. Swagger Documentation — What Is OpenAPI?  
   https://swagger.io/docs/specification/v3_0/about/

5. OpenAPI Specification  
   https://swagger.io/specification/

6. Swagger UI Documentation  
   https://swagger.io/tools/swagger-ui/

7. Vite Documentation — Server Options  
   https://vite.dev/config/server-options

---

# Final Team Summary

Swagger should be treated as part of the backend code quality.

For every backend feature:

```txt
Controller route
+ DTO validation
+ Swagger decorators
+ response documentation
+ error documentation
+ Swagger UI test
= API ready for frontend and review
```

Frontend usually does not need its own Swagger setup because it consumes the backend API rather than exposing one.

But frontend should use Swagger every time it integrates with backend routes.

This keeps the project easier to test, easier to review, and easier to explain during evaluation.
