# Style Guide

## Configured Tools
- **ESLint** — static code analysis
- **Prettier** — automatic formatting

## How to Use the Linter

Run these commands before every commit:
```bash
npm run format   # Formats all of src/ with Prettier
npm run lint     # Detects and fixes errors with ESLint
```

If ESLint reports errors that cannot be auto-fixed,
they must be resolved manually before pushing.

## Prettier Rules (.prettierrc)
| Rule | Value |
|---|---|
| Semicolons | false |
| Single quotes | true |
| Print width | 100 |
| Tab width | 2 spaces |
| Trailing comma | es5 |

## Key ESLint Rules
| Rule | Level |
|---|---|
| `no-explicit-any` | error |
| `explicit-function-return-type` | warn |
| `multi-word-component-names` | error |
| `vue/vue3-recommended` | error |

## Naming Conventions
| Element | Convention | Example |
|---|---|---|
| Components | PascalCase multi-word | `StatCard.vue` |
| Views | PascalCase + View suffix | `TeamsView.vue` |
| Stores | camelCase + use prefix | `useTeamsStore` |
| Interfaces | PascalCase + Interface suffix | `TeamInterface` |
| Services | PascalCase + Service suffix | `TeamService` |
| Utils | PascalCase | `Formatters` |
| Variables / functions | camelCase | `matchesPlayed` |

## Import Order (mandatory)
```typescript
// 1. External packages
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

// 2. Internal using @/ alias
import { useTeamsStore } from '@/stores/useTeamsStore'
import type { TeamInterface } from '@/interfaces/TeamInterface'
```

## Environment Variables
- Defined in `.env`
- Documented in `.env.example`
- Mandatory prefix: `VITE_`
- Never commit `.env` (included in `.gitignore`)