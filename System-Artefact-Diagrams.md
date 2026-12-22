# System Artefact Diagrams

This page consolidates all system artefact diagrams for **CareerPilot AI**:
1. Use Case Diagram
2. Domain Model Diagram
3. System Sequence Diagrams (SSDs)
4. Application & Resume State Diagrams

---
## Use Case Diagram â€” CareerPilot AI

This diagram captures the functional scope of **CareerPilot AI** across all 11 functional modules, showing primary actors, external systems, and core use cases.

```mermaid
flowchart LR
    %% Actors
    Guest(["Unauthenticated User"])
    Seeker(["Job Seeker"])
    Scheduler(["Background Scheduler / Task Runner"])
    Gemini(["Google Gemini API"])
    JobSources(["Permitted External Job Sources"])
    OAuth(["OAuth Providers (Google / GitHub)"])

    %% System Boundary
    subgraph System["CareerPilot AI Platform"]
        direction TB

        subgraph AuthMod["3.1 Authentication, Account & UI Preferences"]
            UC_Reg["Register Account"]
            UC_Login["Log In / Refresh Session"]
            UC_OAuth["Sign In / Register via OAuth (Google / GitHub)"]
            UC_Logout["Log Out"]
            UC_Reset["Reset Password"]
            UC_Settings["Manage Account & Privacy Settings (Law 25)"]
            UC_Lang["Switch Language (EN / FR, Browser Default -> EN)"]
            UC_Theme["Switch Theme (Light / Dark, Browser Default)"]
        end

        subgraph ProfileMod["3.2 Profile & Preferences"]
            UC_Profile["Manage Professional Profile (Experience, Education, Skills)"]
            UC_Prefs["Configure Career Preferences"]
        end

        subgraph ResumeMod["3.3 & 3.6 Resume Management & Optimization"]
            UC_Upload["Upload & Manage Multiple Resumes"]
            UC_Extract["Extract & Edit Structured Resume Data"]
            UC_Analyze["Run AI Resume Analysis"]
            UC_Optimize["Generate & Review Tailored Resume Suggestions"]
        end

        subgraph JobMod["3.4 & 3.5 Job Discovery & Matching"]
            UC_Ingest["Ingest Jobs from Permitted Sources"]
            UC_Search["Search & Filter Jobs"]
            UC_ViewJob["View Job Details & Source Link"]
            UC_Match["Evaluate Explainable Job Match Score"]
            UC_SaveJob["Save / Unsave Job"]
        end

        subgraph AppMod["3.7 & 3.9 Cover Letters & Application Tracking"]
            UC_Cover["Generate & Edit Tailored Cover Letter"]
            UC_Track["Track Application Lifecycle & Notes"]
            UC_Remind["Manage Follow-Up Reminders"]
        end

        subgraph CoachMod["3.8 & 3.10 Interview Prep & Career Coach"]
            UC_IntGen["Generate Role-Specific Interview Questions"]
            UC_IntPrac["Submit Practice Answers & Review Feedback"]
            UC_Coach["Chat with AI Career Coach"]
        end

        subgraph DashMod["3.11 Dashboard & Analytics"]
            UC_Dash["View Career Dashboard & Trends"]
        end
    end

    %% Guest Associations
    Guest --> UC_Reg
    Guest --> UC_Login
    Guest --> UC_OAuth
    Guest --> UC_Reset
    Guest --> UC_Lang
    Guest --> UC_Theme

    %% Job Seeker Associations
    Seeker --> UC_Logout
    Seeker --> UC_Settings
    Seeker --> UC_Lang
    Seeker --> UC_Theme
    Seeker --> UC_Profile
    Seeker --> UC_Prefs
    Seeker --> UC_Upload
    Seeker --> UC_Extract
    Seeker --> UC_Analyze
    Seeker --> UC_Optimize
    Seeker --> UC_Search
    Seeker --> UC_ViewJob
    Seeker --> UC_Match
    Seeker --> UC_SaveJob
    Seeker --> UC_Cover
    Seeker --> UC_Track
    Seeker --> UC_Remind
    Seeker --> UC_IntGen
    Seeker --> UC_IntPrac
    Seeker --> UC_Coach
    Seeker --> UC_Dash

    %% Scheduler Associations
    Scheduler --> UC_Ingest
    Scheduler --> UC_Remind

    %% External System Associations
    UC_Analyze --> Gemini
    UC_Optimize --> Gemini
    UC_Match --> Gemini
    UC_Cover --> Gemini
    UC_IntGen --> Gemini
    UC_IntPrac --> Gemini
    UC_Coach --> Gemini
    UC_Ingest --> JobSources
    UC_OAuth --> OAuth

    %% Key Include / Extend Relationships
    UC_Upload -. "Â«includeÂ»" .-> UC_Extract
    UC_ViewJob -. "Â«extendÂ»" .-> UC_Match
    UC_ViewJob -. "Â«extendÂ»" .-> UC_SaveJob
    UC_ViewJob -. "Â«extendÂ»" .-> UC_Optimize
    UC_ViewJob -. "Â«extendÂ»" .-> UC_Cover
    UC_IntPrac -. "Â«includeÂ»" .-> UC_IntGen
```

