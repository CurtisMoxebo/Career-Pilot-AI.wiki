# Architecture Diagrams

This page consolidates all software architecture diagrams for **CareerPilot AI**:
1. System Architecture (Pluggable Modular Monolith)
2. Database Entity-Relationship Diagram (MariaDB + Prisma)
3. Backend Class & Interface Diagram
4. Detailed Architecture Sequence Diagrams
5. Deployment & CI/CD Pipeline Diagram (Windows Server 2022 Home Server + IIS)

---
## System Architecture Diagram â€” CareerPilot AI

CareerPilot AI follows a **Pluggable Modular Monolith** architecture with a shared package for reusable types/constants (zero hardcoded values), full **i18n (English & French)**, and **Light/Dark theming** defaulting to browser preferences.

```mermaid
flowchart TB
    subgraph Shared["Shared Package (packages/shared â€” Zero Hardcoding)"]
        SharedConst["Static Constants & Enums (Locales, Themes, Stages, Limits, Weights, Error Codes)"]
        SharedSchemas["Reusable Validation Schemas & DTO Types"]
        SharedUtils["Pure Reusable Utility Functions"]
    end

    subgraph Client["Client Layer (Browser â€” React + TypeScript + Tailwind CSS)"]
        subgraph Providers["App Providers"]
            I18n["I18nProvider (EN/FR, Browser Detect -> EN Fallback)"]
            Theme["ThemeProvider (Light/Dark, prefers-color-scheme Default)"]
            AuthState["Auth State & Token Manager"]
        end

        subgraph UI["Reusable UI & Feature Modules"]
            DesignSystem["Reusable UI Component Library & Semantic Theme Tokens"]
            Routes["Feature Routes (/dashboard, /profile, /resumes, /jobs, /applications, /interview-prep, /career-coach, /settings)"]
            APIClient["Typed HTTP API Client (Sends Accept-Language & Bearer JWT)"]
        end

        Providers --> UI
        Routes --> DesignSystem
        Routes --> APIClient
        AuthState --> APIClient
        I18n --> APIClient
    end

    subgraph Backend["Backend Layer (Node.js + Express + TypeScript â€” Modular Monolith)"]
        subgraph Config["Centralized Configuration (src/config/)"]
            AppConfig["Env-Validated Config & Provider Selection (No Hardcoded Values)"]
        end

        subgraph Middleware["Shared Infrastructure & Middleware"]
            SecurityMW["Helmet, CORS, Configurable Rate Limiter"]
            AuthMW["JWT Auth & Ownership Guard"]
            LocaleMW["Locale Resolver MW (User Pref / Accept-Language -> EN)"]
            ValidationMW["Reusable Schema Validation MW"]
            ErrorMW["Centralized Error Handler (i18n Error Codes) & ILogger"]
            OpenAPI["OpenAPI / Swagger Spec"]
        end

        subgraph Modules["Feature Modules (src/modules/)"]
            M_Auth["auth"]
            M_Users["users & profile"]
            M_Resumes["resumes"]
            M_Jobs["jobs"]
            M_Matches["matches (Deterministic + AI)"]
            M_Apps["applications & cover-letters"]
            M_Int["interviews"]
            M_Coach["career-coach"]
        end

        subgraph Layers["Internal Module Layers"]
            Controllers["Routes / Controllers"]
            Services["Application Services"]
            Repos["Repositories (Base CRUD Helpers + Prisma Client)"]
            Controllers --> Services --> Repos
        end

        subgraph Pluggable["Pluggable Integrations & Registries (src/integrations/)"]
            AIProvider["IAIProvider -> GeminiAIProvider (Swappable)"]
            FileStorage["IFileStorage -> LocalPrivateFileStorage (Swappable to S3/GCS)"]
            ResumeParser["IResumeParser Registry -> PDF / DOCX / TXT Adapters"]
            JobSourceInt["IJobSource Registry -> Curated/Permitted Feed Adapters"]
            EmailInt["IEmailService -> SMTP / Provider Adapter"]
            TaskQueue["ITaskQueue -> DB Task Runner (Swappable to BullMQ/Redis)"]
            Hasher["IPasswordHasher -> Argon2 / Bcrypt Adapter"]
            OAuthInt["IOAuthProvider Registry -> Google / GitHub Adapters"]
        end
    end

    subgraph DataLayer["Data & Storage Layer"]
        MariaDB[("MariaDB (Prisma Migrations)")]
        PrivateFS[("Private File Storage (Outside Public Web Root)")]
    end

    subgraph External["External Services"]
        GeminiAPI["Google Gemini API (Hosted)"]
        ExtJobs["Permitted External Job Sources"]
        SMTP["Email / SMTP Provider"]
        OAuthExt["OAuth Providers (Google, GitHub)"]
    end

    %% Connections
    Shared -. "imported by" .-> Client
    Shared -. "imported by" .-> Backend
    AppConfig -. "wires adapters" .-> Pluggable

    APIClient -- "HTTPS REST (JSON / Multipart)" --> SecurityMW
    SecurityMW --> AuthMW --> LocaleMW --> ValidationMW --> Modules
    Modules -. "structured as" .-> Layers
    Modules --> ErrorMW

    Services --> Pluggable

    Repos -- "Prisma ORM" --> MariaDB
    TaskQueue --> MariaDB
    FileStorage --> PrivateFS

    AIProvider -- "HTTPS + Server API Key + Locale + Timeouts/Retries" --> GeminiAPI
    JobSourceInt -- "Rate-limited HTTPS" --> ExtJobs
    EmailInt --> SMTP
    OAuthInt -- "OAuth 2.0 / OIDC" --> OAuthExt
```

