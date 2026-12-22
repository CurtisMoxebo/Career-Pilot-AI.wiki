# CareerPilot AI — Project Wiki

**AI-Powered Job Search and Career Assistant**

Welcome to the official documentation wiki for **CareerPilot AI** — a portfolio-quality, full-stack career management workspace designed to help job seekers organize their search, evaluate job fit with explainable matching, tailor resumes and cover letters without fabricating facts, track applications, and prepare for interviews.

---

## Quick Navigation

| Section | Description |
| :--- | :--- |
| [Product Overview & Modules](Product-Overview-and-Modules) | Executive summary, vision, goals, all 11 functional modules, and the end-to-end user & onboarding journey. |
| [User Personas](User-Personas) | Target user profiles, pain points, goals, and key journeys. |
| [Tech Stack & Engineering Standards](Tech-Stack-and-Engineering-Standards) | Core technologies, reusability/zero-hardcoding rules, pluggable architecture, EN/FR i18n, and Light/Dark theming. |
| [Architectural Decisions (ADRs)](Architectural-Decisions) | Documented architectural decisions, rationale, and trade-offs. |
| [System Artefact Diagrams](System-Artefact-Diagrams) | Use Case, Domain Model, System Sequence Diagrams (SSDs), State Machines, and Onboarding Flow. |
| [Architecture Diagrams](Architecture-Diagrams) | System Architecture, MariaDB/Prisma ERD, Backend Class/Interface Diagram, Detailed Sequence Diagrams, and Deployment/CI. |
| [API & Database Specification](API-and-Database-Specification) | REST API endpoints, response envelopes, i18n error codes, and relational ownership rules. |
| [Mockups & Design System](Mockups-and-Design-System) | **Sapphire Obsidian** design tokens, typography, Figma link, and full desktop/mobile mockup gallery. |
| [Security, Privacy, Testing & Roadmap](Security-Privacy-Testing-and-Roadmap) | Security controls, Responsible AI, Quebec Law 25, Vitest strategy, Docker/IIS deployment, and 3-phase roadmap. |

---

## At a Glance

- **Frontend:** React, TypeScript, Tailwind CSS (Light/Dark themes, English/French i18n)
- **Backend:** Node.js, Express, TypeScript (Pluggable Modular Monolith)
- **Database & ORM:** MariaDB + Prisma
- **AI Integration:** Google Gemini API via server-side `IAIProvider` *(no local AI runtime or vector DB for MVP)*
- **Authentication:** Email/Password + Pluggable Google & GitHub OAuth 2.0 (JWT + rotating refresh tokens)
- **Testing & Delivery:** Vitest, OpenAPI/Swagger, Docker (dev/CI), GitHub Actions CI/CD, hosted on **Windows Server 2022 (local home server) + IIS Reverse Proxy**