## Actor Summary

| Actor | Role |
| :--- | :--- |
| **Unauthenticated User** | Registers a new account, logs in, or requests a password reset. |
| **Job Seeker** | Authenticated primary user managing profile, resumes, job search, matching, applications, cover letters, interview practice, and career coaching. |
| **Background Scheduler / Task Runner** | Executes asynchronous/scheduled tasks such as permitted job imports, resume analysis jobs, and reminder delivery. |
| **Google Gemini API** | Hosted AI provider invoked strictly from the backend for structured resume analysis, match explanations, drafting, interview evaluation, and coaching. |
| **Permitted External Job Sources** | Curated or authorized job data feeds ingested while respecting terms of service and rate limits. |
| **OAuth Providers (Google / GitHub)** | Pluggable external identity providers enabling one-click sign-in and account registration. |


---

## Domain Model Diagram â€” CareerPilot AI

This conceptual domain model represents the core business entities, their attributes, and relationships across the CareerPilot AI problem space (derived from Section 8 of the platform specification).

```mermaid
classDiagram
    direction TB

    class User {
        +id
        +email
        +passwordHash
        +accountStatus
        +preferredLocale
        +preferredTheme
        +createdAt
        +updatedAt
    }

    class OAuthAccount {
        +provider
        +providerAccountId
        +email
        +linkedAt
    }

    class UserProfile {
        +fullName
        +summary
        +phone
        +location
        +websiteUrl
        +linkedinUrl
    }

    class CareerPreference {
        +targetRoles
        +preferredLocations
        +workMode
        +seniorityLevel
        +minSalary
        +searchSettings
    }

    class Skill {
        +name
        +normalizedName
        +category
    }

    class UserSkill {
        +proficiencyLevel
        +yearsOfExperience
        +evidence
    }

    class Experience {
        +company
        +title
        +location
        +startDate
        +endDate
        +isCurrent
        +description
    }

    class Education {
        +institution
        +degree
        +fieldOfStudy
        +startDate
        +endDate
        +description
    }

    class Resume {
        +originalFileName
        +mimeType
        +fileSize
        +storageKey
        +extractedText
        +structuredData
        +version
        +processingStatus
    }

    class ResumeAnalysis {
        +detectedSkills
        +experienceThemes
        +strengths
        +gaps
        +recommendations
        +analyzedAt
    }

    class Job {
        +title
        +company
        +description
        +location
        +workMode
        +seniorityLevel
        +sourceName
        +sourceUrl
        +postedAt
    }

    class JobSkill {
        +requirementLevel
    }

    class JobMatch {
        +overallScore
        +skillsScore
        +experienceScore
        +educationScore
        +responsibilitiesScore
        +preferenceScore
        +seniorityScore
        +explanation
        +calculationVersion
    }

    class SavedJob {
        +savedAt
        +notes
    }

    class Application {
        +status
        +appliedAt
        +notes
        +followUpAt
        +updatedAt
    }

    class CoverLetter {
        +tone
        +draftContent
        +editedContent
        +version
        +isReviewed
    }

    class InterviewSession {
        +roleTitle
        +status
        +overallSummary
        +startedAt
    }

    class InterviewQuestion {
        +questionText
        +category
        +userAnswer
        +relevanceFeedback
        +clarityFeedback
        +completenessFeedback
        +examplesFeedback
    }

    class CareerConversation {
        +title
        +contextSnapshot
        +createdAt
    }

    class CareerMessage {
        +senderRole
        +content
        +metadata
        +createdAt
    }

    class Notification {
        +type
        +title
        +message
        +scheduledFor
        +readAt
    }

    %% User & Profile relationships
    User "1" -- "0..*" OAuthAccount : authenticates via
    User "1" -- "0..1" UserProfile : owns
    User "1" -- "0..1" CareerPreference : configures
    User "1" -- "0..*" Experience : has
    User "1" -- "0..*" Education : has
    User "1" -- "0..*" UserSkill : possesses
    Skill "1" -- "0..*" UserSkill : catalogued as

    %% Resume relationships
    User "1" -- "0..*" Resume : uploads
    Resume "1" -- "0..*" ResumeAnalysis : produces

    %% Job & Matching relationships
    Job "1" -- "0..*" JobSkill : requires
    Skill "1" -- "0..*" JobSkill : referenced by
    User "1" -- "0..*" JobMatch : receives
    Job "1" -- "0..*" JobMatch : evaluated in
    Resume "0..1" -- "0..*" JobMatch : matched using

    %% Saved Jobs, Applications, Cover Letters
    User "1" -- "0..*" SavedJob : bookmarks
    Job "1" -- "0..*" SavedJob : bookmarked in
    User "1" -- "0..*" Application : tracks
    Job "1" -- "0..*" Application : target of
    Resume "0..1" -- "0..*" Application : submitted with
    User "1" -- "0..*" CoverLetter : owns
    Job "0..1" -- "0..*" CoverLetter : tailored for
    Application "0..1" -- "0..*" CoverLetter : attached to

    %% Interview & Coach
    User "1" -- "0..*" InterviewSession : practices in
    Job "0..1" -- "0..*" InterviewSession : based on
    InterviewSession "1" *-- "1..*" InterviewQuestion : contains
    User "1" -- "0..*" CareerConversation : initiates
    CareerConversation "1" *-- "0..*" CareerMessage : contains

    %% Notifications
    User "1" -- "0..*" Notification : receives
    Application "0..1" -- "0..*" Notification : triggers reminder
```