## Architectural Principles
- **Maximum Reusability & Zero Hardcoding:** All enums, error codes, limits, match weights, routes, and schemas live in a shared package/config layer; UI components, form controls, hooks, and backend middleware/repository helpers are built as reusable primitives.
- **Pluggable by Default:** Every external or swappable concern (`IAIProvider`, `IFileStorage`, `IResumeParser`, `IJobSource`, `IEmailService`, `ITaskQueue`, `IPasswordHasher`, `IOAuthProvider`, `ILogger`) sits behind a clean TypeScript interface wired via dependency injection / configuration.
- **Multi-Language (EN / FR):** Frontend resolves locale from user preference â†’ browser language (`navigator.language`) â†’ fallback to `en`. Backend returns i18n error codes and passes the active locale to `IAIProvider` so AI responses match the user's language.
- **Light & Dark Theme:** Uses semantic CSS variables + Tailwind dark mode (`class` strategy), defaulting to the user's browser/OS `prefers-color-scheme` and persisting explicit user overrides.
- **Security by Design:** API keys never leave the backend; uploaded resumes are stored outside the public web root; every private query enforces `userId` ownership.


---

## Database Entity-Relationship Diagram (ERD) â€” CareerPilot AI

This relational schema targets **MariaDB** managed via **Prisma**. All private user-owned tables enforce foreign keys, indexes, `createdAt`/`updatedAt` timestamps, explicit cascade rules, and user-ownership scoping in queries.

