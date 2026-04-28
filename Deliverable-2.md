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

### 2 — Arquitectura Front-end

```mermaid
flowchart TD
	Browser["Browser"]

	subgraph SPA ["Vue 3 SPA · Nginx :80"]

		subgraph Boot ["Bootstrap · main.ts"]
			B1["1. Restore session\nAuthStorage → useAuthStore"]
			B2["2. FutStatsDataService\nloadAll teams · players · matches"]
			B3["3. Mount app"]
			B1 --> B2 --> B3
		end

		subgraph Routing ["Vue Router 4"]
			R1["Navigation guard\nrequiresAuth → redirect /login\nadminOnly → redirect /home"]
		end

		subgraph Views ["Views"]
			V1["TeamsView · TeamDetailView"]
			V2["PlayersView · PlayerDetailView"]
			V3["MatchesView · MatchDetailView"]
			V4["AdminToolsView\nTeamsAdminView\nPlayersAdminView\nMatchesAdminView"]
			V5["LoginView · HomeView"]
		end

		subgraph Components ["Components"]
			C1["BarChart · LineChart\nDoughnutChart · RadarChart"]
			C2["DataTable · SelectFilter"]
			C3["StatCard · LeafletMap\nAppHeader · AppSidebar"]
		end

		subgraph Stores ["Pinia Stores"]
			S1["useTeamsStore\nteams: TeamInterface[]"]
			S2["usePlayersStore\nplayers: PlayerInterface[]"]
			S3["useMatchesStore\nmatches: MatchInterface[]"]
			S4["useAuthStore\naccessToken · currentUser\nisAuthenticated"]
		end

		subgraph Services ["Services"]
			SV1["TeamService\nPlayerService\nMatchService"]
			SV2["AuthService\nlogin · register"]
			SV3["ApiClient (Axios)\nbase: VITE_API_BASE_URL\ninterceptor: Bearer token"]
		end

		subgraph Utils ["Utils"]
			U1["Formatters\nformatMatchDate · formatScore\nbuildInitials · resolveInitialsClass"]
			U2["LocalStorageUtils\nsavePiniaState · loadPiniaState"]
			U3["AuthStorage\nfutstats_access_token\nfutstats_current_user"]
		end
	end

	API["NestJS API · :3000/api"]

	Browser --> Boot --> Routing --> Views
	Views --> Components
	Views --> Stores --> Services
	Services --> Utils
	SV3 -- "Bearer JWT" --> API
```

### 3 — Arquitectura Back-end

```mermaid
flowchart TD
	Client["Vue 3 SPA\nAxios · Authorization: Bearer JWT"]

	subgraph API ["NestJS API · port 3000 · prefix /api"]

		subgraph Guards ["Guards"]
			G1["JwtAuthGuard\nverify Bearer token\n401 if missing or invalid"]
			G2["RolesGuard\ncheck ROLES metadata\n403 if role mismatch"]
		end

		subgraph Public ["Public endpoints"]
			P1["POST /api/auth/login"]
			P2["POST /api/auth/register"]
			P3["GET /api/teams · /api/teams/:id"]
			P4["GET /api/players · /api/players/:id"]
			P5["GET /api/matches · /api/matches/:id"]
		end

		subgraph Protected ["Protected · role: admin"]
			A1["POST · PATCH · DELETE /api/teams"]
			A2["POST · PATCH · DELETE /api/players"]
			A3["POST · PATCH · DELETE /api/matches"]
		end

		subgraph Services ["Services"]
			SV1["AuthService\nlogin · register · buildAuthResponse\nbcrypt compare · JWT signAsync"]
			SV2["UsersService\ncreate · findByEmail · findById\ntoPublicUser"]
			SV3["TeamsService\nfindAll · findOne · create\nupdate · remove"]
			SV4["PlayersService\nfindAll · findOne · create\nupdate · remove"]
			SV5["MatchesService\nfindAll · findOne · create\nupdate · remove · validateTeams"]
		end

		subgraph Entities ["TypeORM Entities"]
			E1["UserEntity · users\nid · username · email(unique)\npasswordHash · role · createdAt · isActive"]
			E2["TeamEntity · teams\nid · name · country · league\nstats · OneToMany players/matches"]
			E3["PlayerEntity · players\nid · fullName · position\nstats · ManyToOne team CASCADE"]
			E4["MatchEntity · matches\nid · date · stadium · scores\nManyToOne homeTeam/awayTeam CASCADE"]
		end

		subgraph Bootstrap ["Bootstrap"]
			BS["seedAdmin()\nadmin@futstats.com\nadmin123"]
		end
	end

	DB[("SQLite\nfutstats.sqlite\nTYPEORM_SYNCHRONIZE")]

	Client --> Guards
	Guards --> Public & Protected
	P1 & P2 --> SV1 --> SV2
	P3 & A1 --> SV3
	P4 & A2 --> SV4
	P5 & A3 --> SV5
	SV1 & SV2 --> E1
	SV3 --> E2
	SV4 --> E3
	SV5 --> E4
	E1 & E2 & E3 & E4 --> DB
	Bootstrap --> E1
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
