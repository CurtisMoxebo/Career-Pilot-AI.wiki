# Mockups & Design System

## 1. Design System — Sapphire Obsidian

CareerPilot AI uses the **Sapphire Obsidian** editorial architectural design system: crisp alabaster surfaces in Light Mode, deep midnight-slate neutrals in Dark Mode, anchored by a **Sapphire Blue** primary (`#1D4ED8`) and restrained **Brushed Brass** accents (`#CA8A04`) for AI insights and high-priority indicators.

- **Figma Project:** [CareerPilotAi in Figma](https://www.figma.com/design/4rcNdIQK8b3dkzPEARj4VX/CareerPilotAi?node-id=9-3)
- **Full Coverage:** 16 screen families × 4 responsive/theme variants (`Desktop Light`, `Desktop Dark`, `Mobile Light`, `Mobile Dark`) = **64 screen mockups** + brand logo.

<p align="center">
  <img src="assets/mockups/careerpilot_ai_logo.jpeg" alt="CareerPilot AI Logo" width="180" />
</p>

### Core Design Tokens

| Category | Light Mode | Dark Mode | Usage |
| :--- | :--- | :--- | :--- |
| **Primary** | `#0037B0` (Container `#1D4ED8`) | `#B7C4FF` (Container `#1D4ED8`) | Primary buttons, active navigation, strong match bars |
| **Secondary (Brass)** | `#805600` (Container `#FEB63C`) | `#FFBA46` (Container `#C68700`) | AI coach insights, interview badges, highlights |
| **Background / Surface** | `#FAF8FF` / `#FFFFFF` | `#11131B` / `#1E1F27` | Page canvas and tonal card layers |
| **Text (`on-surface`)** | `#1A1B23` (Muted `#434655`) | `#E2E1ED` (Muted `#C4C5D7`) | High-contrast readable body & headings |
| **Error / Alert** | `#BA1A1A` | `#FFB4AB` | Validation, destructive actions, match gaps |

### Typography & Layout
- **Display & Page Titles:** `Instrument Serif` (editorial warmth & clarity)
- **UI Body, Controls & Navigation:** `Instrument Sans` (dense job specs & forms)
- **Metrics, Scores & Dates:** `Spline Sans Mono` with `tabular-nums` (match percentages, ATS scores, timestamps)
- **Desktop Layout:** Asymmetric Command Center — fixed `240px` left navigation rail + fluid `1280px` max-width workspace on a 12-column grid (`24px` gutters, `4px` base spacing step).
- **Mobile Layout:** Single-column stack with compact header (`Notifications`, `EN/FR`, `Theme`) and persistent 5-tab bottom navigation (`Home`, `Jobs`, `Pipeline`, `Coach`, `More`).
- **Theming & i18n:** Defaults to user's browser `prefers-color-scheme` and browser language (`en`/`fr`, fallback `en`), with instant header controls and persisted user overrides.

---

## 2. Screen Inventory (16 Families × 4 Variants)

| # | Screen Family | Route | Desktop Light/Dark | Mobile Light/Dark |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Login & Register (Email + Google/GitHub OAuth) | `/login`, `/register` | ✅ | ✅ |
| 2 | Forgot & Reset Password | `/forgot-password`, `/reset-password` | ✅ | ✅ |
| 3 | Onboarding Dashboard (New User 4-Step Checklist) | `/dashboard` (empty) | ✅ | ✅ |
| 4 | Active Dashboard & Pipeline Analytics | `/dashboard` | ✅ | ✅ |
| 5 | Import CV (Upload / Paste / LinkedIn PDF + Law 25 PII) | `/resumes/import` | ✅ | ✅ |
| 6 | CV Processing (Live Extraction Pipeline) | `/resumes/:id/processing` | ✅ | ✅ |
| 7 | Resumes & AI Analysis (Editable Structured Resume + Gaps) | `/resumes` | ✅ | ✅ |
| 8 | Resume Tailoring Review (Grounded Diff + Accept/Reject) | `/resumes/:id/tailor` | ✅ | ✅ |
| 9 | Job Discovery & Explainable Match | `/jobs` | ✅ | ✅ |
| 10 | Full Job Detail (6-Factor Match + Original Posting) | `/jobs/:id` | ✅ | ✅ |
| 11 | Cover Letter Generator & Editor (Tone + Version History) | `/cover-letters/:id` | ✅ | ✅ |
| 12 | Application Pipeline (Board/Table + 7 Stages) | `/applications` | ✅ | ✅ |
| 13 | Application Detail (Notes, Timeline & Attached Docs) | `/applications/:id` | ✅ | ✅ |
| 14 | Interview Prep (4-Criteria Rubric + Past Sessions) | `/interview-prep` | ✅ | ✅ |
| 15 | AI Career Coach (Threads, Context Selector & Disclaimer) | `/career-coach` | ✅ | ✅ |
| 16 | Profile & Settings (CRUD, OAuth, Theme, Law 25 Export/Delete) | `/profile`, `/settings` | ✅ | ✅ |

---

## 3. Visual Mockup Gallery

### Authentication & Onboarding

| Login & Register | Forgot & Reset Password | Onboarding Dashboard |
| :---: | :---: | :---: |
| ![Login & Register](assets/mockups/login_register_desktop_light.png) | ![Forgot & Reset Password](assets/mockups/forgot_reset_password_desktop_light.png) | ![Onboarding Dashboard](assets/mockups/onboarding_dashboard_desktop_light.png) |

### Dashboard (Light, Dark & Mobile Themes)

| Dashboard (Desktop Light) | Dashboard (Desktop Dark) | Dashboard (Mobile Dark) |
| :---: | :---: | :---: |
| ![Dashboard Light](assets/mockups/dashboard_desktop_light.png) | ![Dashboard Dark](assets/mockups/dashboard_desktop_dark.png) | ![Dashboard Mobile Dark](assets/mockups/dashboard_mobile_dark.png) |

### Resume Management, Processing & Tailoring

| Import CV (Law 25 PII Toggle) | CV Processing Pipeline | Resumes & AI Analysis | Resume Tailoring Review |
| :---: | :---: | :---: | :---: |
| ![Import CV](assets/mockups/import_cv_desktop_light.png) | ![CV Processing](assets/mockups/cv_processing_desktop_light.png) | ![Resumes & AI Analysis](assets/mockups/resumes_ai_analysis_desktop_light.png) | ![Resume Tailoring](assets/mockups/resume_tailoring_review_desktop_light.png) |

### Job Discovery, Explainable Matching & Cover Letters

| Job Discovery & Match | Full Job Detail | Job Discovery (Mobile) | Cover Letter Generator |
| :---: | :---: | :---: | :---: |
| ![Job Discovery](assets/mockups/job_discovery_match_desktop_light.png) | ![Full Job Detail](assets/mockups/full_job_detail_desktop_light.png) | ![Job Discovery Mobile](assets/mockups/job_discovery_match_mobile_light.png) | ![Cover Letter](assets/mockups/cover_letter_generator_desktop_light.png) |

### Application Pipeline, Interview Prep, Career Coach & Profile

| Application Pipeline | Application Detail | Interview Prep | AI Career Coach | Profile & Settings |
| :---: | :---: | :---: | :---: | :---: |
| ![Application Pipeline](assets/mockups/application_pipeline_desktop_light.png) | ![Application Detail](assets/mockups/application_detail_desktop_light.png) | ![Interview Prep](assets/mockups/interview_prep_desktop_light.png) | ![AI Career Coach](assets/mockups/ai_career_coach_desktop_light.png) | ![Profile & Settings](assets/mockups/profile_settings_desktop_light.png) |