```mermaid
erDiagram
    User ||--o{ OAuthAccount : "links"
    User ||--o| UserProfile : "has"
    User ||--o| CareerPreference : "has"
    User ||--o{ Experience : "has"
    User ||--o{ Education : "has"
    User ||--o{ UserSkill : "has"
    Skill ||--o{ UserSkill : "catalogued_in"
    User ||--o{ Resume : "uploads"
    Resume ||--o{ ResumeAnalysis : "analyzed_by"

    Job ||--o{ JobSkill : "requires"
    Skill ||--o{ JobSkill : "required_by"
    User ||--o{ JobMatch : "receives"
    Job ||--o{ JobMatch : "scored_in"
    Resume |o--o{ JobMatch : "evaluated_with"

    User ||--o{ SavedJob : "saves"
    Job ||--o{ SavedJob : "saved_as"
    User ||--o{ Application : "submits"
    Job ||--o{ Application : "applied_for"
    Resume |o--o{ Application : "attached_to"
    User ||--o{ CoverLetter : "owns"
    Job |o--o{ CoverLetter : "targeted_for"
    Application |o--o{ CoverLetter : "includes"

    User ||--o{ InterviewSession : "runs"
    Job |o--o{ InterviewSession : "prepares_for"
    InterviewSession ||--o{ InterviewQuestion : "contains"

    User ||--o{ CareerConversation : "starts"
    CareerConversation ||--o{ CareerMessage : "contains"

    User ||--o{ Notification : "receives"
    Application |o--o{ Notification : "reminds_for"

    User {
        string id PK
        string email UK
        string passwordHash "nullable for OAuth-only users"
        enum accountStatus
        enum preferredLocale
        enum preferredTheme
        datetime createdAt
        datetime updatedAt
    }

    OAuthAccount {
        string id PK
        string userId FK
        enum provider "GOOGLE | GITHUB"
        string providerAccountId
        string email
        datetime createdAt
    }

    UserProfile {
        string id PK
        string userId FK,UK
        string fullName
        text summary
        string phone
        string location
        string linkedinUrl
        string portfolioUrl
        datetime updatedAt
    }

    CareerPreference {
        string id PK
        string userId FK,UK
        json targetRoles
        json preferredLocations
        enum workMode
        enum seniorityLevel
        json searchSettings
        datetime updatedAt
    }

    Skill {
        string id PK
        string name
        string normalizedName UK
        string category
    }

    UserSkill {
        string id PK
        string userId FK
        string skillId FK
        enum proficiencyLevel
        string evidence
        datetime createdAt
    }

    Experience {
        string id PK
        string userId FK
        string company
        string title
        string location
        date startDate
        date endDate
        boolean isCurrent
        text description
    }

    Education {
        string id PK
        string userId FK
        string institution
        string degree
        string fieldOfStudy
        date startDate
        date endDate
    }

    Resume {
        string id PK
        string userId FK
        string originalFileName
        string mimeType
        int fileSizeBytes
        string storageKey UK
        text extractedText
        json structuredData
        int version
        enum processingStatus
        datetime createdAt
        datetime updatedAt
    }

    ResumeAnalysis {
        string id PK
        string resumeId FK
        json findings
        json strengths
        json gaps
        json recommendations
        string modelVersion
        datetime createdAt
    }

    Job {
        string id PK
        string title
        string company
        text description
        string location
        enum workMode
        enum seniorityLevel
        string sourceName
        string sourceUrl
        string externalId
        datetime postedAt
        datetime createdAt
    }

    JobSkill {
        string id PK
        string jobId FK
        string skillId FK
        enum requirementLevel
    }

    JobMatch {
        string id PK
        string userId FK
        string jobId FK
        string resumeId FK
        decimal overallScore
        json componentScores
        text explanation
        string calculationVersion
        datetime createdAt
    }

    SavedJob {
        string id PK
        string userId FK
        string jobId FK
        text notes
        datetime createdAt
    }

    Application {
        string id PK
        string userId FK
        string jobId FK
        string resumeId FK
        enum status
        datetime appliedAt
        text notes
        datetime followUpAt
        datetime createdAt
        datetime updatedAt
    }

    CoverLetter {
        string id PK
        string userId FK
        string jobId FK
        string applicationId FK
        string tone
        text draftContent
        text editedContent
        int version
        boolean isReviewed
        datetime createdAt
        datetime updatedAt
    }

    InterviewSession {
        string id PK
        string userId FK
        string jobId FK
        string roleTitle
        enum status
        text summaryFeedback
        datetime createdAt
    }

    InterviewQuestion {
        string id PK
        string sessionId FK
        int orderIndex
        text questionText
        text userAnswer
        json feedbackScores
        text feedbackNotes
    }

    CareerConversation {
        string id PK
        string userId FK
        string title
        datetime createdAt
        datetime updatedAt
    }

    CareerMessage {
        string id PK
        string conversationId FK
        enum role
        text content
        json metadata
        datetime createdAt
    }

    Notification {
        string id PK
        string userId FK
        string applicationId FK
        enum type
        string title
        text body
        datetime scheduledFor
        datetime readAt
        datetime createdAt
    }
```

## Key Indexing & Integrity Constraints
- **Unique Constraints:** `User.email`, `OAuthAccount(provider, providerAccountId)`, `Skill.normalizedName`, `Resume.storageKey`, composite `(userId, skillId)` on `UserSkill`, composite `(jobId, skillId)` on `JobSkill`, composite `(userId, jobId)` on `SavedJob`, and `(sourceName, externalId)` on `Job` to prevent duplicate imports.
- **Cascade Rules:** Deleting a `User` cascades to all private child records (`UserProfile`, `CareerPreference`, `Experience`, `Education`, `UserSkill`, `Resume`, `JobMatch`, `SavedJob`, `Application`, `CoverLetter`, `InterviewSession`, `CareerConversation`, `Notification`) to support Law 25 right-to-deletion.
- **SetNull Rules:** Deleting a `Resume` sets `resumeId = NULL` on `Application` and `JobMatch` so historical tracking records remain intact.
- **UI Preference Enums:** `User.preferredLocale` (`EN`, `FR` â€” nullable until explicitly set so browser default applies) and `User.preferredTheme` (`SYSTEM`, `LIGHT`, `DARK` â€” defaults to `SYSTEM`).


---

## Backend Class & Interface Diagram â€” CareerPilot AI

This diagram shows the TypeScript layered design of the Express backend (`src/`), emphasizing **pluggable interfaces** for every swappable capability, **reusable shared config/constants** (zero hardcoding), and **dependency injection** wired at startup.

