# REST API & Database Specification

## 1. REST API Conventions

- **Base Path:** `/api`
- **Documentation:** Auto-generated **OpenAPI 3.0 / Swagger** specification served at `/api/docs` (in non-production or protected environments).
- **Consistent Response Envelopes:**
  ```json
  // Success
  { "data": { ... }, "meta": { "page": 1, "limit": 20, "total": 42 } }

  // Error (localized via errorCode on frontend)
  { "error": { "code": "AUTH_INVALID_CREDENTIALS", "message": "Invalid email or password", "details": [] }, "requestId": "req_01J..." }
  ```
- **Locale Header:** Clients send `Accept-Language: en` or `fr`; backend falls back to `User.preferredLocale`, then `en`.
- **Security Middleware:** Server-side Zod validation, centralized exception handling, JWT Bearer auth + ownership guards, and rate limiting on `/api/auth/*` and AI endpoints.

---

## 2. Endpoint Reference

### Authentication & OAuth (`/api/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new email/password account (records Law 25 consent version) |
| `POST` | `/api/auth/login` | Authenticate and issue short-lived access token + rotating HttpOnly refresh cookie |
| `GET` | `/api/auth/oauth/:provider` | Initiate pluggable OAuth 2.0 flow (`google` or `github`) |
| `GET` | `/api/auth/oauth/:provider/callback` | Exchange OAuth code, link/create `OAuthAccount`, issue session tokens |
| `POST` | `/api/auth/refresh` | Rotate refresh token and issue a fresh access token |
| `POST` | `/api/auth/logout` | Revoke active refresh token session and clear cookie |
| `POST` | `/api/auth/forgot-password` | Send single-use password reset token via `IEmailService` |
| `POST` | `/api/auth/reset-password` | Verify reset token and update password hash |

### Profile, Preferences & Account (`/api/profile`, `/api/account`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET / PUT` | `/api/profile` | Fetch or update contact details, summary, and location |
| `CRUD` | `/api/profile/experiences` | Create, list, update, delete work experience entries |
| `CRUD` | `/api/profile/educations` | Create, list, update, delete education & certifications |
| `CRUD` | `/api/profile/skills` | Manage user skills with proficiency level & evidence |
| `GET / PUT` | `/api/profile/preferences` | Manage target roles, locations, work mode, and seniority |
| `PATCH` | `/api/account/ui-preferences` | Persist `preferredLocale` (`en`/`fr`) and `preferredTheme` (`system`/`light`/`dark`) |
| `GET` | `/api/account/export` | Export all user-owned data (Law 25 portability) |
| `DELETE` | `/api/account` | Permanently delete user and cascade all private records (Law 25 erasure) |

### Resumes & AI Analysis (`/api/resumes`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/resumes` | Upload validated PDF/DOCX/TXT resume to private storage and extract text |
| `GET` | `/api/resumes` | List authenticated user's resume versions |
| `GET` | `/api/resumes/:id` | Retrieve resume metadata, extracted text, editable structured data, and latest analysis |
| `PUT` | `/api/resumes/:id` | Save user corrections to extracted structured resume fields |
| `DELETE` | `/api/resumes/:id` | Delete resume record and remove file from `IFileStorage` |
| `POST` | `/api/resumes/:id/analyze` | Trigger schema-validated Gemini diagnostic analysis (respects PII redaction & locale) |
| `POST` | `/api/resumes/:id/tailor` | Generate grounded, job-specific tailoring suggestions (no fabrication) |

### Jobs & Explainable Matching (`/api/jobs`, `/api/matches`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/jobs` | Paginated search & filtering (keywords, skills, location, work mode, seniority, saved-only) |
| `GET` | `/api/jobs/:id` | Full job details, required skills, source metadata, and `sourceUrl` |
| `POST` | `/api/jobs/:id/save` | Bookmark a job (`SavedJob`) |
| `DELETE` | `/api/jobs/:id/save` | Remove job bookmark |
| `POST` | `/api/jobs/:id/match` | Run deterministic 6-factor scoring + Gemini semantic explanation |
| `GET` | `/api/matches` | List computed `JobMatch` records for the current user |

### Applications & Cover Letters (`/api/applications`, `/api/cover-letters`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `CRUD` | `/api/applications` | Create, list, view detail, update notes/reminders, or delete tracked applications |
| `PATCH` | `/api/applications/:id/status` | Transition lifecycle status (`interested` → `preparing` → `applied` → `interview` → `offer` / `rejected` / `withdrawn`) |
| `POST` | `/api/cover-letters/generate` | Generate editable, tone-configured cover-letter draft grounded in verified experience |
| `GET` | `/api/cover-letters/:id` | Fetch cover letter draft, edits, and version history |
| `PUT` | `/api/cover-letters/:id` | Save user-edited cover letter and mark `isReviewed = true` |

### Interview Prep, Career Coach & Notifications
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/interviews` | Start a role-specific interview practice session (generates questions) |
| `GET` | `/api/interviews` | List past interview practice sessions |
| `POST` | `/api/interviews/:id/answers` | Submit practice answers for 4-criteria rubric evaluation |
| `GET` | `/api/interviews/:id/feedback` | Retrieve structured feedback (`Relevance`, `Clarity`, `Completeness`, `Examples`) |
| `POST` | `/api/career-coach/messages` | Send a message in a coaching thread with optional selected profile/resume context |
| `GET` | `/api/career-coach/conversations` | List and resume past coaching threads |
| `GET / PATCH` | `/api/notifications` | List in-app follow-up reminders/alerts and mark as read |

---

## 3. Relational Data Integrity & Ownership Rules (MariaDB + Prisma)

- **Mandatory Ownership Guard:** Every private query filters by `userId` (`findByIdForUser(userId, resourceId)`), preventing horizontal privilege escalation (IDOR).
- **Unique Constraints:**
  - `User.email`
  - `OAuthAccount(provider, providerAccountId)`
  - `Skill.normalizedName`
  - `Resume.storageKey`
  - `UserSkill(userId, skillId)`, `JobSkill(jobId, skillId)`, `SavedJob(userId, jobId)`
  - `Job(sourceName, externalId)` to prevent duplicate ingestion
- **Cascade & Retention Rules:**
  - Deleting a `User` cascades (`ON DELETE CASCADE`) to all private child tables (`OAuthAccount`, `UserProfile`, `CareerPreference`, `Experience`, `Education`, `UserSkill`, `Resume`, `ResumeAnalysis`, `JobMatch`, `SavedJob`, `Application`, `CoverLetter`, `InterviewSession`, `CareerConversation`, `Notification`).
  - Deleting a `Resume` sets `resumeId = NULL` (`ON DELETE SET NULL`) on `Application` and `JobMatch` so historical tracking records stay intact.