## Key Domain Rules
- **Strict Ownership:** Every private entity (`UserProfile`, `CareerPreference`, `Resume`, `JobMatch`, `SavedJob`, `Application`, `CoverLetter`, `InterviewSession`, `CareerConversation`, `Notification`) is scoped to a single `User`.
- **Shared Reference Entities:** `Skill` and `Job` are shared domain records; user-specific associations (`UserSkill`, `JobMatch`, `SavedJob`, `Application`) link a `User` to them.
- **Human-in-the-Loop Drafting:** `CoverLetter` and `ResumeAnalysis` distinguish AI-generated drafts/recommendations from user-verified edits.
- **Explainable Matching:** `JobMatch` persists both deterministic component scores and semantic explanations along with `calculationVersion` for reproducibility.
- **Localization & Theming:** `User.preferredLocale` (`en` | `fr`, defaulting to browser language with `en` fallback) and `User.preferredTheme` (`system` | `light` | `dark`, defaulting to browser theme) persist user UI preferences across sessions and guide AI output language.


---

## System Sequence Diagrams (SSDs) â€” CareerPilot AI

System Sequence Diagrams treat **CareerPilot AI** as a single black-box system to illustrate external actor interactions, system inputs, and system responses across the end-to-end user journey.

---

## SSD 1: Account Registration, Login & Profile Setup

