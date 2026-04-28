# Deliverable 2

This page summarizes the technical progress of FutStats for the second deliverable. The main goal is to stop depending on hard-coded data in the front-end and move the football domain data to a back-end built with Nest.js.

## 1. Front-end Vue.js connected to the Back-end

The front-end keeps the base built with Vue 3, TypeScript, Vite, Pinia, Vue Router, TailwindCSS, Chart.js and Leaflet. The key difference for this deliverable is that team, player, match and user data should no longer originate from seeders or LocalStorage as the primary source.

### Expected adjustments

- Remove seeders from the normal application flow.
- Keep Pinia only for UI state, session and temporary cache when necessary.
- Move read/write operations to services that consume the back-end API.
- Keep views and components as presentation layers: they must not know database details or internal authentication.
- Handle loading, error and empty-response states in tables, forms and detail views.
- Use typed DTOs to create and update teams, players and matches.
- Protect administrative routes using the real authentication state received from the back-end.

### Main domains

- Teams: general team information, season statistics and aggregated results.
- Players: personal data, position, number, associated team and performance.
- Matches: date, stadium, score, possession, shots, fouls and relation with home/away teams.
- Auth/Users: login, user role and access control.

## 2. Back-end Nest.js and database

The back-end is added to the repository as an independent folder called `backend/`. This project exposes a REST API so the front-end can query and modify FutStats information.

### Proposed modules

- `auth`: login, credential validation, token generation and route protection.
- `users`: user and role management.
- `teams`: teams CRUD and team statistics rules.
- `players`: players CRUD and validation of team association.
- `matches`: matches CRUD and validation of home/away teams.

### Back-end responsibilities

- Persist data in a real database.
- Validate inputs with DTOs and Nest.js pipes.
- Keep business logic in services.
- Return errors using framework-specific exceptions.
- Protect private endpoints with authentication guards.
- Separate sensitive configuration using environment variables.
- Define CORS explicitly to allow consumption from the front-end.

### Import format

The back-end must keep imports ordered and readable in all TypeScript files. The defined format for FutStats is:

```typescript
// 1. External imports
import { Controller, Get, Param } from '@nestjs/common';
import { ApiTags } from '@nestjs/swagger';

// 2. Internal imports
import type { TeamEntity } from './entities/team.entity';
import { TeamsService } from './teams.service';
```

Format rules:

- External dependencies come first.
- Then a blank line.
- After that the project's internal imports.
- Each block must be alphabetically ordered.
- Imports used only as types must be declared with `import type`.

### General flow

1. The user logs in from Vue.
2. The front-end sends credentials to the `auth` module.
3. Nest.js validates the user and responds with a token and public session data.
4. The front-end stores the token in a controlled way and attaches it to protected requests.
5. Front-end services query endpoints like `/api/teams`, `/api/players` and `/api/matches`.
6. The back-end validates permissions, executes business rules and persists changes to the database.

## Class Diagram

<img width="442" height="1060" alt="DiagramaFutbol drawio" src="https://github.com/user-attachments/assets/a74fe884-cd25-434c-afdf-922e0e654b7d" />

### Diagrama de clases (Mermaid)

