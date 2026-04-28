# Backend Programming Rules

These rules are mandatory for the FutStats back-end. Their purpose is to protect the project architecture and prevent the code from growing in an unorganized way.

## General Rules

- The back-end lives inside `backend/`.
- The global API prefix must be kept as `/api`.
- Each domain must have its own module.
- All new code must pass formatting, linting and available tests.
- `any` is not allowed, neither explicit nor implicit.
- Do not leave `console.log` debugging statements in production code.
- Do not hardcode credentials, tokens, users or database connection strings.

## Imports

- Every file with imports must use commented blocks.
- The first block must start with `// 1. External imports`.
- The second block must start with `// 2. Internal imports`.
- There must be a blank line between blocks.
- Imports must be alphabetically ordered within each block.
- Imports used only as types must be declared with `import type`.
- No unused imports are allowed.

Mandatory example:

```typescript
// 1. External imports
import { Controller, Get, Param } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';

// 2. Internal imports
import type { PlayerEntity } from './entities/player.entity';
import { PlayersService } from './players.service';
```

## Architecture

- Organize code by domain: `auth`, `users`, `teams`, `players`, `matches`.
- Each domain must include module, controller, service, DTOs and entity/model when applicable.
- `AppModule` should only compose modules and global configuration.
- No module should be created but not registered.
- Communication with the front-end is done via REST endpoints, not by sharing internal files between projects.

## Controllers

- A controller must not contain business rules.
- A controller must not access the database directly.
- Routes must be descriptive and RESTful.
- Use `GET`, `POST`, `PATCH` and `DELETE` according to the real action.
- Avoid routes with verbs in the name such as `/getTeams` or `/createPlayerNow`.
- Protected routes must declare guards on the controller or method.

## Services

- All domain rules must live in the service.
- Before updating or deleting, validate that the resource exists.
- Before creating a player, validate that the associated team exists.
- Before creating a match, validate that home and away teams exist and are not the same team.
- Derived statistics must be calculated in a single place to avoid differences between views.
- Coordination between multiple entities should be resolved in services, not controllers.

## DTOs and Validation

- Every input body must have a DTO.
- DTOs must use validators such as `IsString`, `IsNumber`, `IsEmail`, `IsEnum`, `IsOptional` or equivalents.
- Update DTOs should allow optional fields but not unknown fields.
- Do not receive full entities from the client.
- IDs received as parameters must be converted and validated before use.
- The back-end must not trust that the front-end already validated the data.

## Persistence

- The database is the source of truth.
- The front-end must not depend on seeders to display real information.
- Relationships must be modeled clearly: player-team and match-teams.
- Do not delete related data without reviewing the impact on other domains.
- Avoid `synchronize: true` in delivery or production environments if migrations are used.
- Repeated queries must be encapsulated in service or repository methods.

## Authentication and Authorization

- Authentication belongs to the `auth` module.
- Passwords must not be stored in plain text.
- Login must respond with a token and public user data, never with a password hash.
- Tokens are validated with guards.
- Administrative routes must only allow users with the authorized role.
- Validated user information must be attached to the request via the guard or strategy.
- Do not duplicate authentication logic inside `teams`, `players` or `matches`.

## Error Handling

- Use Nest.js exceptions: `NotFoundException`, `BadRequestException`, `ConflictException`, `UnauthorizedException` and `ForbiddenException`.
- Do not return manual error objects like `{ error: true }`.
- Messages must explain the problem without exposing sensitive data.
- Fail fast when a relation does not exist.
- Do not hide validation errors with generic messages.

## Contracts with the Front-end

- Keep responses in `camelCase`.
- Document endpoint changes before modifying front-end services.
- Do not change field names used by Vue without updating DTOs and interfaces.
- Dates must be sent in a consistent, serializable format.
- The front-end must not calculate rules that belong to the back-end business logic.

## Code Quality

- Run `npm run format` before delivering.
- Run `npm run lint` before delivering.
- Run unit or integration tests when available.
- Code duplicated in three places must be extracted.
- Private functions must have names that explain the rule they encapsulate.
- Each change should be small, reviewable and tied to a domain need.

## Anti-patterns (Prohibited)

- Business logic in controllers.
- Entities used as input DTOs.
- Plain text passwords.
- Routes with verbal or improvised names.
- Unused imports.
- Modules created but not registered.
- Validations only on the front-end.
- Manually assembled error responses.
- Seeders used as the primary data source for the application.