```mermaid
classDiagram
    direction TB

    %% Shared Config & Constants (Zero Hardcoding)
    class AppConfig {
        +aiProviderType: string
        +fileStorageType: string
        +taskQueueType: string
        +emailProviderType: string
        +matchWeights: MatchWeights
        +uploadLimits: UploadLimits
        +supportedLocales: string[]
        +defaultLocale: string
    }

    %% Pluggable Provider Interfaces
    class IAIProvider {
        <<interface>>
        +generateStructured~T~(prompt: StructuredPrompt, schema: ZodSchema~T~, locale: Locale) Promise~T~
        +generateText(prompt: TextPrompt, locale: Locale) Promise~AIResponse~
    }

    class GeminiAIProvider {
        -apiKey: string
        -modelName: string
        -timeoutMs: number
        -maxRetries: number
        +generateStructured~T~(prompt, schema, locale) Promise~T~
        +generateText(prompt, locale) Promise~AIResponse~
        -executeWithRetry(fn) Promise~any~
    }

    class IFileStorage {
        <<interface>>
        +save(buffer: Buffer, metadata: FileMeta) Promise~string~
        +read(storageKey: string) Promise~Buffer~
        +delete(storageKey: string) Promise~void~
    }

    class LocalPrivateFileStorage {
        -rootDir: string
        +save(buffer, metadata) Promise~string~
        +read(storageKey) Promise~Buffer~
        +delete(storageKey) Promise~void~
    }

    class IResumeParser {
        <<interface>>
        +supports(mimeType: string) boolean
        +extractText(buffer: Buffer) Promise~string~
    }

    class ResumeParserRegistry {
        -parsers: IResumeParser[]
        +register(parser: IResumeParser) void
        +extract(buffer: Buffer, mimeType: string) Promise~string~
    }

    class IJobSource {
        <<interface>>
        +sourceName: string
        +fetchJobs(params: FetchParams) Promise~NormalizedJobDTO[]~
    }

    class JobSourceRegistry {
        -sources: Map~string, IJobSource~
        +register(source: IJobSource) void
        +get(name: string) IJobSource
        +listAll() IJobSource[]
    }

    class IEmailService {
        <<interface>>
        +sendTemplate(to: string, templateKey: string, locale: Locale, vars: Record) Promise~void~
    }

    class ITaskQueue {
        <<interface>>
        +enqueue(taskType: string, payload: Record) Promise~string~
        +getStatus(taskId: string) Promise~TaskStatus~
    }

    class IPasswordHasher {
        <<interface>>
        +hash(plain: string) Promise~string~
        +verify(plain: string, hashed: string) Promise~boolean~
    }

    class IOAuthProvider {
        <<interface>>
        +providerName: string
        +getAuthorizationUrl(state: string) string
        +exchangeCodeForProfile(code: string) Promise~OAuthUserProfile~
    }

    class OAuthProviderRegistry {
        -providers: Map~string, IOAuthProvider~
        +register(provider: IOAuthProvider) void
        +get(name: string) IOAuthProvider
    }

    class GoogleOAuthProvider
    class GitHubOAuthProvider

    class ILogger {
        <<interface>>
        +info(msg: string, meta?: Record) void
        +warn(msg: string, meta?: Record) void
        +error(msg: string, meta?: Record) void
    }

    %% Pluggable Default Implementations
    class SmtpEmailService
    class DatabaseTaskQueue
    class Argon2PasswordHasher
    class StructuredLogger

    %% Core Controllers
    class AuthController {
        -authService: AuthService
        +register(req, res, next)
        +login(req, res, next)
        +oauthStart(req, res, next)
        +oauthCallback(req, res, next)
        +refresh(req, res, next)
        +logout(req, res, next)
        +forgotPassword(req, res, next)
    }

    class ResumeController {
        -resumeService: ResumeService
        +upload(req, res, next)
        +list(req, res, next)
        +getById(req, res, next)
        +delete(req, res, next)
        +analyze(req, res, next)
    }

    class MatchController {
        -matchService: JobMatchService
        +evaluateMatch(req, res, next)
        +listMatches(req, res, next)
    }

    class ApplicationController {
        -appService: ApplicationService
        -coverLetterService: CoverLetterService
        +create(req, res, next)
        +updateStatus(req, res, next)
        +generateCoverLetter(req, res, next)
    }

    class InterviewController {
        -interviewService: InterviewService
        +createSession(req, res, next)
        +submitAnswers(req, res, next)
        +getFeedback(req, res, next)
    }

    %% Core Services
    class AuthService {
        -userRepo: UserRepository
        -tokenService: TokenService
        -passwordHasher: IPasswordHasher
        -oauthRegistry: OAuthProviderRegistry
        -emailService: IEmailService
        +register(dto) Promise~AuthResult~
        +login(dto) Promise~AuthResult~
        +loginWithOAuth(provider, code) Promise~AuthResult~
        +refreshSession(refreshToken) Promise~TokenPair~
        +logout(refreshToken) Promise~void~
    }

    class ResumeService {
        -resumeRepo: ResumeRepository
        -fileStorage: IFileStorage
        -parserRegistry: ResumeParserRegistry
        -aiProvider: IAIProvider
        -taskQueue: ITaskQueue
        +uploadResume(userId, file) Promise~Resume~
        +analyzeResume(userId, resumeId, locale) Promise~ResumeAnalysis~
        +deleteResume(userId, resumeId) Promise~void~
    }

    class MatchScoringEngine {
        -weights: MatchWeights
        +calculate(profile, resume, job) ComponentScores
        -scoreTechnicalSkills(userSkills, jobSkills) number
        -scoreExperience(experiences, job) number
        -scoreEducation(educations, job) number
        -scoreResponsibilities(resumeText, jobDesc) number
        -scorePreferences(prefs, job) number
        -scoreSeniority(prefs, job) number
    }

    class JobMatchService {
        -matchRepo: JobMatchRepository
        -jobRepo: JobRepository
        -profileRepo: ProfileRepository
        -scoringEngine: MatchScoringEngine
        -aiProvider: IAIProvider
        +evaluateMatch(userId, jobId, resumeId, locale) Promise~JobMatch~
        +listUserMatches(userId, filters) Promise~JobMatch[]~
    }

    class ApplicationService {
        -appRepo: ApplicationRepository
        -taskQueue: ITaskQueue
        +createApplication(userId, dto) Promise~Application~
        +transitionStatus(userId, appId, newStatus) Promise~Application~
    }

    class CoverLetterService {
        -coverLetterRepo: CoverLetterRepository
        -profileRepo: ProfileRepository
        -aiProvider: IAIProvider
        +generateDraft(userId, jobId, resumeId, tone, locale) Promise~CoverLetter~
        +saveUserEdit(userId, coverLetterId, content) Promise~CoverLetter~
    }

    class InterviewService {
        -interviewRepo: InterviewRepository
        -aiProvider: IAIProvider
        +startSession(userId, jobId, locale) Promise~InterviewSession~
        +submitAndEvaluate(userId, sessionId, answers, locale) Promise~InterviewFeedback~
    }

    %% Repositories (Reusable Base Pattern)
    class PrismaClient {
        <<external>>
    }

    class UserRepository {
        -prisma: PrismaClient
        +findByEmail(email)
        +create(data)
        +updatePreferences(userId, locale, theme)
    }

    class ResumeRepository {
        -prisma: PrismaClient
        +findByIdForUser(userId, resumeId)
        +saveAnalysis(resumeId, analysis)
    }

    class JobMatchRepository {
        -prisma: PrismaClient
        +upsertMatch(userId, jobId, data)
        +findByUser(userId)
    }

    class ApplicationRepository {
        -prisma: PrismaClient
        +findByIdForUser(userId, appId)
        +updateStatus(userId, appId, status)
    }

    %% Realizations
    IAIProvider <|.. GeminiAIProvider : implements
    IFileStorage <|.. LocalPrivateFileStorage : implements
    IEmailService <|.. SmtpEmailService : implements
    ITaskQueue <|.. DatabaseTaskQueue : implements
    IPasswordHasher <|.. Argon2PasswordHasher : implements
    IOAuthProvider <|.. GoogleOAuthProvider : implements
    IOAuthProvider <|.. GitHubOAuthProvider : implements
    ILogger <|.. StructuredLogger : implements

    ResumeParserRegistry o-- IResumeParser : dispatches
    JobSourceRegistry o-- IJobSource : manages
    OAuthProviderRegistry o-- IOAuthProvider : manages

    %% Controller -> Service
    AuthController --> AuthService
    ResumeController --> ResumeService
    MatchController --> JobMatchService
    ApplicationController --> ApplicationService
    ApplicationController --> CoverLetterService
    InterviewController --> InterviewService

    %% Service Dependencies
    AuthService --> UserRepository
    AuthService --> IPasswordHasher
    AuthService --> OAuthProviderRegistry
    AuthService --> IEmailService

    ResumeService --> ResumeRepository
    ResumeService --> IFileStorage
    ResumeService --> ResumeParserRegistry
    ResumeService --> IAIProvider
    ResumeService --> ITaskQueue

    JobMatchService --> JobMatchRepository
    JobMatchService --> MatchScoringEngine
    JobMatchService --> IAIProvider
    MatchScoringEngine --> AppConfig : reads weights

    ApplicationService --> ApplicationRepository
    ApplicationService --> ITaskQueue
    CoverLetterService --> IAIProvider
    InterviewService --> IAIProvider

    %% Repository -> Prisma
    UserRepository --> PrismaClient
    ResumeRepository --> PrismaClient
    JobMatchRepository --> PrismaClient
    ApplicationRepository --> PrismaClient
```

