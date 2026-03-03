# Programming Rules

## Global Rules
- Every file must have on line 1: `// @author: [Name] | FutStats`
- Implicit and explicit `any` are strictly forbidden
- Only Composition API using `<script setup lang="ts">`
- Apply DRY: if a block repeats twice, extract it
- Apply ETC: write code that is easy to change

## Routes
- Every route must point to a View, never to a reusable component
- Always use named routes
- Dot notation for nested routes: `teams.detail`
- RESTful route structure: `/teams`, `/teams/:id`, `/teams/:id/edit`
- Navigation guards defined in the router, not inside Views
- Every route must define `meta.title` and `meta.requiresAuth`

## Views
- Name: PascalCase + `View` suffix → `TeamsView.vue`
- One View per route
- No business logic inside Views
- Views only compose layout and delegate to stores/services
- All Views must be SFC with `<script setup lang="ts">`

## Components
- Name: PascalCase multi-word → `StatCard.vue`, `DataTable.vue`
- Single responsibility
- Props typed with `defineProps<{ ... }>()`
- Emits typed with `defineEmits<{ ... }>()`
- No business logic in the template
- Organized by feature when applicable

## Stores (Pinia)
- One store per domain: `useTeamsStore`, `usePlayersStore`
- Always use setup syntax (not Options)
- Full typing of state, getters, and actions
- No direct mutations from components when logic is involved

## Interfaces
- One file per interface: `TeamInterface.ts`
- Mandatory `Interface` suffix
- Location: `src/interfaces/`
- Dates typed as `Date`
- Relationships represented by ID, not nested objects

## Services
- One class per domain: `TeamService.ts`
- Static methods only
- Never instantiated
- Interact with stores and LocalStorage
- Service generates `id` and automatic fields like `createdAt`
- `create` methods receive a DTO

## Utils
- Classes with static methods only
- No side effects
- No store access
- No business logic
- Usage: `Formatters.formatDate(date)`, `Formatters.formatScore(h, a)`

## LocalStorage
- All interactions go through `LocalStorageUtils`
- Seed fictional data on first load (check with a flag)
- Global key: `import.meta.env.VITE_STORAGE_KEY`