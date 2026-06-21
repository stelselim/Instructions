# AI Agent Instructions — General Template

> Drop this file into any repository as `CLAUDE.md`, `AGENTS.md`, or `.github/copilot-instructions.md`.
> Customise the project-specific sections (marked with `<!-- CUSTOMISE -->`) and delete this banner.

---

## Principles

- **Minimal changes**: Solve the problem with the smallest diff that is correct and maintainable.
- **Link, don't duplicate**: Reference existing docs (README, wiki, ADRs) instead of restating them.
- **Prefer local scripts**: Use the scripts defined in `package.json` (or the project's equivalent task runner). Do not assume global tools are installed unless the project explicitly requires them.
- **Preserve intent**: Keep all existing comments, docstrings, and documentation that are unrelated to your changes.

---

## Agent Workflow Rules

### 1. New Features → Unit Tests

Whenever you add a new feature or modify existing behaviour:

- **Write unit tests** covering the new/changed code in the appropriate test directory.
- If the project has multiple layers (backend + frontend, library + CLI, etc.), write tests for **each affected layer**.
- Tests must be **self-contained and safe to run offline** — mock external services, databases, and network calls.
- Run the full test suite before considering the task complete.

### 2. Documentation Stays in Sync

Whenever you introduce a new feature, change a workflow, add/remove a dependency, or modify any configuration:

- Update **all** agent instruction files in the repo (`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, etc.) to reflect the change.
- Update `README.md` if the change is user-facing, affects setup steps, or changes the project's public API.
- If the project has an `ARCHITECTURE.md`, `CHANGELOG.md`, or ADRs, update them too where appropriate.

### 3. Human Approval Gates

**Always request human approval** before:

- Changing credentials, secrets, API keys, or authentication configuration.
- Modifying scheduled jobs, cron expressions, or background task timing.
- Deploying to production or staging environments.
- Making breaking changes to public APIs or database schemas.
- Altering CI/CD pipeline configuration.

### 4. Never Edit Build Artifacts

- Never manually edit compiled/generated output directories (e.g. `dist/`, `build/`, `lib/`, `.next/`, `out/`).
- Always edit the **source files** and let the build system regenerate output.

### 5. Never Hardcode Secrets

- Use `.env` files, secret managers, or platform-specific secret storage (e.g. GitHub Secrets, Firebase Secrets, AWS SSM).
- Never commit secrets, API keys, passwords, or tokens to source control.
- If an `.env.example` exists, keep it updated with new environment variable names (without values).

---

## Testing Best Practices

### Before Writing Code

- Read existing tests to understand the project's testing patterns, mocking strategies, and assertion style.
- Follow the same patterns — do not introduce new test frameworks or assertion libraries without discussion.

### When Writing Tests

- **Naming**: Test file names should mirror the source file (e.g. `userService.ts` → `userService.test.ts`).
- **Structure**: Use descriptive `describe` / `it` blocks that read like specifications.
- **Coverage**: Test happy paths, edge cases, error handling, and boundary conditions.
- **Isolation**: Each test should be independent — no shared mutable state between tests.
- **Mocking**: Mock external dependencies (databases, APIs, file system) at the boundary, not deep inside the code.

### After Writing Code

- Run the full test suite: confirm no regressions.
- If the project uses TypeScript, run the type checker (`tsc --noEmit` or equivalent) to ensure type safety.
- If linting is configured, run the linter and fix any violations.

---

## Coding Conventions

### General

- Follow the project's existing code style — indentation, naming conventions, file organisation.
- If a formatter (Prettier, Black, gofmt, etc.) is configured, run it before committing.
- If a linter (ESLint, Pylint, Clippy, etc.) is configured, ensure zero warnings on changed files.

### TypeScript / JavaScript

- Use strict mode (`"strict": true` in `tsconfig.json`) where possible.
- Prefer `const` over `let`; never use `var`.
- Use explicit return types on exported functions.
- Validate external data (API responses, Firestore reads, user input) with runtime type guards or validators.

### Git Hygiene

- Write clear, conventional commit messages (e.g. `feat:`, `fix:`, `docs:`, `test:`, `refactor:`).
- Keep commits atomic — one logical change per commit.
- Do not commit generated files, build artifacts, or OS-specific files (`.DS_Store`, `Thumbs.db`).

---

## Security Practices

- **Validate all input**: Never trust data from users, APIs, or external services without validation.
- **Principle of least privilege**: Request only the permissions and scopes that are needed.
- **Dependency management**: Prefer well-maintained, battle-tested libraries over writing your own implementation — don't reinvent the wheel. However, keep the dependency tree lean: avoid adding a package for something achievable in a few lines of code. Every dependency is a maintenance burden, so weigh the value it provides against the cost of one more entry in your lock file. Note any new dependencies in your summary and justify why they were added.
- **Sensitive data**: Never log secrets, tokens, passwords, or PII. Redact sensitive fields in error messages.

---

## Architecture & Design

- **Separation of concerns**: Keep business logic, data access, and presentation in distinct layers/modules.
- **DRY within reason**: Extract shared logic into utilities, but don't over-abstract. Prefer clarity over cleverness.
- **Configuration over code**: All runtime configuration, text content, prompts, labels, error messages, magic numbers, and thresholds **must** live in dedicated config or resource files (e.g. JSON, YAML, `.txt`, `.env`) — never inline in source code. Business logic should read from these files, not contain the values itself. This keeps the codebase clean, makes changes possible without touching code, and prevents duplication.
- **Backward compatibility**: When changing APIs, database schemas, or configuration formats, consider migration paths and deprecation strategies.

---

## Project Setup Checklist <!-- CUSTOMISE -->

> Fill in these sections with your project-specific details.

### Tech Stack

| Layer | Technology |
|---|---|
| Language | <!-- e.g. TypeScript, Python, Go --> |
| Runtime | <!-- e.g. Node 22, Python 3.12 --> |
| Framework | <!-- e.g. React 18, FastAPI, Gin --> |
| Database | <!-- e.g. Firestore, PostgreSQL --> |
| Testing | <!-- e.g. Jest, Pytest, Go test --> |
| CI/CD | <!-- e.g. GitHub Actions, GitLab CI --> |

### Essential Commands

| Task | Command |
|---|---|
| Install dependencies | <!-- e.g. npm install, pip install -r requirements.txt --> |
| Build | <!-- e.g. npm run build --> |
| Run tests | <!-- e.g. npm test --> |
| Run linter | <!-- e.g. npm run lint --> |
| Start dev server | <!-- e.g. npm run dev --> |
| Deploy | <!-- e.g. npm run deploy --> |

### Repository Structure

```
<!-- Map your key directories here -->
src/          — Application source code
tests/        — Test files
config/       — Configuration files
docs/         — Documentation
```

### Environment Variables

<!-- List required env vars (without values) and where to find examples -->

```
# Copy from .env.example
VAR_NAME — Description
```

---

## Key Source Files <!-- CUSTOMISE -->

<!-- Map the most important files so the agent knows where to look first -->

| Concern | File |
|---|---|
| Entry point | <!-- e.g. src/index.ts --> |
| Configuration | <!-- e.g. config/app.json --> |
| Types / Interfaces | <!-- e.g. src/types.ts --> |
| Database layer | <!-- e.g. src/db.ts --> |
| Auth | <!-- e.g. src/auth.ts --> |

---

## Pitfalls & Gotchas <!-- CUSTOMISE -->

<!-- Document non-obvious behaviour, footguns, or things that have bitten you before -->

- <!-- e.g. "Cron expressions are baked at deploy time — editing config requires redeployment" -->
- <!-- e.g. "normaliseId is implemented in two places — keep them in sync" -->

---

## Docs & Links <!-- CUSTOMISE -->

- [README.md](README.md)
- [package.json](package.json)
<!-- Add links to ADRs, wiki, API docs, etc. -->