## Design Highlights
- **Pluggable Everywhere:** Swapping Gemini for another LLM, local disk for S3/GCS, DB tasks for BullMQ+Redis, or adding a new resume format (`IResumeParser`) or job feed (`IJobSource`) requires only adding an adapter and flipping a config valueâ€”zero service rewrites.
- **Zero Hardcoding:** `AppConfig` and shared constants supply match weights, upload limits, pagination defaults, supported locales (`en`, `fr`), and error codes.
- **Locale-Aware Services:** `IAIProvider` and `IEmailService` accept the resolved `Locale` (`en` | `fr`) so generated analyses, explanations, cover letters, interview feedback, and emails match the user's language.
- **Ownership Enforcement:** Repository methods explicitly accept `userId` (`findByIdForUser`) so authorization is enforced down to the data-access layer.


---

## Architecture Sequence Diagrams â€” CareerPilot AI

These white-box sequence diagrams detail internal component interactions across the React frontend, Express middleware/controllers, application services, Prisma/MariaDB, private file storage, and the `IAIProvider` / Google Gemini API.

---

## Sequence 1: Authentication & Refresh Token Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant RL as Rate Limiter MW
    participant AC as AuthController
    participant AS as AuthService
    participant DB as MariaDB (Prisma)

    User->>FE: Submit email & password
    FE->>RL: POST /api/auth/login
    RL->>AC: Forward request (within rate limit)
    AC->>AS: login(email, password)
    AS->>DB: findUserByEmail(email)
    DB-->>AS: user (with passwordHash)
    AS->>AS: verifyPassword(password, passwordHash)

    alt Valid Credentials
        AS->>AS: signShortLivedAccessToken(userId)
        AS->>AS: generateAndHashRefreshToken(userId)
        AS->>DB: storeRefreshTokenSession(hashedToken, expiresAt)
        AS-->>AC: { accessToken, refreshToken, user (incl. preferredLocale, preferredTheme) }
        AC-->>FE: 200 OK (accessToken + HttpOnly Secure refresh cookie)
        FE->>FE: Hydrate I18nProvider & ThemeProvider (fallback to browser defaults)
    else Invalid Credentials
        AS-->>AC: throw UnauthorizedError("AUTH_INVALID_CREDENTIALS")
        AC-->>FE: 401 Unauthorized (i18n error code)
    end

    Note over FE,DB: Alternative: OAuth 2.0 Sign-In (Google / GitHub via IOAuthProvider)
    User->>FE: Click "Continue with Google" or "GitHub"
    FE->>AC: GET /api/auth/oauth/:provider
    AC-->>FE: 302 Redirect to OAuth provider consent screen
    FE->>AC: GET /api/auth/oauth/:provider/callback?code=...&state=...
    AC->>AS: loginWithOAuth(provider, code)
    AS->>DB: findOrCreateUserAndOAuthAccount(providerProfile)
    AS->>DB: storeRefreshTokenSession(hashedToken, expiresAt)
    AS-->>AC: { accessToken, refreshToken, user }
    AC-->>FE: Redirect to /dashboard (HttpOnly refresh cookie + session hydration)

    Note over FE,DB: Later, when accessToken expires:
    FE->>AC: POST /api/auth/refresh (with refresh cookie)
    AC->>AS: refreshSession(refreshToken)
    AS->>DB: validateAndRotateRefreshToken(hashedToken)
    DB-->>AS: valid session
    AS-->>AC: { newAccessToken, newRefreshToken }
    AC-->>FE: 200 OK (rotated tokens)