```mermaid
sequenceDiagram
    actor User as Job Seeker
    participant Sys as :CareerPilot AI System

    User->>Sys: register(email, password, consentAccepted)
    Sys-->>User: accountCreated(userId, accessToken, refreshToken)

    User->>Sys: updateProfile(contactInfo, summary, location)
    Sys-->>User: profileSaved(profile)

    User->>Sys: addExperience(company, title, dates, description)
    Sys-->>User: experienceAdded(experienceId)

    User->>Sys: addEducation(institution, degree, dates)
    Sys-->>User: educationAdded(educationId)

    User->>Sys: updateSkills(skillsWithProficiency)
    Sys-->>User: skillsUpdated(userSkills)

    User->>Sys: updateCareerPreferences(targetRoles, locations, workMode, seniority)
    Sys-->>User: preferencesSaved(preferences)
```

---

## SSD 2: Resume Upload, Extraction & AI Analysis

```mermaid
sequenceDiagram
    actor User as Job Seeker
    participant Sys as :CareerPilot AI System
    participant AI as :Google Gemini API

    User->>Sys: uploadResume(file)
    Sys-->>User: resumeAccepted(resumeId, status="extracting")

    Note over Sys: Validates file type/size, stores privately,<br/>and extracts raw text

    User->>Sys: getResume(resumeId)
    Sys-->>User: resumeDetails(extractedText, structuredData, status="extracted")

    User->>Sys: requestResumeAnalysis(resumeId)
    Sys->>AI: analyzeResume(sanitizedResumeText, schema)
    AI-->>Sys: structuredAnalysis(skills, themes, strengths, gaps, recommendations)
    Sys-->>User: analysisResult(analysisId, findings, recommendations)

    User->>Sys: correctExtractedResumeData(resumeId, correctedFields)
    Sys-->>User: resumeUpdated(resumeId, version)
```

---

## SSD 3: Job Discovery, Explainable Matching & Saving

```mermaid
sequenceDiagram
    actor User as Job Seeker
    participant Sys as :CareerPilot AI System
    participant AI as :Google Gemini API

    User->>Sys: searchJobs(query, skills, location, workMode, seniority, page)
    Sys-->>User: jobList(jobs, paginationMeta)

    User->>Sys: viewJobDetails(jobId)
    Sys-->>User: jobDetails(job, sourceUrl, requiredSkills)

    User->>Sys: evaluateJobMatch(jobId, resumeId)
    Note over Sys: Computes deterministic weighted scores<br/>(skills, experience, education, responsibilities, preferences, seniority)
    Sys->>AI: explainMatch(profileSummary, jobSummary, componentScores)
    AI-->>Sys: matchExplanation(strengths, gaps, recommendationSummary)
    Sys-->>User: jobMatchReport(overallScore, componentBreakdown, explanation)

    User->>Sys: saveJob(jobId)
    Sys-->>User: jobSaved(savedJobId)
```

---

## SSD 4: Resume Optimization & Cover Letter Generation

