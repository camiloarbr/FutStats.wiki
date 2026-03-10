# Prettier and ESLint

Prettier and ESLint are code formatting and linting tools for the frontend. They keep the codebase consistent and help catch issues in TypeScript and Vue code.

## Why Use Them?

- **Prettier**: Automatically formats code (indentation, quotes, semicolons, etc.).
- **ESLint**: Detects errors, bad practices, and code quality issues.

## When and Where to Use Them?

- **Where**: In the `frontend/` directory (where `package.json` is located).
- **When**:
  - Before committing changes, to keep formatting consistent.
  - In CI pipelines (e.g., GitHub Actions), to enforce style and quality.
  - When working in a team, to unify code style.

## Installation

Dependencies are already in the project. To install them:
```bash
cd frontend
npm install
```

## Configuration

- **Prettier**: `.prettierrc.json` — semicolons, single quotes, print width 100.
- **ESLint**: `eslint.config.ts` — rules for Vue, TypeScript, and Prettier compatibility.

## Usage

### Format Code with Prettier
```bash
cd frontend
npm run format
```

Formats all files in `src/` according to Prettier configuration.

### Run ESLint
```bash
cd frontend
npm run lint
```

Runs ESLint (and Oxlint) with auto-fix where possible and uses cache for faster runs.

### Run ESLint Only (without Oxlint)
```bash
cd frontend
npm run lint:eslint
```