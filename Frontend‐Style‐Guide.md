# 🎨 Prettier and ESLint

> Code formatting and linting tools that keep the codebase consistent
> and help catch issues in TypeScript and Vue files.

---

## 🤔 Why Use Them?

| Tool | Purpose |
|---|---|
| **Prettier** | Automatically formats code — indentation, quotes, semicolons, etc. |
| **ESLint** | Detects errors, bad practices, and code quality issues |

---

## 📍 When and Where?

**Where:** Inside the `frontend/` directory (where `package.json` is located).

**When:**
- ✅ Before every commit — keeps formatting consistent
- ✅ In CI pipelines (e.g., GitHub Actions) — enforces style and quality
- ✅ When working in a team — unifies code style across all members

---

## 📦 Installation

Dependencies are already in the project. Just run:
```bash
cd frontend
npm install
```

---

## ⚙️ Configuration

| File | Tool | Settings |
|---|---|---|
| `.prettierrc.json` | Prettier | Semicolons, single quotes, print width 100 |
| `eslint.config.ts` | ESLint | Rules for Vue, TypeScript, and Prettier compatibility |

---

## 🚀 Usage

### Format with Prettier
```bash
cd frontend
npm run format
```
Formats all files in `src/` according to Prettier configuration.

### Run ESLint + Oxlint
```bash
cd frontend
npm run lint
```
Runs ESLint and Oxlint with auto-fix where possible. Uses cache for faster runs.

### Run ESLint Only
```bash
cd frontend
npm run lint:eslint
```
Runs only ESLint without Oxlint.