```

---

## Sequence 2: Resume Upload, Private Storage, Extraction & Gemini Analysis

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant MW as Auth & Upload MW
    participant RC as ResumeController
    participant RS as ResumeService
    participant FS as IFileStorage (LocalPrivate)
    participant EX as ResumeParserRegistry (IResumeParser)
    participant AI as IAIProvider (GeminiAIProvider)
    participant DB as MariaDB (Prisma)
    participant Gemini as Google Gemini API

    User->>FE: Select PDF/DOCX resume & click Upload
    FE->>MW: POST /api/resumes (multipart/form-data + Bearer JWT)
    MW->>MW: Verify JWT, validate MIME type & file size
    MW->>RC: upload(req.user.id, req.file)
    RC->>RS: uploadResume(userId, file)

    RS->>FS: save(file.buffer, metadata)
    FS-->>RS: storageKey (outside public web root)
    RS->>DB: createResume(userId, storageKey, status="extracting")
    DB-->>RS: resumeRecord

    RS->>EX: extract(file.buffer, file.mimeType)
    EX-->>RS: extractedText
    RS->>DB: updateResume(resumeId, extractedText, status="extracted")
    RS-->>RC: resumeRecord
    RC-->>FE: 201 Created { resume }

    Note over User,FE: User triggers AI analysis
    User->>FE: Click "Analyze Resume"
    FE->>RC: POST /api/resumes/:id/analyze
    RC->>RS: analyzeResume(userId, resumeId)
    RS->>DB: findByIdForUser(userId, resumeId)
    DB-->>RS: resume (with extractedText)
    RS->>RS: Strip unnecessary PII & resolve user locale (EN/FR)
    RS->>AI: generateStructured(analysisPrompt, ResumeAnalysisSchema, locale)
    AI->>Gemini: POST generateContent (server API key, timeout)
    Gemini-->>AI: JSON response
    AI->>AI: Validate response against Zod schema
    AI-->>RS: validatedAnalysis
    RS->>DB: createResumeAnalysis(resumeId, validatedAnalysis)
    RS->>DB: updateResumeStatus(resumeId, "analyzed")
    RS-->>RC: analysis
    RC-->>FE: 200 OK { analysis }
```

