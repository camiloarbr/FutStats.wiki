# FutStats Frontend - Programming Rules

## 🌐 Global
- Every file must include on line 1: `// @author: [Name] | FutStats`
- Implicit and explicit `any` are strictly forbidden
- Only Composition API using `<script setup lang="ts">`
- Apply **DRY**: if a block repeats twice, extract it into a component,
  composable, or utility
- Apply **ETC**: write code that is easy to change — avoid hard coupling

---

## 🛤️ Routes
- Every route must point to a View — never to a reusable component
- Always use named routes, referenced via `{ name: 'teams.index' }`
- Use dot notation for nested route names: `teams.index`, `teams.show`,
  `teams.create`, `teams.edit`
- Use RESTful paths: `/teams`, `/teams/:id`, `/teams/:id/edit`
- Navigation guards must be defined in the router file, not inside Views
- Every route must define `meta.title` and `meta.requiresAuth`

---

## 🖼️ Views
- Name: PascalCase + `View` suffix → `TeamsView.vue`, `PlayerDetailView.vue`
- One View per route, no exceptions
- No business logic inside Views
- Views only compose layout and delegate to stores or services
- All Views must be SFC with `<script setup lang="ts">`
- Organized in feature subfolders: `views/teams/`, `views/players/`,
  `views/matches/`

---

## 🧩 Components
- Name: PascalCase multi-word → `StatCard.vue`, `DataTable.vue`,
  `SelectFilter.vue`
- Single responsibility — one component, one purpose
- Props typed with `defineProps<{ ... }>()`
- Emits typed with `defineEmits<{ ... }>()`
- No business logic in the template
- Complex expressions must be extracted to computed properties or methods

---

## 🗄️ Stores (Pinia)
- One store per domain: `useTeamsStore`, `usePlayersStore`,
  `useMatchesStore`, `useAuthStore`
- Always use setup syntax — never Options API style
- Full typing of state, getters, and actions
- No direct state mutations from components when logic is involved
- Return only what needs to be publicly exposed

---

## 📑 Interfaces
- One file per interface: `TeamInterface.ts`, `PlayerInterface.ts`
- Mandatory `Interface` suffix
- Location: `src/interfaces/`
- All dates typed as `Date`
- Relations represented by ID, never by nested objects

---

## 📦 DTOs
- Only for create and update operations
- Never include `id` or auto-generated fields
- Always derived using `Omit<Interface, 'id'>` — never written from scratch

---

## 🔌 Services
- One class per domain: `TeamService.ts`, `PlayerService.ts`
- Static methods only — never instantiated
- Read methods return typed values directly from the store
- Create methods receive a DTO and assign `id` and auto-generated fields
- All store interactions happen inside the service,
  never in views or components

---

## 🛠️ Utils
- Classes with static methods only
- No side effects, no store access, no business logic
- One file per concern: `Formatters.ts`, `LocalStorageUtils.ts`
- Always called statically: `Formatters.formatDate(date)`

---

## 💾 LocalStorage
- All read/write interactions must go through `LocalStorageUtils`
- Seed fictional data on first load using a boolean flag stored under
  `VITE_STORAGE_KEY + '_seeded'`
- Always reference the storage key via `import.meta.env.VITE_STORAGE_KEY`
- Never access `localStorage` directly from a View, Component, or Store