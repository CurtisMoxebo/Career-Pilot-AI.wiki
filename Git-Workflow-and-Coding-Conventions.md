# Git Workflow & Coding Conventions

This page establishes the repository workflow, commit discipline, and code-review standards for **CareerPilot AI**.

---

## 1. Branching Strategy

- **`main`:** Always deployable. Protected by GitHub Actions CI checks; merges to `main` trigger the automated Windows Server 2022 CD pipeline.
- **Short-lived feature/fix branches:** Branch off `main` using clear prefixes:
  - `feat/<module>-<short-desc>` (e.g., `feat/resumes-pdf-parser`)
  - `fix/<module>-<short-desc>` (e.g., `fix/auth-refresh-rotation`)
  - `chore/<short-desc>` (e.g., `chore/ci-mariadb-service`)
  - `docs/<short-desc>` (e.g., `docs/api-swagger-examples`)

---

## 2. Conventional Commits

Keep commits small, atomic, and one logical change at a time using **Conventional Commits**:

```text
<type>(<scope>): <concise imperative summary>
```

Common types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`, `ci`.

Examples:
- `feat(matches): implement deterministic 6-factor MatchScoringEngine`
- `feat(auth): add pluggable Google and GitHub OAuth providers`
- `test(ai): add mocked Gemini timeout and malformed JSON contract tests`
- `docs(wiki): add Windows Server 2022 deployment runbook`

---

## 3. Code Quality & Review Checklist

Before merging any change into `main`, verify:

1. **Zero Hardcoding:**
   - No magic strings, numeric limits, match weights, or route paths inline — import from `packages/shared` or `src/config/`.
   - No hardcoded hex colors in React components — use semantic **Sapphire Obsidian** Tailwind/CSS tokens so Light and Dark modes work automatically.
   - No hardcoded user-facing UI text — add keys to both `en` and `fr` translation dictionaries.
2. **Maximum Reusability:**
   - Reuse shared UI primitives (`Button`, `Card`, `Badge`, `Tabs`, `Modal`, form controls) and backend middleware/repository helpers instead of duplicating code.
3. **Pluggable Boundaries Respected:**
   - Application services depend only on interfaces (`IAIProvider`, `IFileStorage`, `IResumeParser`, `IJobSource`, `IOAuthProvider`, `IEmailService`, `ITaskQueue`, `IPasswordHasher`, `ILogger`), never concrete vendor SDKs directly.
4. **Security & Ownership:**
   - Every private DB query scopes by `userId`.
   - Every request body/query is validated with a shared Zod schema.
   - No secrets, tokens, or raw resume text logged via `ILogger`.
5. **Automated Tests, Code Coverage & CI Green:**
   - New business logic, state transitions, and API endpoints include Vitest coverage.
   - `npm run lint`, `npm run typecheck`, and `npm run test:coverage` pass cleanly and meet workspace coverage thresholds (`packages/shared` ≥ 90%, `apps/api` ≥ 80%, `apps/web` ≥ 75%).
