# Backend Style Guide

This guide defines how the back-end code of FutStats should be written. The intention is that all Nest.js modules look like they were built by the same team, even if each member works on a different part.

## Formatting and Quality Tools

The back-end must use Prettier and ESLint as mandatory style controls.

### Prettier

Prettier handles automatic code formatting. It doesn't decide architecture, but it prevents discussions about spaces, line breaks, quotes or semicolons.

Recommended usage:

```bash
cd backend
npm run format
```

### ESLint

ESLint checks TypeScript issues, imports, unused code and practices that can produce errors in Nest.js.

Recommended usage:

```bash
cd backend
npm run lint
```

## When to Run Them

- Before pushing changes to the repository.
- Before opening a pull request or delivering a release.
- After creating or modifying modules, services, controllers, DTOs or entities.
- Before merging changes from multiple team members.

## Working Directory

All back-end commands must be executed from the folder:

```bash
backend/
```

The back-end must not depend on internal files from the front-end. Communication between both projects happens via HTTP and API contracts.

## Code Conventions

### TypeScript

- Every public method must declare parameter and return types.
- `any` is not allowed.
- Use `unknown` when a type is not yet validated.
- Prefer clear types, DTOs and interfaces over generic objects.
- Avoid overly long functions; if validation repeats, move it to a private service method.

### Naming

- Modules: plural by domain, e.g. `teams`, `players`, `matches`.
- Entities: singular with `Entity` suffix, e.g. `TeamEntity`.
- DTOs: action + domain + `Dto`, e.g. `CreatePlayerDto`.
- Services: domain + `Service`, e.g. `MatchesService`.
- Controllers: domain + `Controller`, e.g. `TeamsController`.
- Guards and strategies: responsibility + type, e.g. `JwtAuthGuard`.

### Imports

Each file with imports must separate blocks with comments and a blank line so the code breathes. This format is mandatory in controllers, services, modules, DTOs, entities, guards, strategies and config files.

Mandatory format:

1. External imports.
2. Internal absolute or relative imports of the module.
3. Type imports, when applicable.

Rules:

- Use the comment `// 1. External imports` before external dependencies.
- Leave a blank line between external imports and the next comment.
- Use the comment `// 2. Internal imports` before project imports.
- Alphabetically order imports within each block.
- Keep type-only imports with `import type` when used only as types.
- Remove unused imports before delivering.

Example:

```typescript
// 1. External imports
import { Body, Controller, Get, Param, Post } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';

// 2. Internal imports
import { CreateTeamDto } from './dto/create-team.dto';
import type { TeamEntity } from './entities/team.entity';
import { TeamsService } from './teams.service';
```

## Layer Styles

### Controllers

Controllers only receive the request, extract parameters and delegate to the service.

Correct:

```typescript
@Get(':id')
findOne(@Param('id') id: string): Promise<TeamEntity> {
  return this.teamsService.findOne(Number(id));
}
```

Avoid:

- Querying repositories directly.
- Performing complex statistics calculations.
- Assembling manual error responses.
- Duplicating validations that belong to the service.

### Services

Services contain FutStats domain logic.

Responsibilities:

- Validate existence of teams, players and matches.
- Coordinate repositories or persistence models.
- Apply business rules.
- Throw Nest.js exceptions when a rule fails.
- Encapsulate repeated operations in private methods.

### DTOs

DTOs represent input contracts.

Rules:

- Do not use entities as request bodies.
- Validate fields with `class-validator`.
- Separate create and update DTOs.
- Do not include database-generated fields like `id`, `createdAt` or `updatedAt`.

### Entities

Entities represent the database.

Rules:

- Define relationships explicitly.
- Use domain-consistent names: `homeTeam`, `awayTeam`, `team`, `players`.
- Avoid embedding business calculations inside the entity.
- Keep audit dates when the project allows it.

## Environment Variables

Configuration must live in `.env`, with a minimal example in `.env.example`.

Recommended variables:

```env
PORT=3000
API_PREFIX=api
CORS_ORIGIN=http://localhost:5173
JWT_SECRET=change-me
JWT_EXPIRES_IN=1d
DATABASE_URL=file:./futstats.db
```

Never hardcode secrets, production database paths or credentials.

## Quality Checklist

Before delivering back-end code:

```bash
cd backend
npm run format
npm run lint
npm run test
```

If any validation fails, fix it before pushing. The project rule is simple: code that doesn't pass local checks is not ready for review.