```mermaid
classDiagram
	class TeamInterface {
		+number id
		+string imageUrl
		+string name
		+string country
		+string league
		+number foundedYear
		+number matchesPlayed
		+number wins
		+number draws
		+number losses
		+number goalsFor
		+number goalsAgainst
		+number points
	}

	class PlayerInterface {
		+number id
		+string imageUrl
		+string fullName
		+string position
		+string nationality
		+number shirtNumber
		+number matchesPlayed
		+number goals
		+number assists
		+number shots
		+number passes
		+number yellowCards
		+number redCards
		+number minutesPlayed
		+number teamId
	}

	class MatchInterface {
		+number id
		+Date date
		+string stadium
		+number homeScore
		+number awayScore
		+number possessionHome
		+number possessionAway
		+number shotsHome
		+number shotsAway
		+number foulsHome
		+number foulsAway
		+number homeTeamId
		+number awayTeamId
	}

	class UserInterface {
		+number id
		+string username
		+string email
		+string passwordHash
		+string role
		+Date createdAt
		+boolean isActive
	}

	class TeamService {
		+getAll() TeamInterface[]
		+getById(id) TeamInterface
		+create(dto) TeamInterface
		+update(id, dto) TeamInterface
		+delete(id) boolean
	}

	class PlayerService {
		+getAll() PlayerInterface[]
		+getById(id) PlayerInterface
		+getByTeam(teamId) PlayerInterface[]
		+getTopScorers(limit) PlayerInterface[]
		+create(dto) PlayerInterface
		+update(id, dto) PlayerInterface
		+delete(id) boolean
	}

	class MatchService {
		+getAll() MatchInterface[]
		+getById(id) MatchInterface
		+getByTeam(teamId) MatchInterface[]
		+create(dto) MatchInterface
		+update(id, dto) MatchInterface
		+delete(id) boolean
	}

	class CreateTeamDTO {
		<<DTO>>
		Omit~TeamInterface, id~
	}

	class UpdateTeamDTO {
		<<DTO>>
		Partial~Omit~TeamInterface, id~~
	}

	class CreatePlayerDTO {
		<<DTO>>
		Omit~PlayerInterface, id~
	}

	class UpdatePlayerDTO {
		<<DTO>>
		Partial~Omit~PlayerInterface, id~~
	}

	class CreateMatchDTO {
		<<DTO>>
		Omit~MatchInterface, id~
	}

	class UpdateMatchDTO {
		<<DTO>>
		Partial~Omit~MatchInterface, id~~
	}

	TeamInterface "1" --> "0..*" PlayerInterface : has many (teamId)
	TeamInterface "1" --> "0..*" MatchInterface : home team (homeTeamId)
	TeamInterface "1" --> "0..*" MatchInterface : away team (awayTeamId)

	TeamService ..> TeamInterface : operates on
	PlayerService ..> PlayerInterface : operates on
	MatchService ..> MatchInterface : operates on

	TeamService ..> CreateTeamDTO : uses
	TeamService ..> UpdateTeamDTO : uses
	PlayerService ..> CreatePlayerDTO : uses
	PlayerService ..> UpdatePlayerDTO : uses
	MatchService ..> CreateMatchDTO : uses
	MatchService ..> UpdateMatchDTO : uses
```

## Arquitectura: Diagramas

### 1 — Vista general

```mermaid
flowchart TD
	Browser["Browser / Client"]

	subgraph GCP ["GCP Instance · 34.132.46.53"]
		subgraph Frontend ["Docker container · Nginx :80"]
			Nginx["Nginx\nServe Vue 3 SPA\nSPA fallback routing"]
		end

		subgraph Backend ["Docker container · Node :3000"]
			API["NestJS API\nGlobal prefix /api\nCORS enabled"]
		end

		DB[("SQLite\nfutstats.sqlite\nTypeORM sync")]
	end

	Browser -- "HTTP :80\nGET static files" --> Nginx
	Browser -- "HTTP :3000/api\nAuthorization: Bearer JWT" --> API
	API -- "TypeORM\nCASCADE deletes" --> DB
	API -. "Bootstrap\nseedAdmin()" .-> DB
```

Main entities:
- **Team:** football club with season statistics
- **Player:** player associated to a team
- **Match:** game between two teams with detailed metrics
- **User:** system user with role (admin / user)

## Internal Review Criteria

Before delivering, the team must check:

- `npm run lint` and `npm run format` in `frontend/`.
- `npm run lint` and `npm run format` in `backend/`.
- Functional login with valid and invalid users.
- Protected routes inaccessible without a token.
- CRUD functionality for the main domains.
- Seeders and hard-coded data removed from the front-end production flow.
- Environment variables documented in `.env.example`.
- Wiki updated with the back-end style guide and rules.
