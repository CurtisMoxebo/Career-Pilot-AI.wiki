# Security, Privacy (Law 25), Testing & Development Roadmap

## 1. Security, Privacy & Responsible AI

### Application Security
- **Password & Session Security:** Modern password hashing (`IPasswordHasher` — Argon2/bcrypt), short-lived JWT access tokens, rotating HttpOnly/Secure refresh tokens, and pluggable OAuth 2.0 (`Google`, `GitHub`) with state/CSRF validation.
- **Authorization & Input Validation:** Strict server-side schema validation (Zod) on all payloads; mandatory `userId` ownership checks on every private repository query.
- **File Upload Safety:** Strict MIME-type and file-size validation, optional malware scanning hook, and private storage outside the public web root (`IFileStorage`).
- **Rate Limiting & Timeouts:** Rate limits on `/api/auth/*` and all AI endpoints; explicit provider timeouts and retry policies in `GeminiAIProvider`.
- **Secrets & Logging:** Database credentials, JWT secrets, OAuth client secrets, and Gemini API keys stored strictly in environment variables / secrets manager; `ILogger` automatically redacts secrets and PII.

### Responsible AI & Quebec Law 25 Compliance
- **No Fabrication Guarantee:** Prompts ground all resume tailoring and cover-letter drafts strictly in verified user experience; AI must never invent employers, titles, dates, or qualifications.
- **Human-in-the-Loop Review:** AI-generated drafts and edits are clearly labeled as drafts requiring explicit user approval before saving, exporting, or submitting.
- **Fairness:** Protected or sensitive personal characteristics are never used to score candidates or recommend jobs.
- **Quebec Law 25 Readiness:**
  - Clear privacy notices and versioned consent recording on account creation.
  - User-controlled **PII redaction toggle** to strip personal contact details before sending resume text to Google Gemini.
  - Disclosed third-party AI processing.
  - Self-service **Data Export** (`GET /api/account/export`) and **Permanent Account Deletion** (`DELETE /api/account` with cascading DB deletion + private file cleanup).

---

## 2. Testing Strategy (Vitest)

All automated tests run via **Vitest** with seeded test data, isolated external services, and **zero dependency on live Gemini API calls** during ordinary CI runs:

| Test Layer | Focus Areas |
| :--- | :--- |
| **Unit Tests** | `MatchScoringEngine` weighted calculations, input validation schemas, resume parsing transformations, locale/theme resolution, and application state transitions. |
| **Service Tests** | Resume analysis orchestration, hybrid job matching, cover letter versioning, interview session evaluation, and application workflows. |
| **API Tests** | Authentication & refresh rotation, OAuth callbacks, ownership/authorization guards, validation errors (i18n error codes), pagination, and rate limiting. |
| **Database Integration Tests** | Prisma queries, unique constraints, and cascade/set-null behavior against an isolated test MariaDB instance. |
| **AI Contract Tests** | Mocked `IAIProvider` testing valid structured JSON responses, malformed payloads, schema validation failures, timeouts, and retry/error handling. |
| **Frontend Tests** | Reusable UI components, form validation, i18n/theme providers, and core user flows with Vitest + DOM testing library. |

### Code Coverage Standard (`@vitest/coverage-v8`)
- **Unified Provider:** Both frontend (`jsdom`) and backend (`node`) use `@vitest/coverage-v8` with `text`, `html`, `lcov`, and `json-summary` reporters.
- **Enforced CI Thresholds (`vitest.config.ts`):**
  - `packages/shared`: **90%** lines/statements, **85%** branches
  - `apps/api` (Backend): **80%** lines/statements, **75%** branches
  - `apps/web` (Frontend): **75%–80%** lines/statements, **70%** branches
- **Exclusions:** Generated Prisma files (`prisma/generated/**`), type-only files (`**/*.d.ts`), barrel re-exports (`**/index.ts`), entry bootstraps (`src/main.tsx`, `src/server.ts`), test fixtures/mocks, and config files.
- **CI Reporting:** GitHub Actions runs `npm run test:coverage`, blocks merge if thresholds fail, posts a summary table in the Job Summary/PR, and uploads the `lcov`/HTML report as a CI artifact.

---

## 3. Deployment & DevOps (Windows Server 2022 Home Server + CI/CD)

- **Hosting Environment:** Hosted on a **local Windows Server 2022 home server** using **IIS** (`URL Rewrite` + `Application Request Routing`) as a reverse proxy:
  - `/` serves the compiled React + Tailwind SPA static build.
  - `/api/*` proxies to the local Node.js + Express + Prisma API (bound strictly to `localhost`, managed as a Windows Service / PM2 / Docker service).
  - **MariaDB** runs locally on the server (bound to `localhost`, never publicly exposed) with automated scheduled backups.
  - **Private Resume Storage** resides in a restricted NTFS folder outside the IIS web root.
- **CI/CD Pipeline (GitHub Actions):**
  - **CI (GitHub-hosted runner on every PR & push):** `npm ci` → lint & TypeScript type-check → Vitest unit, service, mocked AI contract, and frontend tests → Vitest DB/API integration tests (against an isolated test MariaDB service) → build production frontend & backend bundles.
  - **CD (Self-hosted GitHub Actions runner on Windows Server 2022 on merge to `main`):** Pulls verified build artifacts, runs `prisma migrate deploy`, updates the IIS frontend directory, restarts the Node.js API service, and runs a post-deploy health check—requiring **no open SSH/WinRM/RDP ports** on the home router.
- **Production Hardening Checklist:** HTTPS/TLS termination (`win-acme` / Let's Encrypt in IIS), Windows Defender Firewall rules (only port `443` exposed), scheduled MariaDB backups, daily JSON log rotation, health monitoring, and server-side environment secrets.

---

## 4. Phased Development Roadmap

### Phase 1 — MVP Foundation
- Scaffold monorepo (`packages/shared`, React/Tailwind frontend, Express/TypeScript API, Prisma + MariaDB).
- Set up core pluggable interfaces (`IAIProvider`, `IFileStorage`, `IResumeParser`, `IOAuthProvider`, `IEmailService`, `ITaskQueue`, `ILogger`), EN/FR i18n, and Light/Dark `Sapphire Obsidian` theme.
- Implement registration, login, Google/GitHub OAuth, password reset, profile, preferences, Law 25 privacy settings, and protected routes.
- Implement resume upload, private storage, text extraction, editable structured view, and basic Gemini diagnostic analysis.
- Build job search/filtering, full job detail, saved jobs, and initial hybrid explainable matching.
- Implement application tracking pipeline (Board/Table) and Onboarding + Active Dashboard.
- Add Vitest coverage, OpenAPI/Swagger docs, Docker setup, and GitHub Actions CI.

### Phase 2 — Application Assistance
- Add grounded **Resume Tailoring Review** (Current vs. Proposed diff with Accept/Reject).
- Add **Cover Letter Generator & Editor** (tone options, review banner, version history, export).
- Enhance explainable match breakdowns and configurable preference weights.
- Add **Application Detail** page with follow-up reminders, notes, attached documents, and activity timeline.

### Phase 3 — Interview Prep, Coaching & Polish
- Add **Interview Prep** (role-specific question generation, answer capture, 4-criteria structured feedback, past session history).
- Add **AI Career Coach** (multi-thread conversations, selectable profile/resume context, uncertainty disclaimers).
- Improve dashboard analytics trends, accessibility (WCAG AA), performance, and production observability.
