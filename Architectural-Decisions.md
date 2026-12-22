# Architectural Decision Records (ADRs)

This page documents the key architectural decisions shaping **CareerPilot AI**, along with their rationale and trade-offs.

---

### ADR-01: Modular Monolith Backend (Node.js + Express + TypeScript)
- **Decision:** Build a single deployable Express REST API organized by feature modules (`auth`, `users`, `resumes`, `jobs`, `matches`, `applications`, `interviews`, `career-coach`) with strict internal layering (`Routes/Controllers` → `Services` → `Repositories` → `Integrations`).
- **Rationale:** Keeps local development, debugging, transactions, and deployment manageable for a portfolio/MVP build while maintaining clean module boundaries that can later be extracted into services if scale requires it.

### ADR-02: Shared Package (`packages/shared`) & Zero Hardcoding
- **Decision:** Place all shared constants, enums, Zod schemas, DTO types, i18n error codes, upload limits, pagination defaults, and pure helper functions in a shared workspace package, paired with env-validated server config (`src/config/`).
- **Rationale:** Eliminates magic strings/numbers, prevents frontend/backend type drift, and maximizes code reuse.

### ADR-03: Pluggable Provider & Registry Pattern (Dependency Inversion)
- **Decision:** Isolate every external or swappable concern behind TypeScript interfaces and registries (`IAIProvider`, `IFileStorage`, `IResumeParser`, `IJobSource`, `IJobSearchProvider`, `IOAuthProvider`, `IEmailService`, `ITaskQueue`, `IPasswordHasher`, `ILogger`), wired via configuration at startup.
- **Rationale:** Allows swapping providers without touching business logic and enables fast, deterministic mocking in Vitest.

### ADR-04: Hosted AI via Google Gemini API (No Local LLM, No Vector DB for MVP)
- **Decision:** Route all AI tasks through `IAIProvider` → `GeminiAIProvider` on the backend with schema-validated structured outputs, timeouts, retries, and server-only credentials. Exclude local AI runtimes and separate vector database infrastructure for MVP.
- **Rationale:** Avoids GPU/infrastructure complexity and cross-store synchronization overhead. Job retrieval sits behind `IJobSearchProvider` so semantic vector search (e.g., MariaDB 11.7+ native `VECTOR` or Qdrant) can be plugged in later if catalog size grows to tens of thousands of jobs.

### ADR-05: Hybrid Explainable Job Matching
- **Decision:** Calculate measurable match signals deterministically in `MatchScoringEngine` (configurable starting weights: Technical Skills 35%, Relevant Experience 25%, Role Responsibilities 15%, Education/Qualifications 10%, Location/Preferences 10%, Seniority 5%) and use Gemini strictly for semantic interpretation and human-readable explanations.
- **Rationale:** Prevents opaque black-box scoring, ensures repeatability across tests, and makes weights transparent and configurable.

### ADR-06: Relational Persistence with MariaDB + Prisma
- **Decision:** Model all domain entities relationally in MariaDB via Prisma schema & migrations, with foreign keys, unique constraints, indexes, timestamps, explicit `CASCADE` / `SET NULL` rules, and mandatory `userId` ownership scoping in every private repository query.
- **Rationale:** Enforces strict relational integrity, clear multi-user data isolation, and clean cascading deletion for Quebec Law 25 compliance.

### ADR-07: Feature-Based React + TypeScript + Tailwind CSS SPA
- **Decision:** Organize the frontend by feature domain rather than file type alone, backed by a reusable UI design system (`Sapphire Obsidian`), typed API client, and top-level `AuthProvider`, `I18nProvider`, and `ThemeProvider`.
- **Rationale:** Scales cleanly across 16 screen families (desktop & mobile) without duplicating layout, form, or API code.

### ADR-08: Hybrid Auth — Email/Password + Pluggable Google & GitHub OAuth 2.0
- **Decision:** Support email/password authentication (using `IPasswordHasher`, short-lived JWT access tokens, and rotating HttpOnly/Secure refresh tokens) alongside pluggable `GoogleOAuthProvider` and `GitHubOAuthProvider` via `OAuthProviderRegistry`, persisted in `OAuthAccount` (with nullable `User.passwordHash`).
- **Rationale:** Gives users low-friction sign-in while keeping session issuance, rate limiting, and token rotation unified in `AuthService`.

### ADR-09: Private File Storage Outside Public Web Root
- **Decision:** Validate uploaded resume MIME types and file sizes on the server, persist files via `IFileStorage` outside the public web root (`LocalPrivateFileStorage` by default, swappable to S3/GCS), and serve downloads only through authenticated ownership-checked endpoints.
- **Rationale:** Prevents unauthorized direct URL access to sensitive personal resumes.

### ADR-10: Human-in-the-Loop & Responsible AI (Quebec Law 25 Ready)
- **Decision:** Separate factual extraction from AI recommendations, forbid fact fabrication in prompts, require explicit user review/approval on tailored edits and cover letters, strip unnecessary PII before AI calls when enabled, exclude protected attributes from ranking, and provide Law 25 privacy notices, consent logs, data export, and permanent deletion.
- **Rationale:** Keeps users in control of submitted career content and aligns with Quebec Law 25 privacy obligations.

### ADR-11: Database-Backed Async Tasks (Swappable to BullMQ + Redis)
- **Decision:** Run long-running tasks (resume extraction/analysis, scheduled job imports, follow-up reminders) through `ITaskQueue` backed by MariaDB for MVP, with status polling exposed to the frontend.
- **Rationale:** Avoids requiring Redis on day one while providing a zero-rewrite upgrade path to BullMQ + Redis as async load grows.

### ADR-12: Multi-Language Support (EN / FR) with Browser Detection
- **Decision:** Support English (`en`) and French (`fr`) driven by shared `SUPPORTED_LOCALES`; resolve locale from `User.preferredLocale` → browser language → `en` fallback; return i18n error codes from the API; pass active `locale` to `IAIProvider` and `IEmailService`.
- **Rationale:** Provides a cohesive bilingual experience for Quebec and North American job seekers across UI, errors, emails, and AI outputs.

### ADR-13: Semantic Light & Dark Theming with Browser Default
- **Decision:** Implement `Sapphire Obsidian` semantic CSS variables and Tailwind `class`-based dark mode, defaulting to browser/OS `prefers-color-scheme` and persisting explicit overrides in `User.preferredTheme` (`SYSTEM`, `LIGHT`, `DARK`).
- **Rationale:** Respects user OS preferences automatically and keeps component styling token-driven.

### ADR-14: Structured Backend Logging with PII Redaction
- **Decision:** Route all HTTP request, error, AI latency/retry, and task logs through a pluggable `ILogger` (structured JSON) with automatic secret/PII redaction and production log rotation.
- **Rationale:** Enables reliable debugging and auditability without leaking sensitive user data or API credentials.

### ADR-15: Repeatable Vitest Suite & Windows Server 2022 Home Server CI/CD
- **Decision:** Standardize on Vitest across unit, service, API, isolated test-MariaDB integration, mocked AI contract, and frontend tests; automate lint/type-check/test/build in GitHub Actions and deploy via a **self-hosted GitHub Actions runner** to the local **Windows Server 2022 home server** behind an **IIS reverse proxy** (with Docker available for local/CI parity).
- **Rationale:** Guarantees deterministic, zero-cost CI runs without depending on live Gemini API calls, while enabling fully automated deployments to the local Windows Server 2022 home server without exposing SSH/RDP ports to the public internet.