```mermaid
sequenceDiagram
    actor User as Job Seeker
    participant Sys as :CareerPilot AI System
    participant AI as :Google Gemini API

    User->>Sys: requestResumeOptimization(resumeId, jobId)
    Sys->>AI: generateResumeSuggestions(verifiedResume, jobDescription)
    AI-->>Sys: groundedSuggestions(suggestedEdits, rationale)
    Sys-->>User: optimizationSuggestions(suggestions, disclaimer="Review before applying")

    User->>Sys: acceptSelectedSuggestions(resumeId, acceptedIds)
    Sys-->>User: updatedResumeDraft(resumeId, newVersion)

    User->>Sys: generateCoverLetter(jobId, resumeId, tone)
    Sys->>AI: draftCoverLetter(verifiedProfile, resume, jobDescription, tone)
    AI-->>Sys: coverLetterDraft(text)
    Sys-->>User: coverLetterCreated(coverLetterId, draftText, isReviewed=false)

    User->>Sys: updateCoverLetter(coverLetterId, editedContent, isReviewed=true)
    Sys-->>User: coverLetterSaved(coverLetterId, version)
```

---

## SSD 5: Application Tracking, Interview Prep & AI Career Coach

```mermaid
sequenceDiagram
    actor User as Job Seeker
    participant Sys as :CareerPilot AI System
    participant AI as :Google Gemini API

    %% Application Tracking
    User->>Sys: createApplication(jobId, resumeId, coverLetterId, status="applied")
    Sys-->>User: applicationCreated(applicationId)

    User->>Sys: updateApplicationStatus(applicationId, status="interview", followUpDate, notes)
    Sys-->>User: applicationUpdated(application, reminderScheduled)

    %% Interview Preparation
    User->>Sys: startInterviewSession(jobId)
    Sys->>AI: generateInterviewQuestions(jobDescription, profileContext)
    AI-->>Sys: roleSpecificQuestions(questions)
    Sys-->>User: interviewSessionStarted(sessionId, questions)

    User->>Sys: submitInterviewAnswers(sessionId, answers)
    Sys->>AI: evaluateAnswers(questions, answers, rubric)
    AI-->>Sys: structuredFeedback(relevance, clarity, completeness, examples)
    Sys-->>User: interviewFeedback(sessionId, feedbackReport)

    %% AI Career Coach
    User->>Sys: sendCareerCoachMessage(conversationId, message, includeProfileContext)
    Sys->>AI: generateCoachingReply(conversationHistory, selectedProfileContext, message)
    AI-->>Sys: coachResponse(guidance, verificationNotes)
    Sys-->>User: messageReply(messageId, coachResponse)
```


---

## State Diagrams â€” CareerPilot AI

These state diagrams define the valid lifecycle states and transitions for **Applications** and **Resume Processing** (used to drive validation rules and unit tests in Vitest).

---

## 1. Application Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> interested : Save / start tracking job

    interested --> preparing : Start tailoring resume or cover letter
    interested --> applied : Submit application directly
    interested --> withdrawn : User loses interest

    preparing --> applied : Submit application
    preparing --> withdrawn : Cancel preparation

    applied --> interview : Receive interview invitation
    applied --> rejected : Receive rejection
    applied --> withdrawn : Withdraw application

    interview --> interview : Additional interview round
    interview --> offer : Receive job offer
    interview --> rejected : Rejected after interview
    interview --> withdrawn : Withdraw from process

    offer --> withdrawn : Decline offer
    offer --> [*] : Accept offer (closed)

    rejected --> [*]
    withdrawn --> interested : Re-open opportunity
    withdrawn --> [*]
```

---

## 2. Resume Processing State Diagram

```mermaid
stateDiagram-v2
    [*] --> uploaded : File validated & saved privately

    uploaded --> extracting : Start text extraction
    extracting --> extracted : Text & structure extracted
    extracting --> extraction_failed : Corrupted / unreadable file

    extracted --> analyzing : User triggers Gemini analysis
    extracted --> extracted : User manually edits extracted data

    analyzing --> analyzed : Schema-validated AI response saved
    analyzing --> analysis_failed : Gemini timeout / invalid response

    analysis_failed --> analyzing : Retry analysis
    extraction_failed --> [*] : User deletes & re-uploads

    analyzed --> analyzing : Re-analyze after user edits
    analyzed --> [*] : Resume deleted
```

