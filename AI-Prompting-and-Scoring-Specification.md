# AI Prompting, Output Schemas & Match Scoring Specification

This page defines the deterministic scoring model (`MatchScoringEngine`), structured AI contracts (`IAIProvider`), PII redaction rules, and guardrails for all **Google Gemini API** workflows.

---

## 1. Hybrid Explainable Job Matching (`MatchScoringEngine`)

Job matching separates **deterministic, repeatable scoring** from **AI semantic explanation**:

$$\text{OverallScore} = \sum_{i=1}^{6} w_i \cdot s_i$$

All weights $w_i$ are stored in `AppConfig` (never hardcoded) and treated as configurable product assumptions rather than validated hiring science:

| Dimension | Default Weight ($w_i$) | Deterministic Signal ($s_i \in [0, 100]$) |
| :--- | :---: | :--- |
| **Technical Skills** | `35%` | Overlap between normalized `UserSkill` and `JobSkill` (weighted by `REQUIRED` vs `PREFERRED` + proficiency) |
| **Relevant Experience** | `25%` | Years of relevant experience and title/domain alignment from `Experience` entries |
| **Role Responsibilities** | `15%` | Structured keyword & action-theme overlap between resume text and job responsibilities |
| **Education & Qualifications** | `10%` | Degree / certification alignment with job requirements |
| **Location & Preferences** | `10%` | Alignment with `CareerPreference` (`workMode`, `preferredLocations`, salary range) |
| **Seniority Fit** | `5%` | Alignment between user target `seniorityLevel` and job seniority |

- Every saved `JobMatch` records `overallScore`, `componentScores` (JSON), `explanation`, and `calculationVersion` (e.g., `v1.0.0`) so historical scores remain explainable if weights evolve.
- **Fairness Rule:** Protected or sensitive personal attributes (age, gender, ethnicity, marital status, etc.) are strictly excluded from scoring and prompts.

---

## 2. `IAIProvider` Contract & Resilience

```ts
export interface IAIProvider {
  generateStructured<T>(prompt: StructuredPrompt, schema: ZodSchema<T>, locale: Locale): Promise<T>;
  generateText(prompt: TextPrompt, locale: Locale): Promise<AIResponse>;
}
```

- **Server-Only Credentials:** `GEMINI_API_KEY` is read strictly on the backend.
- **Locale Propagation:** Every call receives the resolved user `locale` (`en` | `fr`) and instructs the model to respond in that language.
- **Schema Validation:** Every structured response is parsed and validated against a Zod schema before saving to MariaDB; malformed JSON triggers a controlled retry or returns a typed `AI_INVALID_RESPONSE` error code.
- **Timeouts & Retries:** Configurable `AI_TIMEOUT_MS` (default `20000ms`) and exponential backoff `AI_MAX_RETRIES` (default `2`) for transient 429/5xx provider errors.

---

## 3. PII Redaction Before AI Calls (Law 25)

When a user enables **"Strip personal contact details before AI parsing (Law 25)"** (enabled by default):
- Email addresses, phone numbers, street addresses, and personal URLs are masked with placeholders (`[EMAIL_REDACTED]`, `[PHONE_REDACTED]`, `[ADDRESS_REDACTED]`) in a reusable sanitizer utility before text is sent to `IAIProvider`.
- Only the minimum required resume/profile context for the specific workflow is transmitted.

---

## 4. Structured AI Workflows & Output Schemas

### 4.1 Resume Diagnostic Analysis (`POST /api/resumes/:id/analyze`)
- **Rule:** Separate factual extraction from subjective recommendations; allow user edits.
- **Output Schema:**
  ```json
  {
    "detectedSkills": ["TypeScript", "React", "Node.js"],
    "experienceThemes": ["Design Systems", "Frontend Performance"],
    "strengths": ["Clear chronological progression", "..."],
    "gaps": ["Missing GraphQL schema federation metrics"],
    "recommendations": ["Quantify mentored team size if applicable"]
  }
  ```

### 4.2 Explainable Match Rationale (`POST /api/jobs/:id/match`)
- **Input:** Sanitized profile/resume summary, job summary, and pre-computed `componentScores`.
- **Output Schema:**
  ```json
  {
    "summary": "Strong 94% match driven by TypeScript & React architecture...",
    "verifiedStrengths": ["6+ years TypeScript & React state sync"],
    "gapsToAddress": ["GraphQL schema federation (not on resume)"]
  }
  ```

### 4.3 Grounded Resume Tailoring (`POST /api/resumes/:id/tailor`)
- **Strict Grounding Guardrail:** *"Every suggestion MUST cite existing verified experience from the user's resume or profile. NEVER invent employers, dates, titles, degrees, or unverified metrics."*
- **Output Schema:** Array of `{ section, rationale, currentText, proposedText, groundedSource }`.

### 4.4 Cover Letter Drafting (`POST /api/cover-letters/generate`)
- **Input:** Verified profile facts, active resume, job description, selected `tone`, and `locale`.
- **Rule:** Always saved with `isReviewed = false` and displayed with a prominent **"Draft requires review"** banner.

### 4.5 Interview Prep & 4-Criteria Rubric (`POST /api/interviews/:id/answers`)
- **Output Schema per Question:**
  ```json
  {
    "overallScore": 8.6,
    "criteria": {
      "relevance": 9,
      "clarityAndStructure": 9,
      "completeness": 8,
      "concreteExamples": 7
    },
    "feedbackSummary": "Strong architectural framing. Add one specific latency benchmark..."
  }
  ```

### 4.6 AI Career Coach (`POST /api/career-coach/messages`)
- **Rule:** Grounded in user-selected profile/resume context; constrained to constructive career guidance; avoids presenting uncertain market/salary claims as absolute facts and surfaces a clear verification disclaimer in the UI.
