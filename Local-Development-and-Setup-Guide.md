# Local Development & Setup Guide

This guide walks through setting up **CareerPilot AI** locally for development and testing.

---

## 1. Prerequisites

| Tool | Recommended Version | Purpose |
| :--- | :--- | :--- |
| **Node.js** | `20 LTS` or `22 LTS` | Backend API, Frontend Vite/React build, Vitest |
| **npm** (or pnpm) | `10+` | Workspace monorepo package management |
| **MariaDB** | `11.x` (local or Docker) | Primary relational database + isolated test database |
| **Git** | Latest | Source control |
| **Google Gemini API Key** | Active key from Google AI Studio | Hosted AI features (optional when running Vitest mocks) |
| **Google & GitHub OAuth Apps** | Dev callback URLs | Optional locally unless testing OAuth sign-in |

---

## 2. Monorepo Workspace Layout (Target Structure)

```text
Career-Pilot-AI/
├── packages/
│   └── shared/          # Static constants, enums, Zod schemas, DTOs, i18n error codes, pure utils
├── apps/
│   ├── api/             # Node.js + Express + TypeScript modular monolith + Prisma
│   └── web/             # React + TypeScript + Tailwind CSS SPA (EN/FR, Light/Dark)
├── docker/              # Dev/CI Dockerfiles & docker-compose.yml (MariaDB + test MariaDB)
└── .github/workflows/   # CI/CD pipelines (GitHub-hosted CI + Windows Server 2022 self-hosted CD)
```

---

## 3. Environment Configuration (`.env`)

All runtime settings are validated at startup via `src/config/`—never hardcoded in source files.

### Backend (`apps/api/.env`)
```env
# Runtime
NODE_ENV=development
PORT=4000
APP_BASE_URL=http://localhost:5173
API_BASE_URL=http://localhost:4000

# Database (MariaDB)
DATABASE_URL="mysql://careerpilot:password@localhost:3306/careerpilot_dev"
TEST_DATABASE_URL="mysql://careerpilot:password@localhost:3306/careerpilot_test"

# Auth & Sessions
JWT_ACCESS_SECRET="replace-with-strong-random-secret"
JWT_ACCESS_TTL="15m"
JWT_REFRESH_SECRET="replace-with-strong-random-secret"
JWT_REFRESH_TTL="7d"
PASSWORD_HASHER="argon2"

# Pluggable OAuth Providers
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GOOGLE_CALLBACK_URL="http://localhost:4000/api/auth/oauth/google/callback"
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
GITHUB_CALLBACK_URL="http://localhost:4000/api/auth/oauth/github/callback"

# Pluggable AI Provider (Google Gemini)
AI_PROVIDER="gemini"
GEMINI_API_KEY="your-gemini-api-key"
GEMINI_MODEL="gemini-2.5-flash"
AI_TIMEOUT_MS=20000
AI_MAX_RETRIES=2

# Pluggable File Storage (Private — Outside Public Web Root)
FILE_STORAGE_PROVIDER="local"
PRIVATE_UPLOAD_DIR="./storage/private-resumes"
MAX_RESUME_SIZE_MB=10

# Pluggable Email & Task Queue
EMAIL_PROVIDER="console"          # console | smtp
TASK_QUEUE_PROVIDER="database"    # database | bullmq

# Localization & Logging
DEFAULT_LOCALE="en"
SUPPORTED_LOCALES="en,fr"
LOG_LEVEL="debug"
LOG_FORMAT="pretty"               # pretty (dev) | json (prod)
```

### Frontend (`apps/web/.env`)
```env
VITE_API_BASE_URL=http://localhost:4000/api
VITE_DEFAULT_LOCALE=en
VITE_SUPPORTED_LOCALES=en,fr
```

---

## 4. Quick Start Commands

```powershell
# 1. Install all workspace dependencies
npm ci

# 2. Start local MariaDB (if using Docker for local DB)
docker compose up -d mariadb mariadb-test

# 3. Run Prisma migrations & seed initial skills/sample jobs
npm run db:migrate
npm run db:seed

# 4. Run frontend & backend concurrently in dev mode
npm run dev
```

---

## 5. Running Tests & Quality Checks

```powershell
# Type-check & lint across all workspaces
npm run typecheck
npm run lint

# Run Vitest unit, service, mocked AI contract, and frontend tests (no live Gemini key required)
npm run test

# Run Vitest with V8 code coverage (generates terminal table + HTML/LCOV reports)
npm run test:coverage

# Run API & MariaDB integration tests against isolated test database
npm run test:integration
```
