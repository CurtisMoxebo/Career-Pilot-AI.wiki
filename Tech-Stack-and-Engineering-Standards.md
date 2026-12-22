# Tech Stack & Engineering Standards

## 1. Core Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React + TypeScript | Component-based SPA organized by feature domain with strict type safety |
| **Styling** | Tailwind CSS | Responsive, token-driven UI styling with `class`-based Light/Dark modes |
| **Backend** | Node.js + Express + TypeScript | Modular monolith REST API, authentication, business logic, and integrations |
| **ORM** | Prisma | Declarative schema modeling, versioned migrations, and type-safe DB queries |
| **Database** | MariaDB | Relational storage for users, profiles, resumes, jobs, matches, applications, and logs/tasks |
| **AI Integration** | Google Gemini API (Hosted) | Resume analysis, explainable match rationale, tailoring suggestions, cover letters, interview feedback, and career coach |
| **Authentication** | JWT + Refresh Rotation + OAuth 2.0 | Email/password + pluggable **Google** and **GitHub** sign-in |
| **API Docs** | OpenAPI / Swagger | Machine-readable REST contract and interactive API explorer |
| **Testing** | Vitest | Unit, service, API, isolated test-MariaDB integration, mocked AI contract, and frontend DOM tests |
| **Delivery & Hosting** | GitHub Actions CI/CD + Windows Server 2022 + IIS | Automated CI checks & CD deployment via self-hosted runner to local Windows Server 2022 home server (IIS reverse proxy) |

> **Scope Note:** This version uses **Google Gemini** exclusively through its hosted API via a backend provider interface (`IAIProvider`). Local AI runtimes and dedicated vector database infrastructure are intentionally excluded from the MVP.

---

## 2. Cross-Cutting Engineering Standards

Every module across the monorepo adheres to five non-negotiable standards:

### 2.1 Maximum Reusability & Zero Hardcoding
- **Shared Workspace Package (`packages/shared`):** Houses static constants, enums (application stages, work modes, seniority levels, supported locales, themes), Zod validation schemas, DTO interfaces, i18n error codes, upload limits, pagination defaults, and pure helper functions shared by frontend and backend.
- **Env-Validated Config (`src/config/`):** All runtime parameters (DB URLs, JWT TTLs, Gemini model/timeout/retry settings, configurable match weights, active provider names, log levels) are parsed and validated at startup—no magic strings or hardcoded numbers in business logic.
- **Reusable UI Primitives:** Buttons, inputs, modals, cards, badges, tabs, data tables, and form hooks are built once as semantic design-system components.

### 2.2 Pluggable by Default (Dependency Inversion)
Every external or swappable concern is isolated behind a clean TypeScript interface and wired at composition root:

| Interface | Default MVP Adapter | Easy Future Swap |
| :--- | :--- | :--- |
| `IAIProvider` | `GeminiAIProvider` | OpenAI, Claude, or Mock (Vitest) |
| `IFileStorage` | `LocalPrivateFileStorage` | AWS S3, Google Cloud Storage, Azure Blob |
| `IResumeParser` (+ Registry) | PDF / DOCX / TXT parsers | OCR or cloud document parser |
| `IJobSource` (+ Registry) | Curated / Permitted Feed adapters | Additional authorized ATS / job APIs |
| `IJobSearchProvider` | `MariaDbJobSearchProvider` | MariaDB Native Vector / Qdrant / Pinecone |
| `IOAuthProvider` (+ Registry) | `GoogleOAuthProvider`, `GitHubOAuthProvider` | LinkedIn, Microsoft Entra ID |
| `IEmailService` | `SmtpEmailService` | SendGrid, Postmark, AWS SES, Console |
| `ITaskQueue` | `DatabaseTaskQueue` (MariaDB) | BullMQ + Redis |
| `IPasswordHasher` | `Argon2PasswordHasher` | Bcrypt / Scrypt |
| `ILogger` | `StructuredLogger` (Pino / Winston) | Datadog, CloudWatch, Seq, Rotating Files |

### 2.3 Internationalization (English & French)
- **Supported Locales:** `en` and `fr` (driven by a shared `SUPPORTED_LOCALES` constant so additional languages can be added without refactoring).
- **Resolution Order:** Persisted user preference (`User.preferredLocale`) → Browser language (`navigator.language` / `Accept-Language` header) → Fallback to **`en`** if the browser language is neither English nor French.
- **End-to-End Localization:** UI copy, language dropdown (with flags), API error codes, transactional emails (`IEmailService`), and AI outputs (`IAIProvider` receives active `locale`) all respect the user's selected language.

### 2.4 Light & Dark Theming
- **Supported Themes:** `system` (default), `light`, `dark`.
- **Resolution Order:** Persisted user preference (`User.preferredTheme`) → Browser/OS `prefers-color-scheme` media query.
- **Implementation:** Semantic CSS custom properties + Tailwind `class`-based dark mode aligned with the **Sapphire Obsidian** design tokens—zero hardcoded hex colors inside components.

### 2.5 Structured Backend Logging & Observability
- All HTTP requests receive a correlation `requestId` and log method, route, status code, duration, and user ID via `ILogger`.
- Strict automatic redaction prevents passwords, cookies, `Authorization` headers, tokens, API keys, and raw resume text from ever appearing in logs (supporting security & Law 25).
- Production on **Windows Server 2022** uses configurable log levels and daily rotating JSON log files with retention limits (swappable via `ILogger`).
