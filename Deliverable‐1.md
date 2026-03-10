# Deliverable #1 — Project Base
## Logo
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/7d19d890-32d5-43ff-b9fe-70f797bee5e6" />

## Verbal Model

FutStats is a football statistics dashboard that allows users to visualize
and manage information about teams, players, and matches. Admin users have
full CRUD access. Standard users can browse statistics, apply filters,
and view performance charts by team and player.

**Actors:**
- **Admin:** full management (CRUD) of teams, players, and matches.
- **User:** read-only access to statistics, filters, and charts.

**Value proposition:** centralize football statistics in a modern,
interactive interface with geographic stadium visualization powered by Leaflet.

## Class Diagram
<img width="442" height="1060" alt="DiagramaFutbol drawio" src="https://github.com/user-attachments/assets/a74fe884-cd25-434c-afdf-922e0e654b7d" />

Main entities:
- **Team:** football club with season statistics
- **Player:** player associated to a team
- **Match:** game between two teams with detailed metrics
- **User:** system user with role (admin / user)

## Architecture Diagram
<img width="1247" height="675" alt="image" src="https://github.com/user-attachments/assets/eb888100-19d6-4cba-a6ca-9ccee5d5c7fd" />
<img width="1738" height="1171" alt="image" src="https://github.com/user-attachments/assets/0fe4c39b-de7a-493b-b387-8cc6488d7fd6" />


**Frontend SPA layers:**
1. **Views** — pages mapped to routes
2. **Components** — reusable UI (tables, charts, filters)
3. **Stores (Pinia)** — global state per domain
4. **Services** — business logic and data access
5. **Utils** — side-effect-free helpers
6. **LocalStorage** — temporary persistence (database mock)