---

## Sequence 3: Hybrid Explainable Job Matching

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant MC as MatchController
    participant MS as JobMatchService
    participant DB as MariaDB (Prisma)
    participant Engine as MatchScoringEngine
    participant AI as GeminiAIProvider
    participant Gemini as Google Gemini API

    User->>FE: Click "Check Match" on Job
    FE->>MC: POST /api/jobs/:id/match { resumeId }
    MC->>MS: evaluateMatch(userId, jobId, resumeId)

    par Load User & Job Context
        MS->>DB: getProfileWithSkillsAndPrefs(userId)
        MS->>DB: getResumeForUser(userId, resumeId)
        MS->>DB: getJobWithSkills(jobId)
    end
    DB-->>MS: profile, resume, job

    MS->>Engine: calculate(profile, resume, job)
    Note right of Engine: Deterministic weighted scoring:<br/>Skills 35%, Experience 25%,<br/>Responsibilities 15%, Education 10%,<br/>Preferences 10%, Seniority 5%
    Engine-->>MS: { overallScore, componentScores, missingSkills, matchedSkills }

    MS->>AI: generateStructured(matchExplanationPrompt, MatchExplanationSchema, locale)
    AI->>Gemini: POST generateContent
    Gemini-->>AI: Structured semantic explanation
    AI-->>MS: explanation (strengths, gaps, recommendation)

    MS->>DB: upsertJobMatch(userId, jobId, resumeId, scores, explanation, calcVersion)
    DB-->>MS: savedJobMatch
    MS-->>MC: savedJobMatch
    MC-->>FE: 200 OK { overallScore, componentScores, explanation }
```

---

## Sequence 4: Tailored Cover Letter Generation & User Review

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant CC as CoverLetterController
    participant CS as CoverLetterService
    participant DB as MariaDB (Prisma)
    participant AI as GeminiAIProvider
    participant Gemini as Google Gemini API

    User->>FE: Choose tone & click "Generate Cover Letter"
    FE->>CC: POST /api/cover-letters/generate { jobId, resumeId, tone }
    CC->>CS: generateDraft(userId, jobId, resumeId, tone)

    CS->>DB: loadVerifiedProfileAndResume(userId, resumeId)
    CS->>DB: loadJob(jobId)
    DB-->>CS: verifiedFacts, job

    CS->>AI: generateText(coverLetterPrompt + "Do not fabricate facts", locale)
    AI->>Gemini: POST generateContent
    Gemini-->>AI: Draft cover letter text
    AI-->>CS: draftText

    CS->>DB: createCoverLetter(userId, jobId, tone, draftText, isReviewed=false)
    DB-->>CS: coverLetter
    CS-->>CC: coverLetter
    CC-->>FE: 201 Created { coverLetter, notice: "Draft requires user review" }

    User->>FE: Review, edit text & click Save
    FE->>CC: PUT /api/cover-letters/:id { editedContent, isReviewed: true }
    CC->>CS: saveUserEdit(userId, coverLetterId, editedContent)
    CS->>DB: updateCoverLetterForUser(userId, coverLetterId, editedContent, version+1)
    DB-->>CS: updatedCoverLetter
    CS-->>CC: updatedCoverLetter
    CC-->>FE: 200 OK { updatedCoverLetter }
```

---

## Sequence 5: Interview Preparation & Structured Feedback

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant IC as InterviewController
    participant IS as InterviewService
    participant DB as MariaDB (Prisma)
    participant AI as GeminiAIProvider
    participant Gemini as Google Gemini API

    User->>FE: Start interview practice for target job
    FE->>IC: POST /api/interviews { jobId }
    IC->>IS: startSession(userId, jobId)
    IS->>DB: loadJobAndProfileContext(userId, jobId)
    DB-->>IS: job, profile
    IS->>AI: generateStructured(interviewQuestionsPrompt, QuestionsSchema, locale)
    AI->>Gemini: POST generateContent
    Gemini-->>AI: Role-specific questions
    AI-->>IS: questions[]
    IS->>DB: createInterviewSessionWithQuestions(userId, jobId, questions)
    DB-->>IS: session
    IS-->>IC: session
    IC-->>FE: 201 Created { session, questions }

    User->>FE: Write & submit answers
    FE->>IC: POST /api/interviews/:id/answers { answers }
    IC->>IS: submitAndEvaluate(userId, sessionId, answers)
    IS->>DB: verifyOwnershipAndSaveAnswers(userId, sessionId, answers)
    IS->>AI: generateStructured(rubricEvalPrompt, FeedbackSchema, locale)
    Note right of AI: Evaluates relevance, clarity,<br/>completeness, and examples
    AI->>Gemini: POST generateContent
    Gemini-->>AI: Structured feedback per question
    AI-->>IS: feedback
    IS->>DB: saveFeedbackAndCompleteSession(sessionId, feedback)
    IS-->>IC: feedbackReport
    IC-->>FE: 200 OK { feedbackReport }
