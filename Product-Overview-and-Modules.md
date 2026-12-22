# Product Overview & Functional Modules

## 1. Executive Summary

**CareerPilot AI** is an AI-powered career management platform that helps job seekers organize their search, understand how well their experience matches available roles, and prepare stronger applications. It brings resume management, job discovery, explainable job matching, resume optimization, cover-letter drafting, application tracking, interview preparation, and career coaching into one calm, focused workspace.

Built as a portfolio-quality full-stack application, it demonstrates modern React + TypeScript frontend engineering, modular REST API design, relational data modeling with MariaDB + Prisma, secure authentication (email/password + pluggable Google/GitHub OAuth), private file processing, hosted Google Gemini integration, automated Vitest testing, and containerized CI/CD delivery.

---

## 2. Vision & Product Goals

- **Vision:** Make job searching more structured and informed by helping users turn their existing experience into targeted applications and actionable career plans.
- **Goals:**
  - Reduce repetitive work involved in applying to multiple positions.
  - Make job-fit recommendations **explainable** rather than presenting an opaque score.
  - Keep applications, tasks, documents, and preparation materials organized in one place.
  - Use AI as an **assistant** while keeping users strictly in control of final decisions and submitted content (no fabrication of experience).

---

## 3. Functional Modules (11 Core Modules)

### 3.1 Authentication, Account & UI Preferences
- Registration, login, logout, short-lived JWT access tokens + rotating HttpOnly/Secure refresh tokens, password reset, protected routes, and account settings.
- Pluggable OAuth 2.0 sign-in via **Google** and **GitHub** (`IOAuthProvider`).
- Multi-language (**English / French**, defaulting to browser language with `en` fallback) and **Light / Dark** theme (defaulting to browser/OS `prefers-color-scheme`).
- Quebec **Law 25** privacy controls: consent tracking, PII redaction toggle before AI calls, data export, and cascading account deletion.

### 3.2 Professional Profile & Preferences
- Contact details, professional summary, normalized skills (with proficiency & evidence), work experience, education, and certifications.
- Career preferences: target job titles, preferred locations, work mode (`remote` / `hybrid` / `on-site`), seniority level, and search settings.
- Reusable across job matching, resume tailoring, cover-letter drafting, and career coaching.

### 3.3 Resume Management & Analysis
- Upload and manage multiple resume versions (PDF, DOCX, TXT).
- Strict file-type/size validation, private storage outside the public web root, text extraction via pluggable `IResumeParser`, and an editable structured representation.
- Gemini AI diagnostic analysis identifying skills, experience themes, strengths, gaps, and recommended improvements. Users can correct extracted data at any time.

### 3.4 Job Discovery
- Search and filter opportunities by title, keywords, skills, location, work arrangement, seniority, and saved status.
- Retains source metadata and a direct link to the original posting (`sourceUrl`).
- Ingests jobs from curated or permitted data sources via pluggable `IJobSource` adapters while respecting source terms and rate limits.

### 3.5 Explainable Job Matching
- Compares a user's profile and active resume against a job description.
- Combines **deterministic weighted scoring** (configurable starting weights: Technical Skills 35%, Relevant Experience 25%, Role Responsibilities 15%, Education/Qualifications 10%, Location/Preferences 10%, Seniority 5%) with **Gemini semantic explanations** (verified strengths, gaps to address, and recommendation rationale).

### 3.6 Resume Optimization (Tailoring Review)
- Generates job-specific tailoring suggestions grounded strictly in the user's verified profile and resume (**no-fabrication guarantee**: never invents employers, dates, qualifications, or achievements).
- Presents a Current vs. Proposed diff where users explicitly **Accept** or **Reject** each suggestion.

### 3.7 Cover-Letter Generation
- Generates a tailored first draft using verified profile data, selected resume, and target job description.
- Supports tone presets, full inline editing, version history, and export—always displaying a clear **"Draft requires review"** notice.

### 3.8 Interview Preparation
- Generates role-specific interview questions, captures practice answers, and provides structured AI feedback across **4 transparent criteria**: Relevance, Clarity & Structure, Completeness, and Concrete Examples.
- Stores past practice sessions so users can revisit questions, answers, and feedback over time.

### 3.9 Application Tracking
- Tracks jobs across 7 lifecycle stages: `interested`, `preparing`, `applied`, `interview`, `offer`, `rejected`, and `withdrawn`.
- Supports both **Board** (Kanban) and **Table** views, plus a dedicated Application Detail page for notes, application dates, follow-up reminders, activity timeline, and attached tailored resume/cover letter.

### 3.10 AI Career Coach
- Conversational assistant for career planning, skill-gap exploration, resume feedback, and interview strategy.
- Lets users select which profile/resume context to include, supports multiple conversation threads, and displays a clear uncertainty/verification disclaimer.

### 3.11 Dashboard & Analytics
- **New-user Onboarding Dashboard:** Guides first-time users through a 4-step setup checklist (Account & Law 25 consent → Import CV → Set Preferences → Track First Application).
- **Active Workspace Dashboard:** Summarizes active applications, interview stage rate, average match score, saved roles, top AI-matched roles, upcoming follow-ups, resume readiness, and pipeline analytics (applications by stage & weekly response-rate trends).

---

## 4. End-to-End User Journey & Post-Login Onboarding Flow

```mermaid
flowchart TD
    Start(["User Signs In or Registers (Email / Google / GitHub)"]) --> HasData{"Has Profile & Uploaded Resume?"}

    HasData -- "No (New User)" --> Onboard["Onboarding Dashboard (/dashboard — 4-Step Checklist)"]
    Onboard --> Step1["1. Upload / Import First CV (/resumes/import)"]
    Step1 --> Step2["2. Live Extraction & AI Diagnostic Analysis (/resumes)"]
    Step2 --> Step3["3. Review Extracted Data & Complete Profile/Preferences (/profile)"]

    HasData -- "Yes (Returning User)" --> Dash["Active Career Overview (/dashboard)"]
    Step3 --> Dash

    Dash --> Discover["Search & Filter Jobs (/jobs)"]
    Discover --> JobDetail["Inspect Full Job & Explainable 6-Factor Match (/jobs/:id)"]
    JobDetail --> SaveOrApply{"Promising Role?"}
    SaveOrApply -- "Save for later" --> Saved["Bookmark Role (SavedJob)"]
    SaveOrApply -- "Apply" --> Tailor["Tailor Resume (Grounded Diff Review) & Draft Cover Letter"]
    Tailor --> Track["Track Application Pipeline & Set Follow-Up Reminders (/applications)"]
    Track --> Prep["Practice Role-Specific Interviews & Consult AI Coach (/interview-prep, /career-coach)"]
    Prep --> Analytics["Review Pipeline Trends & Refine Strategy (/dashboard)"]
```