```


---

## Deployment & CI/CD Architecture Diagram â€” CareerPilot AI

This diagram illustrates the automated **GitHub Actions CI/CD** pipeline and the production hosting topology on a **local Windows Server 2022 home server** using **IIS as a reverse proxy** (with a self-hosted GitHub Actions runner so no SSH/RDP ports need to be exposed to the internet).

```mermaid
flowchart TB
    subgraph Dev["Developer Workflow"]
        Git["GitHub Repository (Career-Pilot-AI)"]
    end

    subgraph CI["GitHub Actions CI Pipeline (GitHub-Hosted Runner)"]
        Install["Install Dependencies (npm ci)"]
        LintType["Lint & TypeScript Type Check"]
        UnitTest["Run Vitest (Unit, Service, Mocked AI, Frontend)"]
        DBTest["Run Vitest DB & API Integration Tests (Test MariaDB)"]
        Build["Build Frontend Static Assets & Backend Bundle"]

        Install --> LintType --> UnitTest --> DBTest --> Build
    end

    subgraph HomeServer["Local Home Server â€” Windows Server 2022"]
        subgraph CD["Automated CD (Self-Hosted GitHub Actions Runner)"]
            Deploy["Pull Release Artifact -> Prisma Migrate -> Deploy Frontend & Restart API Service"]
        end

        subgraph Network["Network & Security Perimeter"]
            Firewall["Windows Defender Firewall (Only HTTPS 443 Exposed)"]
            TLS["HTTPS / TLS Certificate (IIS + win-acme / Let's Encrypt)"]
        end

        subgraph IIS["IIS Reverse Proxy (URL Rewrite + ARR)"]
            IISRouter["Static SPA (/) & Reverse Proxy (/api/* -> localhost:API_PORT)"]
        end

        subgraph AppHost["Application Services (Windows Service / PM2 / Docker)"]
            FE_Static["React + Tailwind Static Build (IIS Site Root)"]
            API_Proc["Node.js + Express + Prisma REST API (localhost only)"]
        end

        subgraph Persistence["Local Server Data & Storage"]
            MariaDB[("MariaDB Service (localhost) + Scheduled Backups")]
            PrivateFS[("Private NTFS Storage Folder (Uploaded Resumes â€” Outside IIS Web Root)")]
            Secrets["Environment Variables / Secure Server Secrets"]
        end

        subgraph Ops["Observability & Maintenance"]
            Logs["Daily Rotating JSON Logs (ILogger) & Health Monitoring"]
        end
    end

    subgraph External["External APIs"]
        Gemini["Google Gemini API"]
        OAuth["Google & GitHub OAuth"]
        SMTP["Email / SMTP Provider"]
    end

    Git -- "Push / Pull Request" --> Install
    Build -- "CI Passed (main branch)" --> Deploy
    Deploy --> FE_Static
    Deploy --> API_Proc
    Deploy -- "prisma migrate deploy" --> MariaDB

    Firewall --> TLS --> IISRouter
    IISRouter -- "Static SPA Requests" --> FE_Static
    IISRouter -- "/api/* Reverse Proxy" --> API_Proc

    API_Proc --> MariaDB
    API_Proc --> PrivateFS
    Secrets -. "DB creds, JWT/OAuth keys, GEMINI_API_KEY" .-> API_Proc
    API_Proc -- "HTTPS" --> Gemini
    API_Proc -- "OAuth 2.0" --> OAuth
    API_Proc --> SMTP
    API_Proc --> Logs
```

## Deployment & DevOps Notes
- **Hosting Target:** Local **Windows Server 2022** home server using **IIS** (`URL Rewrite` + `Application Request Routing`) as the reverse proxy in front of the React static frontend and Node.js Express API.
- **Automated CI/CD:** GitHub Actions runs lint, type-check, Vitest (unit, service, mocked AI, frontend, and isolated test-MariaDB integration tests), and builds artifacts on GitHub-hosted runners; on merge to `main`, a **self-hosted GitHub Actions runner** on the Windows Server 2022 machine pulls the release, runs `prisma migrate deploy`, updates the IIS static folder, and restarts the Node.js API service cleanly (avoiding exposing SSH/WinRM ports on the home network).
- **Security Hardening:** Only HTTPS (443) exposed through the router/firewall; MariaDB, Node.js API port, and private resume storage remain strictly local (`localhost` / outside IIS web root); automated daily MariaDB backups and daily log rotation.

