# myBusiness.md --- SarkariPath Product & Engineering Requirements

**Document type:** Product Requirements Document (PRD) + Software
Requirements Specification (SRS) + Low-Level Design (LLD)\
**Version:** 1.0\
**Status:** Draft for discovery and MVP planning\
**Product working name:** SarkariPath (name and domain availability must
be checked before use)\
**Business model:** Independent private government-job discovery,
preparation and applicant-assistance platform\
**Primary market:** India\
**Prepared for:** Founder and end-to-end engineering implementation

------------------------------------------------------------------------

## 0. Important product, legal and trust boundaries

SarkariPath is a **private, independent information and preparation
platform**. It is not a government department, recruitment board,
examination authority, or government-authorized application portal
unless a specific written authorization is obtained.

The product must never: - Copy or imitate a government website,
government seal, State Emblem, recruitment-board logo, official
letterhead, or official visual identity in a way that suggests
government affiliation. - Use wording such as "official government
portal", "government-approved", or "authorized application centre"
unless documented authorization permits it. - Tell users that paying
SarkariPath submits an official recruitment application. - Collect an
official recruitment/examination fee on behalf of a government body
without explicit authorization and a verified payment arrangement. -
Invent vacancies, deadlines, eligibility rules, exam dates, results,
admit cards, or official notices. - Guarantee a government job,
selection, examination result, or application acceptance. - Scrape
websites in breach of their terms, access controls, or applicable law.

Every public page must clearly identify the operator as a private
platform and link users to the original official recruitment notice and
official application destination.

**Required disclaimer (show in footer, About page, job detail pages and
payment-related screens):**

> SarkariPath is an independent private information and exam-preparation
> platform. It is not affiliated with, endorsed by, or operated by any
> government department or recruitment authority. Vacancy details are
> provided for information and should be verified from the relevant
> official notification. Official applications and recruitment fees must
> be completed through the authorized official channel unless a
> separately disclosed, legally authorized service is expressly stated.

Before launch, obtain Indian legal advice on brand/name use, consumer
protection, privacy and data protection, intermediary obligations if
applicable, copyright/database rights, advertising, tax/GST, payment
gateway terms, and any application-assistance service. The disclaimer
does not replace legal compliance.

------------------------------------------------------------------------

# PART A --- PRODUCT OVERVIEW

## 1. Product vision

Help Indian government-job aspirants discover relevant vacancies,
understand eligibility and deadlines, prepare for examinations, organize
application documents, and access trustworthy information in one
easy-to-use platform.

### 1.1 Problem statement

Applicants often need to: - Search multiple recruitment-board and
government websites. - Understand lengthy notifications and eligibility
rules. - Track opening dates, closing dates, exam dates and updates. -
Know which documents are required. - Compare vacancies against their
education, age and preferences. - Prepare for exams using mock tests and
previous papers. - Avoid misleading websites, outdated information and
unofficial payment requests.

### 1.2 Proposed solution

A responsive web application with: 1. Verified job discovery and
filtering. 2. Clear job detail pages with source citations and official
links. 3. A rules-based eligibility checker with transparent
assumptions. 4. Saved jobs, reminders and deadline tracking. 5. Document
checklists and application-preparation guidance. 6. Mock tests and
learning resources. 7. Optional paid premium features. 8. An admin and
content-verification console. 9. An AI assistant only for explaining
sourced information, with citations and safe fallback to the official
notification.

### 1.3 Product positioning

**Positioning statement:** "A private, easy-to-use platform that helps
candidates discover, understand and prepare for government job
opportunities---with clear links to official sources."

Do not position the product as an official application submission
portal.

## 2. Business goals and non-goals

### Business goals

-   Build trust through accurate, source-linked information.
-   Validate demand with a small MVP before significant spending.
-   Convert a subset of active users to paid preparation or convenience
    services.
-   Develop recurring subscription revenue only after users see
    continuing value.
-   Build a scalable, maintainable product with measurable customer
    outcomes.

### Non-goals for MVP

-   Submitting official recruitment applications on behalf of users.
-   Collecting government application fees.
-   Claiming affiliation with any government authority.
-   Guaranteeing eligibility or selection.
-   Launching every Indian state, department and examination category at
    once.
-   Building microservices or Kubernetes infrastructure before there is
    a real scaling need.
-   Building autonomous agents that submit forms, make payments or
    change candidate data without user confirmation.

## 3. Target users and personas

### Persona A --- First-time aspirant

-   Uses a mobile phone as the primary device.
-   Needs simple language and clear instructions.
-   Wants relevant jobs, eligibility and deadline reminders.
-   May need Hindi or another regional language.

### Persona B --- Repeat government-exam aspirant

-   Tracks several exams at once.
-   Wants saved jobs, filters, mock tests and previous papers.
-   Needs reliable updates and a preparation workflow.

### Persona C --- Working candidate

-   Has limited time.
-   Wants personalized alerts and concise eligibility summaries.
-   Values calendar reminders and a clear application checklist.

### Persona D --- Coaching institute / educator (later B2B)

-   Wants to publish courses or mock tests.
-   Needs learner management and performance reports.
-   Must not imply endorsement by recruitment authorities.

### Persona E --- Content administrator / verifier

-   Reviews job sources and notices.
-   Adds or updates vacancies.
-   Tracks verification status, source URL and change history.
-   Publishes only after review.

## 4. Product principles

1.  **Trust before monetization:** source, date and verification status
    must be visible.
2.  **Official source always wins:** the official notice is
    authoritative.
3.  **No misleading design:** original brand, original logo and clear
    private-platform identity.
4.  **Mobile-first:** the primary candidate experience must work well on
    low-to-mid-range phones.
5.  **Explainable eligibility:** show the rule and data used; never
    present a definitive official decision.
6.  **Privacy by design:** collect only data needed for a clear feature.
7.  **Human review:** AI-generated summaries and extracted vacancy data
    require verification before publication.
8.  **Progressive complexity:** start as a modular monolith; split
    services only when justified.

------------------------------------------------------------------------

# PART B --- INFORMATION ARCHITECTURE AND UI

## 5. Navigation and page map

### Public navigation

-   Home
-   Latest Jobs
-   State Jobs
-   Central Government Jobs
-   By Qualification
-   By Department
-   Exam Calendar
-   Mock Tests
-   Preparation Resources
-   About
-   Contact / Help
-   Sign in
-   Create account

### Candidate navigation (after login)

-   Dashboard
-   Find Jobs
-   Saved Jobs
-   My Eligibility Profile
-   My Reminders
-   My Document Checklist
-   Mock Tests
-   Test Results
-   Premium Membership
-   Notifications
-   Account & Privacy Settings
-   Help & Support

### Admin navigation

-   Admin Overview
-   Job Management
-   Source Registry
-   Verification Queue
-   Categories & Departments
-   Exam Calendar
-   Mock Test Management
-   User Management (restricted)
-   Subscription & Payment Records
-   Support Tickets
-   Content Reports
-   Audit Logs
-   System Settings

## 6. Required pages and UI requirements

### 6.1 Public Home page

**Purpose:** Explain the product, establish trust and help users find
relevant jobs quickly.

**Dashboard/UI sections:** 1. Header with original SarkariPath brand,
navigation, language selector and sign-in. 2. Hero section: - Headline:
"Find government job opportunities and prepare with confidence." -
Search input: job title, department, qualification or state. - Primary
CTA: "Explore latest jobs". - Secondary CTA: "Check eligibility". 3.
Trust strip: - "Independent private information platform". - "Official
source links". - "Last verified" information where available. 4. Latest
verified jobs: - Job title, department, location, qualification, last
date, verification date. - "View details" link. 5. Browse by
qualification. 6. Browse by state and department. 7. Upcoming exam
dates. 8. Preparation / mock test section. 9. How it works. 10. FAQ. 11.
Footer with disclaimer, privacy, terms, contact and correction/report
link.

**Acceptance criteria** - No government logo or imitation of official
portals. - Search works on mobile and desktop. - Every job card links to
an internal detail page. - Every published job detail page displays an
official source. - Expired jobs are visibly labelled and excluded from
default "Open" results.

### 6.2 Candidate Dashboard

**Purpose:** Give signed-in users a personalized summary.

**Desktop layout** - Left sidebar: Dashboard, Find Jobs, Saved Jobs,
Eligibility, Reminders, Documents, Mock Tests, Membership, Settings. -
Top bar: global search, notifications, language, profile menu. - Main
content: greeting, profile completion, recommended jobs, saved jobs,
upcoming deadlines, exam calendar, preparation progress and recent
activity.

**Dashboard cards** 1. Profile completion percentage. 2. Recommended
jobs (based on saved preferences). 3. Closing soon (with date and
source). 4. Saved jobs count. 5. Upcoming exam dates. 6. Pending
document checklist items. 7. Recent mock-test score. 8. Membership
status.

**Mobile layout** - Compact top bar. - Bottom navigation for Dashboard,
Jobs, Saved and Profile. - Cards stacked vertically. - Filters open in a
bottom sheet or dedicated page. - Large tap targets and readable text.

**Acceptance criteria** - Dashboard is personalized only from
user-provided preferences and activity. - Empty states explain how to
get started. - Users can hide or edit preferences. - No sensitive
personal data appears in public URLs or analytics events.

### 6.3 Find Jobs / Search page

Filters: - Keyword - State - Central / State - Department -
Qualification - Job category - Employment type, if reliably available -
Application status: upcoming, open, closed - Closing date range - Age
range, only where sourced and structured reliably

Job card fields: - Title - Recruiting organization - Location -
Qualification - Vacancies, only if verified - Application opening and
closing dates - Verification timestamp - Status badge - Official
notification link indicator

Sort: - Recently verified - Closing soon - Recently published

Do not sort by fabricated popularity or display unsupported vacancy
counts.

### 6.4 Job Detail page

Sections: 1. Job title and recruiting organization. 2. Private-platform
notice. 3. Verification status and "last checked" timestamp. 4. Official
notification source link. 5. Official application link. 6. Key dates. 7.
Vacancy information (if confirmed). 8. Eligibility summary. 9. Education
requirements. 10. Age limits and category relaxations (only as written
in the notice). 11. Application fee (display official fee only when
verified; never collect it unless authorized). 12. Selection process.
13. Required documents. 14. How to apply --- instructions directing the
user to the official destination. 15. FAQs and correction/report action.
16. Related jobs.

**Important:** A summary is informational, not an eligibility guarantee.
Display "Check the official notification before applying."

### 6.5 Eligibility Checker

Inputs (optional and user-controlled): - Date of birth or age on a
specified cutoff date. - Highest qualification. - Subject/stream. -
Passing year. - State / domicile, if relevant. - Category, only if the
user chooses to provide it and the specific notice uses it. - Other
criteria explicitly present in the official notice.

Output: - "Potentially matches", "Does not appear to match", or "More
information needed". - Rules checked. - Missing information. - Relevant
notification section / page reference where available. - Official notice
link. - Explanation that the recruiting authority makes the final
determination.

Do not infer caste, disability, religion or other sensitive attributes.
Do not require such data to browse jobs. If a user chooses to enter
sensitive eligibility information, obtain clear consent, protect it,
minimize retention and provide deletion controls.

### 6.6 Saved Jobs page

-   List saved jobs.
-   Show closing date and status.
-   Remove saved job.
-   Set or remove reminder.
-   Link to official notice.
-   Handle expired/withdrawn jobs.

### 6.7 Reminders and Notifications page

-   Upcoming deadline reminders.
-   Exam-date reminders.
-   User-controlled email notifications.
-   Optional browser notifications after permission.
-   Notification preferences and unsubscribe.
-   Clearly label information updates and their source.

Do not promise SMS/WhatsApp delivery until a compliant provider and
consent flow are configured.

### 6.8 Document Checklist page

-   Generic checklist templates by exam/job type.
-   User can mark items complete.
-   Store checklist status, not document scans, in MVP.
-   If uploads are added later: explicit purpose, private storage,
    access controls, malware scanning, retention and deletion.
-   Never imply that a checklist guarantees acceptance.

### 6.9 Exam Calendar page

-   Calendar and list views.
-   Exam name, date, source and verification timestamp.
-   Filters by state, department and exam category.
-   Distinguish tentative from confirmed dates.
-   Show update history.

### 6.10 Mock Tests page

-   Browse test categories.
-   Test description, question count, duration and price.
-   Start test, resume if permitted, submit and view result.
-   Questions must be original, licensed or otherwise lawfully usable.
-   Do not copy copyrighted question banks without permission.

### 6.11 Test Player page

-   Question navigation.
-   Timer.
-   Mark for review.
-   Save answer state.
-   Submit confirmation.
-   Accessible keyboard and mobile controls.
-   Handle network interruption safely.
-   Clearly state scoring rules before starting.

### 6.12 Test Result page

-   Score and accuracy.
-   Correct / incorrect / unanswered counts.
-   Topic-wise performance, if supported.
-   Explanations and learning recommendations.
-   No unsupported claim that the score predicts government selection.

### 6.13 Pricing / Membership page

Possible plans to test (not final prices): - Free: job discovery, source
links and basic saved jobs. - Premium Monthly: personalized alerts,
advanced filters and enhanced planning tools. - Exam Pack: paid
mock-test package. - Assistance Service: optional, clearly scoped help
preparing information/checklists; not official submission.

Show: - Exact benefits. - Price and billing period. - Taxes where
applicable. - Renewal/cancellation terms. - Refund policy. - Support
contact. - Clear statement that subscription does not include government
application fees.

### 6.14 Checkout and Payment Result pages

-   Checkout must identify the private product/service being purchased.
-   Show amount, taxes, billing period and refund/cancellation terms.
-   Use a compliant payment gateway hosted checkout or approved SDK.
-   Never store card numbers, CVV or UPI PIN.
-   Verify payment status server-to-server using signed gateway
    webhooks.
-   Handle duplicate webhooks idempotently.
-   Provide receipt/invoice as legally required.
-   Payment success must never imply that an official recruitment
    application was submitted.

### 6.15 Account and Privacy Settings

-   Profile and preferences.
-   Change email / password.
-   Notification settings.
-   Download personal data where required.
-   Delete account / request deletion.
-   Consent and privacy notices.
-   Active sessions and logout.
-   Support contact.

### 6.16 About, Contact, Help, Terms and Privacy pages

Required content: - Legal business/operator identity and contact
details. - Independent private-platform disclaimer. - Data use and
retention details. - Terms of service. - Refund and cancellation
policy. - Grievance/contact process as legally applicable. - Content
correction/report mechanism. - Accessibility and language support
statement.

### 6.17 Admin Dashboard

**Top KPI cards** - Total registered users. - Active users (define the
time window). - Published jobs. - Jobs awaiting verification. - Jobs
expiring soon. - Active paid subscriptions. - Successful private-service
payments. - Open support tickets. - Reported content.

**Charts** - New registrations over time. - Active users over time. -
Subscription revenue (net/gross clearly labelled). - Conversion
funnel. - Job views and saves. - Mock-test usage.

**Admin quick actions** - Add job. - Review verification queue. - Update
exam calendar. - Add mock test. - Review user report. - View audit log.

Admin metrics must be derived from actual database events. Do not
display fabricated numbers in production.

### 6.18 Admin Job Management

-   Create draft.
-   Add official source URL and source metadata.
-   Enter structured vacancy details.
-   Attach source document only when legally permitted.
-   Record source publication date and last checked date.
-   Submit for verification.
-   Approve / reject / request correction.
-   Publish / unpublish / mark closed / mark withdrawn.
-   Preserve change history.
-   Never allow one administrator to silently rewrite verified content
    without an audit record.

### 6.19 Verification Queue

Each item must show: - Job draft. - Source URL. - Source organization. -
Source publication date. - Last checked date. - Fields extracted. -
Differences from prior version. - Reviewer notes. - Approve/reject
actions.

For high-risk fields (dates, eligibility, fee, vacancy count, official
link), require human verification before publication.

### 6.20 Support and Content Reports

-   User submits a report about incorrect/outdated information.
-   Ticket number and status.
-   Admin assignment and internal notes.
-   Resolution and user response.
-   Audit trail.

------------------------------------------------------------------------

# PART C --- FUNCTIONAL REQUIREMENTS

## 7. Functional requirements catalogue

Priority: - **P0:** required for MVP launch. - **P1:** important after
initial validation. - **P2:** later enhancement.

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-001                  Public users can browse P0
                          published jobs          

  FR-002                  Users can search by     P0
                          keyword                 

  FR-003                  Users can filter by     P0
                          state, qualification    
                          and status              

  FR-004                  Job details show source P0
                          and official links      

  FR-005                  Admin can create and    P0
                          edit draft jobs         

  FR-006                  Admin/verifier can      P0
                          approve jobs before     
                          publication             

  FR-007                  Published jobs show     P0
                          verification timestamp  

  FR-008                  Users can register,     P0
                          sign in and sign out    

  FR-009                  Users can save and      P0
                          unsave jobs             

  FR-010                  Users can manage job    P0
                          preferences             

  FR-011                  Users can set deadline  P1
                          reminders               

  FR-012                  Eligibility checker     P1
                          explains rules and      
                          limitations             

  FR-013                  Admin can manage        P0
                          departments, states and 
                          qualifications          

  FR-014                  Users can report        P1
                          incorrect job           
                          information             

  FR-015                  Admin can manage report P1
                          tickets                 

  FR-016                  Admin can create exam   P1
                          calendar entries        

  FR-017                  Users can browse mock   P1
                          tests                   

  FR-018                  Users can take and      P1
                          submit mock tests       

  FR-019                  Users can view test     P1
                          results                 

  FR-020                  User can view free and  P1
                          paid plan details       

  FR-021                  User can purchase a     P1
                          private                 
                          subscription/service    

  FR-022                  Gateway webhook updates P1
                          payment state securely  

  FR-023                  User can cancel         P1
                          subscription according  
                          to terms                

  FR-024                  User can request        P0
                          account/data deletion   

  FR-025                  Admin actions are       P0
                          recorded in audit logs  

  FR-026                  AI can answer using     P2
                          approved source content 
                          with citations          

  FR-027                  AI output is labelled   P2
                          informational and can   
                          abstain                 

  FR-028                  Admin can review        P2
                          AI-extracted job data   
                          before publication      

  FR-029                  Platform supports       P2
                          additional Indian       
                          languages               

  FR-030                  B2B institute/educator  P2
                          accounts                
  -----------------------------------------------------------------------

## 8. Business rules

### Job publication rules

1.  A job cannot be published without a source URL.
2.  A job cannot be published without a recruiting organization.
3.  Opening and closing dates must be validated.
4.  Critical fields must be checked against the official notice.
5.  Every update creates a version/history record.
6.  A job can be marked expired, withdrawn or corrected.
7.  Expired jobs remain accessible for reference but are labelled
    clearly.
8.  A failed source check creates a review task; it does not silently
    invent an update.

### Eligibility rules

1.  Store eligibility criteria in structured fields where possible.
2.  Store the exact age cutoff date from the notice.
3.  Do not assume all category relaxations are the same.
4.  Do not infer a user's category or other sensitive data.
5.  If required rules cannot be represented safely, show "Manual review
    required".
6.  Always link the official notice.

### Payment rules

1.  Only private platform products/services can be charged for.
2.  Official recruitment fees are separate and payable through the
    authorized official channel.
3.  Never represent a private service fee as a government fee.
4.  Payment state is determined by verified gateway events, not the
    browser redirect alone.
5.  All payment operations must be idempotent.
6.  Refund and cancellation rules must be visible before purchase.

### AI rules

1.  AI must use approved, stored source material for vacancy answers.
2.  Answers must include source references and last-verified dates.
3.  AI must say when the source does not contain an answer.
4.  AI must not invent eligibility or application deadlines.
5.  AI must not submit forms, make payments or impersonate a candidate.
6.  Admin approval is mandatory for AI-extracted content before
    publication.

------------------------------------------------------------------------

# PART D --- NON-FUNCTIONAL REQUIREMENTS

## 9. Security, privacy and reliability

### Security

-   HTTPS everywhere.
-   Password hashing using a modern adaptive algorithm through a trusted
    security library.
-   Spring Security authorization on every protected backend endpoint.
-   Role-based access control: CANDIDATE, CONTENT_EDITOR, VERIFIER,
    SUPPORT_AGENT, ADMIN, SUPER_ADMIN.
-   Multi-factor authentication for privileged admins.
-   Rate limiting on login, registration, search and public APIs as
    appropriate.
-   Input validation and output encoding.
-   CSRF protection where cookie-based authentication is used.
-   Secure cookies, appropriate CORS allowlist and security headers.
-   Secrets stored in a secret manager/environment, never committed to
    source control.
-   Dependency and container-image scanning.
-   Regular backups and restore tests.
-   Audit logging for privileged and payment actions.

### Privacy

-   Collect minimum data required.
-   Publish a clear privacy notice and obtain consent where required.
-   Do not require date of birth, category or document uploads just to
    browse jobs.
-   Avoid storing identity documents in MVP.
-   Define retention periods.
-   Provide data access/deletion workflows as applicable.
-   Restrict access to personal data.
-   Do not send personal information to an AI provider unless the
    purpose, notice, contract and safeguards have been reviewed.
-   Do not use candidate data for unrelated advertising without an
    appropriate lawful basis and disclosures.

### Performance and availability targets (initial targets, to be validated)

-   Public page initial load: target under 3 seconds on a typical
    supported mobile connection.
-   Common read API: target p95 under 500 ms under agreed test load,
    excluding external services.
-   Search results paginated.
-   Large jobs and test lists must not load all records at once.
-   Initial availability objective: 99.5% monthly, subject to hosting
    and budget.
-   Error monitoring and uptime checks enabled before public launch.

### Accessibility and usability

-   Responsive layouts.
-   Keyboard navigation.
-   Proper labels and focus states.
-   Sufficient contrast.
-   Text zoom support.
-   Clear date formats and time zone (store timestamps in UTC; display
    India Standard Time where appropriate).
-   Plain language and regional-language readiness.

### Backup and recovery

-   Automated database backups.
-   Backup encryption and access restrictions.
-   Documented restore procedure.
-   Periodic restore test.
-   Recovery objectives (RPO/RTO) defined before production.

------------------------------------------------------------------------

# PART E --- LOW-LEVEL TECHNICAL DESIGN

## 10. Recommended architecture

**Start with a modular monolith.** One Spring Boot deployment with clear
internal modules is easier and cheaper to build and operate than
premature microservices.

``` text
                         INTERNET
                            |
                    CDN / WAF / HTTPS
                            |
                 React Web Application
                            |
                     API Gateway / LB
                            |
                 Spring Boot Application
       +--------------------+---------------------+
       |                    |                     |
  Identity & Users      Job Catalogue         Candidate
       |                    |                 Preferences
       |                    |                     |
       +--------------------+---------------------+
                            |
       +--------------------+---------------------+
       |                    |                     |
   Eligibility           Reminders             Mock Tests
       |                    |                     |
       +--------------------+---------------------+
                            |
                     Payment Module
                            |
                 MySQL / Managed Database
                            |
             Redis (optional, add when needed)
                            |
             Object Storage (later, if needed)
                            |
               Background Job Scheduler
                            |
           Email Provider / Notification Provider

       Optional AI service (later phase):
       Spring Boot -> Python FastAPI -> approved
       document retrieval -> LLM provider
```

### Architecture decisions

-   Frontend: React + TypeScript.
-   Backend: Java 17 or 21 LTS (select one supported version and pin
    it).
-   Framework: Spring Boot 3.x compatible with selected Java version.
-   Database: MySQL 8.x.
-   Database migrations: Flyway.
-   API documentation: OpenAPI/Swagger.
-   Authentication: Spring Security; choose secure server-side session
    or short-lived access token + refresh-token design after threat
    review. Do not store long-lived tokens in localStorage.
-   Build: Maven.
-   Tests: JUnit 5, Mockito, Spring Boot Test, Testcontainers where
    practical.
-   Frontend tests: Vitest + React Testing Library; Playwright for
    end-to-end tests.
-   Deployment: Docker; start with a managed application/container
    service.
-   CI/CD: GitHub Actions or Jenkins.
-   Observability: structured logs, metrics, traces and error
    monitoring.

## 11. Suggested repository structure

``` text
sarkaripath/
├── README.md
├── myBusiness.md
├── docs/
│   ├── architecture.md
│   ├── api-specification.md
│   ├── database-design.md
│   ├── security-and-privacy.md
│   ├── deployment-runbook.md
│   └── product-decisions.md
├── frontend/
│   ├── package.json
│   ├── src/
│   │   ├── app/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── jobs/
│   │   │   ├── saved-jobs/
│   │   │   ├── eligibility/
│   │   │   ├── reminders/
│   │   │   ├── mock-tests/
│   │   │   ├── membership/
│   │   │   └── admin/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── routes/
│   │   ├── types/
│   │   └── utils/
│   └── tests/
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/sarkaripath/
│       │   ├── common/
│       │   ├── config/
│       │   ├── security/
│       │   ├── identity/
│       │   ├── user/
│       │   ├── job/
│       │   ├── source/
│       │   ├── taxonomy/
│       │   ├── savedjob/
│       │   ├── eligibility/
│       │   ├── reminder/
│       │   ├── examcalendar/
│       │   ├── mocktest/
│       │   ├── payment/
│       │   ├── subscription/
│       │   ├── support/
│       │   └── audit/
│       └── test/java/
├── infra/
│   ├── docker/
│   ├── compose/
│   └── ci/
└── scripts/
```

Use package-by-feature. Within a feature, use controller, service,
repository, entity, DTO, mapper and validation packages as appropriate.
Keep business rules in services/domain logic, not controllers.

## 12. Backend module responsibilities

### 12.1 Identity and User module

Responsibilities: - Registration and login. - Email verification. -
Password reset. - Profile management. - Roles and permissions. - Account
deactivation/deletion workflow. - Session management.

Suggested classes: - `AuthController` - `AuthService` -
`UserController` - `UserService` - `UserRepository` - `User` - `Role` -
`RefreshSession` (if token-based design is selected) -
`RegisterRequest`, `LoginRequest`, `UserResponse`

### 12.2 Job module

Responsibilities: - Public job search. - Job details. - Job lifecycle. -
Publication status. - Version history. - Search filters and pagination.

Suggested classes: - `JobController` - `AdminJobController` -
`JobService` - `JobRepository` - `Job` - `JobVersion` - `JobStatus` -
`JobSearchRequest` - `JobSummaryResponse` - `JobDetailResponse`

### 12.3 Source and Verification module

Responsibilities: - Store source organizations and official URLs. -
Record last checked date. - Manage verification queue. - Track reviewer
decisions. - Store source snapshots/metadata only where lawful. - Record
content corrections.

Suggested classes: - `SourceController` - `VerificationController` -
`SourceService` - `VerificationService` - `RecruitmentSource` -
`VerificationRecord` - `ContentReport`

### 12.4 Taxonomy module

Responsibilities: - States. - Departments. - Qualifications. - Job
categories. - Exam categories. - Manage taxonomy through admin
permissions.

### 12.5 Saved Jobs and Preferences

Responsibilities: - Save/unsave a job. - Store candidate search
preferences. - Recommend jobs based on explicit preferences. - Do not
expose private preferences publicly.

### 12.6 Eligibility module

Responsibilities: - Evaluate only structured, source-backed rules. -
Return a reason for every result. - Return "manual review required" when
rules are incomplete. - Keep eligibility logic versioned so a rule
update does not silently rewrite an old assessment.

Suggested classes: - `EligibilityController` - `EligibilityService` -
`EligibilityRule` - `EligibilityAssessment` - `EligibilityRequest` -
`EligibilityResponse`

### 12.7 Reminder module

Responsibilities: - Create, update and cancel reminders. - Process due
reminders. - Respect user notification preferences and consent. -
Prevent duplicate sends. - Record delivery attempts.

### 12.8 Exam Calendar module

Responsibilities: - Store tentative and confirmed events. - Track source
and verification timestamp. - Expose calendar and list APIs.

### 12.9 Mock Test module

Responsibilities: - Test catalogue. - Questions and options. - Attempt
lifecycle. - Timer and answer persistence. - Scoring and result
generation. - Explanations and topic-level analytics. - Content
licensing metadata.

Never return correct answers to the browser before test submission where
the test rules require hiding them.

### 12.10 Payment and Subscription module

Responsibilities: - Product/plan catalogue. - Checkout session
creation. - Gateway order/payment reference. - Webhook signature
validation. - Payment state machine. - Subscription entitlement. -
Refund request workflow. - Invoice/receipt records.

Suggested payment states:
`CREATED -> PENDING -> SUCCESS | FAILED | EXPIRED | REFUND_PENDING -> REFUNDED`

The browser redirect is not proof of payment. Only verified server-side
gateway confirmation may mark payment successful.

### 12.11 Support and Audit module

Responsibilities: - Support tickets and content reports. - Admin
assignment and resolution. - Append-only audit events for sensitive
actions. - Searchable audit view for authorized staff.

------------------------------------------------------------------------

# PART F --- DATABASE DESIGN

## 13. Initial relational data model

Use MySQL with InnoDB, foreign keys, appropriate indexes and Flyway
migrations.

### Core tables

#### `users`

-   `id` BIGINT primary key
-   `email` VARCHAR unique
-   `password_hash` VARCHAR
-   `full_name` VARCHAR
-   `phone` VARCHAR nullable (only if needed)
-   `status` VARCHAR
-   `email_verified_at` DATETIME nullable
-   `created_at`, `updated_at`

#### `roles`

-   `id`
-   `name` unique

#### `user_roles`

-   `user_id`
-   `role_id`
-   Unique pair constraint

#### `candidate_profiles`

-   `id`
-   `user_id` unique
-   `preferred_states` stored through a normalized relation or
    preference table
-   `qualification_id` nullable
-   `preferred_categories`
-   `language_preference`
-   `created_at`, `updated_at`

Do not store sensitive demographic details unless a clearly justified
eligibility feature requires them and legal/privacy review approves the
handling.

#### `recruitment_sources`

-   `id`
-   `organization_name`
-   `official_domain`
-   `official_homepage_url`
-   `source_type`
-   `active`
-   `created_at`, `updated_at`

#### `jobs`

-   `id`
-   `source_id` FK
-   `title`
-   `organization_name`
-   `description_summary`
-   `location_text`
-   `qualification_summary`
-   `vacancy_count` nullable
-   `application_open_at` nullable
-   `application_close_at` nullable
-   `exam_date` nullable
-   `official_notification_url`
-   `official_application_url` nullable
-   `source_published_at` nullable
-   `last_verified_at`
-   `status` (DRAFT, PENDING_REVIEW, PUBLISHED, CLOSED, WITHDRAWN,
    REJECTED)
-   `created_by`, `reviewed_by`
-   `created_at`, `updated_at`

#### `job_versions`

-   `id`
-   `job_id` FK
-   `version_number`
-   `snapshot_json`
-   `change_summary`
-   `changed_by`
-   `created_at`

#### `job_verifications`

-   `id`
-   `job_id` FK
-   `source_url`
-   `checked_at`
-   `reviewer_id`
-   `decision`
-   `notes`

#### `states`, `departments`, `qualifications`, `job_categories`

-   `id`
-   `name`
-   `slug`
-   `active`

Use join tables where a job has multiple states, departments,
qualifications or categories.

#### `saved_jobs`

-   `id`
-   `user_id` FK
-   `job_id` FK
-   `created_at`
-   Unique (`user_id`, `job_id`)

#### `job_reminders`

-   `id`
-   `user_id` FK
-   `job_id` FK
-   `reminder_at`
-   `channel`
-   `status`
-   `sent_at` nullable
-   `created_at`

#### `content_reports`

-   `id`
-   `job_id` FK nullable
-   `reporter_user_id` nullable
-   `reason`
-   `description`
-   `status`
-   `assigned_to` nullable
-   `created_at`, `resolved_at`

#### `exam_events`

-   `id`
-   `job_id` nullable
-   `title`
-   `event_type`
-   `event_at`
-   `date_status` (TENTATIVE, CONFIRMED, POSTPONED, CANCELLED)
-   `source_url`
-   `last_verified_at`

#### `mock_tests`

-   `id`
-   `title`
-   `description`
-   `duration_minutes`
-   `question_count`
-   `price`
-   `status`
-   `content_license_reference`
-   `created_at`, `updated_at`

#### `mock_questions`

-   `id`
-   `mock_test_id` FK
-   `question_text`
-   `explanation`
-   `topic`
-   `marks`
-   `negative_marks`
-   `display_order`

#### `mock_options`

-   `id`
-   `question_id` FK
-   `option_text`
-   `is_correct` (server-side only)
-   `display_order`

#### `test_attempts`

-   `id`
-   `user_id` FK
-   `mock_test_id` FK
-   `started_at`
-   `submitted_at`
-   `status`
-   `score`
-   `correct_count`
-   `incorrect_count`
-   `unanswered_count`

#### `test_answers`

-   `id`
-   `attempt_id` FK
-   `question_id` FK
-   `selected_option_id` nullable
-   `marked_for_review`
-   Unique (`attempt_id`, `question_id`)

#### `plans`

-   `id`
-   `name`
-   `billing_period`
-   `price`
-   `currency`
-   `features_json`
-   `active`

#### `orders`

-   `id`
-   `user_id` FK
-   `plan_id` FK nullable
-   `order_reference` unique
-   `amount`
-   `currency`
-   `status`
-   `gateway_order_id`
-   `created_at`, `updated_at`

#### `payments`

-   `id`
-   `order_id` FK
-   `gateway_payment_id` unique nullable
-   `gateway_event_id` unique nullable
-   `amount`
-   `currency`
-   `status`
-   `verified_at`
-   `created_at`

#### `subscriptions`

-   `id`
-   `user_id` FK
-   `plan_id` FK
-   `status`
-   `starts_at`
-   `ends_at`
-   `cancelled_at` nullable
-   `created_at`, `updated_at`

#### `support_tickets`

-   `id`
-   `user_id` nullable
-   `subject`
-   `description`
-   `status`
-   `assigned_to` nullable
-   `created_at`, `updated_at`

#### `audit_logs`

-   `id`
-   `actor_user_id` nullable
-   `action`
-   `entity_type`
-   `entity_id`
-   `correlation_id`
-   `metadata_json` (exclude secrets and unnecessary personal data)
-   `created_at`

### Database rules

-   Add indexes for job status, closing date, source ID and common
    filters.
-   Add unique constraints for email, saved job pairs, payment
    references and gateway event IDs.
-   Use UTC for timestamps.
-   Use soft deletion only where it is appropriate; define retention and
    actual deletion behavior.
-   Never store card data, CVV or UPI PIN.
-   Do not store raw passwords or authentication tokens.
-   Keep a migration for every schema change.
-   Add tenant isolation if/when B2B organizations are introduced.

------------------------------------------------------------------------

# PART G --- API DESIGN

## 14. REST API conventions

Base path: `/api/v1`

-   JSON request and response.
-   Use DTOs; do not expose JPA entities.
-   Use Bean Validation.
-   Use consistent error responses.
-   Pagination: `page`, `size`, `sort`.
-   Use ISO-8601 timestamps.
-   Document APIs with OpenAPI.
-   Enforce authorization on the backend, not only in React.

### Authentication

  Method   Endpoint                  Purpose
  -------- ------------------------- ---------------------------------
  POST     `/auth/register`          Create candidate account
  POST     `/auth/login`             Sign in
  POST     `/auth/logout`            Sign out
  POST     `/auth/forgot-password`   Start reset flow
  POST     `/auth/reset-password`    Complete reset
  GET      `/users/me`               Current profile
  PATCH    `/users/me`               Update allowed profile fields
  DELETE   `/users/me`               Start account deletion workflow

### Public jobs

  Method   Endpoint                     Purpose
  -------- ---------------------------- ------------------------------
  GET      `/jobs`                      Search/filter published jobs
  GET      `/jobs/{jobId}`              Job details
  GET      `/jobs/latest`               Latest published jobs
  GET      `/jobs/closing-soon`         Closing-soon jobs
  GET      `/taxonomy/states`           States
  GET      `/taxonomy/qualifications`   Qualifications
  GET      `/taxonomy/departments`      Departments

### Candidate features

  Method   Endpoint                Purpose
  -------- ----------------------- --------------------------
  POST     `/saved-jobs/{jobId}`   Save job
  DELETE   `/saved-jobs/{jobId}`   Unsave job
  GET      `/saved-jobs`           List saved jobs
  GET      `/preferences`          Get preferences
  PUT      `/preferences`          Update preferences
  POST     `/eligibility/check`    Run eligibility check
  GET      `/reminders`            List reminders
  POST     `/reminders`            Create reminder
  DELETE   `/reminders/{id}`       Delete reminder
  POST     `/content-reports`      Report incorrect content

### Exam calendar and mock tests

  Method   Endpoint                                Purpose
  -------- --------------------------------------- ----------------------
  GET      `/exam-events`                          List calendar events
  GET      `/mock-tests`                           Browse tests
  GET      `/mock-tests/{id}`                      Test details
  POST     `/mock-tests/{id}/attempts`             Start attempt
  PUT      `/attempts/{id}/answers/{questionId}`   Save answer
  POST     `/attempts/{id}/submit`                 Submit attempt
  GET      `/attempts/{id}/result`                 View result

### Membership and payments

  --------------------------------------------------------------------------------
  Method                  Endpoint                         Purpose
  ----------------------- -------------------------------- -----------------------
  GET                     `/plans`                         List available plans

  POST                    `/orders`                        Create private-product
                                                           order

  GET                     `/orders/{id}`                   Get order status

  POST                    `/payments/webhook/{provider}`   Receive verified
                                                           gateway events

  GET                     `/subscriptions/me`              Current subscription

  POST                    `/subscriptions/{id}/cancel`     Request cancellation
  --------------------------------------------------------------------------------

Webhook endpoints require provider-specific signature verification and
replay/idempotency protection. Never trust a client-supplied "payment
successful" flag.

### Admin

  Method   Endpoint                           Purpose
  -------- ---------------------------------- -------------------------
  GET      `/admin/dashboard`                 Admin KPIs
  POST     `/admin/jobs`                      Create draft
  PUT      `/admin/jobs/{id}`                 Update draft
  POST     `/admin/jobs/{id}/submit-review`   Submit for verification
  POST     `/admin/jobs/{id}/approve`         Approve
  POST     `/admin/jobs/{id}/reject`          Reject
  POST     `/admin/jobs/{id}/publish`         Publish approved job
  POST     `/admin/jobs/{id}/close`           Close job
  GET      `/admin/verifications`             Verification queue
  GET      `/admin/audit-logs`                Authorized audit search
  GET      `/admin/reports`                   Content reports

------------------------------------------------------------------------

# PART H --- FRONTEND LOW-LEVEL DESIGN

## 15. React application structure

Recommended frontend: - React + TypeScript. - React Router. - TanStack
Query for server state. - React Hook Form + Zod for forms. - A
consistent component library/design system. - Vitest and React Testing
Library. - Playwright for end-to-end tests.

Suggested structure:

``` text
frontend/src/
├── app/
│   ├── App.tsx
│   ├── providers/
│   └── queryClient.ts
├── routes/
│   ├── PublicRoutes.tsx
│   ├── CandidateRoutes.tsx
│   └── AdminRoutes.tsx
├── layouts/
│   ├── PublicLayout.tsx
│   ├── CandidateLayout.tsx
│   └── AdminLayout.tsx
├── components/
│   ├── common/
│   ├── forms/
│   ├── feedback/
│   └── navigation/
├── features/
│   ├── auth/
│   ├── dashboard/
│   ├── jobs/
│   ├── saved-jobs/
│   ├── eligibility/
│   ├── reminders/
│   ├── calendar/
│   ├── mock-tests/
│   ├── membership/
│   ├── support/
│   └── admin/
├── services/
│   ├── apiClient.ts
│   ├── authApi.ts
│   ├── jobsApi.ts
│   └── paymentsApi.ts
├── hooks/
├── types/
├── utils/
└── styles/
```

### Frontend behavior rules

-   Do not duplicate server data in multiple unrelated state stores.
-   Use query caching and invalidation for server state.
-   Show loading, empty, error and success states for every data-driven
    page.
-   Validate forms on client and server.
-   Client-side route guards improve UX but do not replace backend
    authorization.
-   Never expose secrets or payment credentials in frontend code.
-   Avoid storing long-lived authentication tokens in localStorage.
-   Keep accessible labels and keyboard interactions.

## 16. Dashboard component breakdown

Candidate dashboard: - `DashboardPage` - `DashboardHeader` -
`ProfileCompletionCard` - `RecommendedJobsSection` -
`ClosingSoonSection` - `SavedJobsCard` - `UpcomingExamsCard` -
`DocumentChecklistCard` - `PreparationProgressCard` -
`RecentActivityList`

Admin dashboard: - `AdminDashboardPage` - `KpiCard` -
`RegistrationTrendChart` - `SubscriptionRevenueChart` -
`JobVerificationQueue` - `ExpiringJobsTable` - `RecentReportsTable` -
`AdminQuickActions`

Job discovery: - `JobSearchPage` - `JobSearchBar` - `JobFilterPanel` -
`JobSortControl` - `JobList` - `JobCard` - `JobStatusBadge` -
`Pagination`

Job details: - `JobDetailPage` - `JobSummary` -
`SourceVerificationPanel` - `ImportantDates` - `EligibilitySummary` -
`OfficialLinksPanel` - `RequiredDocuments` - `ReportIncorrectInfo`

------------------------------------------------------------------------

# PART I --- STEP-BY-STEP DEVELOPMENT PLAN

## 17. Delivery phases

Build and test one phase at a time. Do not ask a coding agent to
generate the entire system in one unreviewed operation.

### Phase 0 --- Product discovery and setup

**Tasks** 1. Confirm target user segment. 2. Interview potential users.
3. Review competitors. 4. Confirm product name and domain availability.
5. Obtain legal review of brand and service model. 6. Define MVP scope.
7. Create Git repository and issue tracker. 8. Create architecture and
API documents.

**Exit criteria** - One defined user segment. - One validated problem. -
Written MVP scope. - No misleading government affiliation or
unauthorized fee collection.

### Phase 1 --- UI prototype

**Tasks** 1. Create design tokens and typography. 2. Build public
header/footer. 3. Build home page. 4. Build job search and job detail
pages. 5. Build candidate dashboard with realistic sample data clearly
marked as demo. 6. Build admin dashboard. 7. Build responsive mobile
layouts. 8. Review accessibility and navigation.

**Exit criteria** - All primary screens navigable. - Desktop and mobile
layouts reviewed. - No fake government branding. - Prototype feedback
collected from target users.

### Phase 2 --- Backend foundation

**Tasks** 1. Create Spring Boot project. 2. Configure MySQL. 3. Add
Flyway migrations. 4. Add common API response/error handling. 5. Add
validation and OpenAPI. 6. Add Spring Security. 7. Implement roles and
permissions. 8. Add integration tests.

**Exit criteria** - Application starts locally. - Migrations run from an
empty database. - Protected endpoints reject unauthenticated requests. -
Role checks are tested.

### Phase 3 --- Job catalogue and admin publishing

**Tasks** 1. Implement source registry. 2. Implement job draft CRUD. 3.
Implement verification workflow. 4. Implement job publishing. 5.
Implement public search/filter/pagination. 6. Implement job detail API.
7. Implement version history. 8. Implement content correction reports.

**Exit criteria** - A draft cannot be published without required source
data and approval. - Public APIs expose only published jobs. - Changes
are auditable. - Every published job has an official source and
verification timestamp.

### Phase 4 --- Candidate accounts and dashboard

**Tasks** 1. Registration and login. 2. Profile and preferences. 3.
Saved jobs. 4. Candidate dashboard. 5. Account deletion workflow. 6.
Notification preferences.

**Exit criteria** - Candidate A cannot access Candidate B's private
data. - Dashboard displays the signed-in user's data only. - Account and
preference changes are validated and auditable.

### Phase 5 --- Eligibility and reminders

**Tasks** 1. Define supported eligibility rules. 2. Build rule
evaluation. 3. Build explainable result UI. 4. Add reminder scheduling.
5. Add email provider integration only after consent and configuration.
6. Add duplicate-send prevention.

**Exit criteria** - Unsupported/ambiguous eligibility rules return
manual review. - Every result explains its source and assumptions. -
Reminder delivery respects user preferences.

### Phase 6 --- Mock tests

**Tasks** 1. Test catalogue. 2. Admin question management. 3. Test
attempt creation. 4. Answer saving. 5. Submission and scoring. 6. Result
page. 7. Question-content licensing records.

**Exit criteria** - Correct answers are not leaked before submission
where prohibited. - Interrupted attempts follow documented rules. -
Scores are calculated server-side and tested.

### Phase 7 --- Payments and membership

**Tasks** 1. Define paid products and plan entitlements. 2. Configure a
payment gateway account. 3. Implement order creation. 4. Integrate
hosted checkout/approved SDK. 5. Verify webhook signatures. 6. Add
idempotency and payment state transitions. 7. Add cancellation/refund
handling. 8. Add receipts and support process.

**Exit criteria** - Only private platform services are charged. -
Payment success is confirmed server-side. - Duplicate webhooks do not
create duplicate entitlements. - Cancellation and refund terms are
visible.

### Phase 8 --- AI assistant (optional, after reliable source data)

**Tasks** 1. Select a limited, safe use case. 2. Prepare approved source
documents. 3. Implement ingestion and chunking. 4. Store embeddings in a
vector store. 5. Retrieve relevant passages. 6. Generate answers with
source citations. 7. Add refusal/abstention when evidence is missing. 8.
Evaluate accuracy and hallucination rate. 9. Add admin review for
extracted vacancy data.

**Exit criteria** - Answers show source references. - Unsupported
questions receive a safe "not found" response. - AI cannot publish jobs
or perform payments. - Quality is evaluated against a human-reviewed
test set.

### Phase 9 --- Production readiness and launch

**Tasks** 1. Configure production environment. 2. Configure domain, DNS
and HTTPS. 3. Configure secrets and database backups. 4. Set up logs,
metrics, error monitoring and uptime checks. 5. Run security review and
dependency scan. 6. Run load and end-to-end tests. 7. Publish privacy,
terms, refund and contact pages. 8. Test payment and deletion workflows.
9. Soft-launch to a small user group. 10. Monitor issues and fix them
before wider promotion.

**Exit criteria** - Critical security issues resolved. - Backup restore
tested. - Admin access protected. - Support and incident process
documented. - Product and legal disclosures reviewed.

------------------------------------------------------------------------

# PART J --- TESTING AND ACCEPTANCE

## 18. Minimum test strategy

### Backend unit tests

-   Job publication rules.
-   Closing-date calculations.
-   Eligibility rules.
-   Subscription entitlement.
-   Payment state transitions.
-   Role/permission rules.

### Backend integration tests

-   Repository queries.
-   Database migrations.
-   Authentication and authorization.
-   Job search and filters.
-   Payment webhook signature handling.
-   Reminder processing.

### Frontend tests

-   Navigation.
-   Search and filters.
-   Form validation.
-   Empty/loading/error states.
-   Candidate dashboard.
-   Admin review actions.
-   Checkout status display.

### End-to-end tests

1.  Visitor browses a published job and opens the official source.
2.  Candidate registers and saves a job.
3.  Candidate sets a reminder.
4.  Admin creates and verifies a job.
5.  Unverified job is not publicly visible.
6.  Candidate takes a mock test and views results.
7.  Candidate purchases a private plan using payment sandbox.
8.  Duplicate payment webhook does not duplicate entitlement.
9.  Candidate requests account deletion.
10. Unauthorized user cannot access admin functions.

### Definition of Done for every feature

-   Requirement and acceptance criteria satisfied.
-   Code reviewed.
-   Tests pass.
-   No secrets committed.
-   API documentation updated.
-   Error/loading/empty states handled.
-   Accessibility checked.
-   Audit/privacy implications reviewed.
-   Changes documented.

------------------------------------------------------------------------

# PART K --- DEVOPS AND DEPLOYMENT

## 19. Local development environment

Use Docker Compose for local dependencies: - MySQL. - Optional Redis. -
Backend Spring Boot application. - Frontend React application.

Local developer should be able to run the project using documented
commands.

Example local services: - Frontend: `http://localhost:5173` - Backend:
`http://localhost:8080` - Swagger:
`http://localhost:8080/swagger-ui/index.html` - MySQL: local container
port (do not expose publicly in production).

Do not commit production credentials or real customer data.

## 20. CI/CD pipeline

Suggested pipeline:

``` text
Developer pushes code
        |
        v
Pull request checks
        |
        +--> Frontend lint + unit tests
        |
        +--> Backend compile + unit tests
        |
        +--> Backend integration tests
        |
        +--> Dependency/security scan
        |
        v
Build versioned artifacts
        |
        v
Build Docker image
        |
        v
Push image to container registry
        |
        v
Deploy to staging
        |
        v
Smoke tests + approval
        |
        v
Deploy to production
        |
        v
Health checks + monitoring
```

For the first release, use a managed hosting option where possible. Do
not introduce Kubernetes until there is a clear operational or scaling
requirement.

## 21. Environment separation

-   `local`: developer machine and test data.
-   `test`: automated CI tests.
-   `staging`: production-like environment with sandbox payment
    credentials.
-   `production`: real users and real payment configuration.

Each environment must have separate credentials, database and gateway
configuration.

------------------------------------------------------------------------

# PART L --- BUSINESS VALIDATION AND FINANCIAL MODEL

## 22. Validate before scaling

### Customer discovery targets

-   Interview 15--20 aspirants.
-   Speak with 3--5 coaching centres or educators.
-   Identify the most repeated problem.
-   Observe how users currently solve it.
-   Ask what they already pay for.
-   Test a landing page and a small prototype.
-   Seek genuine willingness to pay.

Do not treat survey interest, page views or free sign-ups as proof of
product-market fit.

### Example revenue scenarios

These are illustrative assumptions, not forecasts or promises.

  -----------------------------------------------------------------------
  Scenario       Paying subscribers      Monthly price      Monthly gross
                                                             subscription
                                                                  revenue
  -------------- ------------------ ------------------ ------------------
  Early                         500                ₹99            ₹49,500
  validation                                           

  Initial                     2,000                ₹99         ₹1.98 lakh
  traction                                             

  Growing                    10,000                ₹99         ₹9.90 lakh
  product                                              

  Larger product             50,000                ₹99        ₹49.50 lakh
  -----------------------------------------------------------------------

Actual revenue depends on paying customer count, churn, refunds,
discounts, taxes, payment fees and product usage.

### Business metrics

-   Visitor-to-signup conversion.
-   Signup-to-active-user conversion.
-   Free-to-paid conversion.
-   Monthly recurring revenue (MRR).
-   Annual recurring revenue (ARR).
-   Customer acquisition cost (CAC).
-   Customer lifetime value (LTV).
-   Monthly churn.
-   Gross margin.
-   Refund rate.
-   Support response time.
-   Job data correction rate.
-   Source verification freshness.

Do not optimize revenue at the expense of accurate information and user
trust.

------------------------------------------------------------------------

# PART M --- CLAUDE CODE / CODING AGENT EXECUTION GUIDE

## 23. Rules for using a coding agent

Use the coding agent as an implementation assistant, not as an unchecked
product decision-maker.

1.  Give it this document as the source of requirements.
2.  Ask it to inspect the repository before changing files.
3.  Ask it to implement one phase at a time.
4.  Ask it to explain planned file changes before major implementation.
5.  Require tests and a summary of changed files.
6.  Run the application locally and verify the result.
7.  Do not provide production credentials in prompts.
8.  Do not let it invent legal authorization, official data or customer
    records.
9.  Review database migrations before applying them to production.
10. Keep a human review step for job verification and all financial
    actions.

## 24. Master prompt for the coding agent

Copy the following prompt after placing `myBusiness.md` in the
repository root.

``` text
You are a senior full-stack software architect and engineer.

Read the complete myBusiness.md file before doing any implementation.

PRODUCT:
SarkariPath — an independent private government-job discovery,
information and exam-preparation platform.

CRITICAL TRUST AND COMPLIANCE RULES:
- Never imitate a government website or use government emblems/logos
  in a way that suggests official affiliation.
- Always clearly identify the product as an independent private platform.
- Never claim to submit official recruitment applications.
- Never collect official recruitment fees without explicit authorization.
- Use official source links for vacancy information.
- Never invent recruitment notices, eligibility rules or dates.
- Do not implement deceptive branding, payment flows or representations.

TECHNOLOGY:
- Frontend: React + TypeScript.
- Backend: Java + Spring Boot.
- Database: MySQL.
- Migrations: Flyway.
- API docs: OpenAPI.
- Backend tests: JUnit 5, Mockito and integration tests.
- Frontend tests: Vitest and React Testing Library.
- End-to-end tests: Playwright.
- Local infrastructure: Docker Compose.
- CI/CD: GitHub Actions or Jenkins.

ENGINEERING RULES:
- Start with a modular monolith.
- Use package-by-feature in Spring Boot.
- Use DTOs and validation; do not expose JPA entities.
- Keep business logic out of controllers.
- Use database migrations for all schema changes.
- Enforce authorization on the backend.
- Use pagination for list APIs.
- Handle loading, empty, success and error states in React.
- Do not hardcode credentials or secrets.
- Add automated tests for important business rules.
- Follow the acceptance criteria in myBusiness.md.

EXECUTION:
1. Inspect the existing repository and report its structure.
2. Identify missing requirements and assumptions.
3. Propose the implementation plan for the requested phase.
4. Do not implement every phase at once.
5. Implement only the explicitly requested phase.
6. Run relevant tests and report exact results.
7. List created and modified files.
8. Provide commands to run and verify the feature locally.
9. Identify unfinished items and risks honestly.

When a requirement is ambiguous, ask a focused clarification rather
than inventing business behavior.

First task: implement Phase 1 — UI prototype only.
Do not implement backend APIs or payment processing in Phase 1.
Use clearly labelled demo data. Build all agreed public, candidate
and admin screens with responsive layouts and original private-platform
branding. Ensure the independent-platform disclaimer is visible.
```

## 25. Recommended phase-specific prompts

### Prompt 1 --- UI prototype

``` text
Read myBusiness.md.

Implement Phase 1 only: responsive React + TypeScript UI prototype.

Create:
- Public home page
- Latest jobs and search page
- Job detail page
- Candidate dashboard
- Saved jobs page
- Eligibility checker UI
- Exam calendar UI
- Mock test catalogue and test player UI
- Pricing page
- Login and registration pages
- Admin dashboard
- Admin job management and verification queue
- Terms, privacy, about and contact pages

Use demo data only and label it as demo.
Do not build fake government branding.
Do not build backend or payment functionality yet.

After implementation, run frontend checks and provide local run instructions.
```

### Prompt 2 --- Spring Boot foundation

``` text
Read myBusiness.md.

Implement Phase 2 only.

Create the Spring Boot modular monolith using the agreed Java version,
MySQL, Flyway, Spring Security, validation and OpenAPI.

Set up:
- Common response and error handling
- Authentication foundation
- User and role entities
- Database migrations
- Protected test endpoints
- Unit and integration tests

Do not implement all business modules yet.

Run tests and provide exact setup instructions.
```

### Prompt 3 --- Job catalogue and verification

``` text
Read myBusiness.md.

Implement Phase 3 only.

Build source registry, job CRUD, verification workflow,
publication lifecycle, public search, filters, pagination,
job detail APIs, version history and content correction reports.

Enforce:
- Required official source URL
- Reviewer approval before publication
- Only published jobs are public
- Audit trail for content changes
- No invented vacancy data or recruitment dates

Add tests for all publication and authorization rules.
```

### Prompt 4 --- Candidate experience

``` text
Read myBusiness.md.

Implement Phase 4 only.

Build candidate registration/login integration, profile,
preferences, saved jobs, dashboard and account deletion workflow.

Ensure users can access only their own private data.
Add frontend integration and backend tests.
```

### Prompt 5 --- Eligibility and reminders

``` text
Read myBusiness.md.

Implement Phase 5 only.

Build explainable, source-backed eligibility checking and reminders.

When eligibility rules are incomplete or ambiguous,
return MANUAL_REVIEW_REQUIRED.

Do not make official eligibility guarantees.
Implement consent-aware reminders and duplicate-send prevention.
Add tests for age cutoffs, date boundaries and notification behavior.
```

### Prompt 6 --- Mock tests

``` text
Read myBusiness.md.

Implement Phase 6 only.

Build test catalogue, admin question management, attempts,
answer persistence, submission, server-side scoring and results.

Do not expose correct answers before submission where prohibited.
Track content licensing metadata.
Add tests for scoring, negative marks and interrupted attempts.
```

### Prompt 7 --- Payments

``` text
Read myBusiness.md.

Implement Phase 7 only.

Integrate the configured payment provider in sandbox mode.

Support only private platform subscriptions and services.
Implement server-side webhook signature validation,
idempotency, order states, entitlements, cancellation and refunds.

Never collect official government recruitment fees.
Never trust the frontend payment success redirect.
Never store card data, CVV or UPI PIN.

Use sandbox credentials from environment variables only.
Add automated tests for duplicate and invalid webhook events.
```

### Prompt 8 --- AI assistant

``` text
Read myBusiness.md.

Implement Phase 8 only.

Create a restricted AI assistant that answers questions from
approved, verified job information and source documents.

Answers must cite the underlying sources and verification dates.
If information is unavailable, say so.
Do not invent eligibility, deadlines or vacancy counts.
Do not allow the assistant to submit forms, make payments,
or publish job notices.

Add a human review workflow for AI-extracted recruitment data.
Evaluate answers against a test dataset before enabling publicly.
```

### Prompt 9 --- Production readiness

``` text
Read myBusiness.md.

Implement Phase 9 only.

Prepare staging and production configuration, Docker images,
CI/CD, secure secrets handling, backups, monitoring, health checks,
security scanning, deployment documentation and smoke tests.

Do not deploy to production without explicit approval.
Provide rollback instructions and a production readiness checklist.
```

------------------------------------------------------------------------

# PART N --- RELEASE CHECKLIST

## 26. MVP launch checklist

### Product

-   [ ] Brand is original and not misleading.
-   [ ] Private-platform disclaimer is visible.
-   [ ] Home, search and job details work.
-   [ ] Official links are verified.
-   [ ] Expired and withdrawn jobs are labelled.
-   [ ] Mobile experience works.

### Admin and content

-   [ ] Admin accounts are protected.
-   [ ] Draft/review/publish workflow works.
-   [ ] Critical data requires verification.
-   [ ] Content corrections can be reported.
-   [ ] Audit trail works.

### Security and privacy

-   [ ] HTTPS enabled.
-   [ ] Passwords hashed securely.
-   [ ] Backend authorization tested.
-   [ ] No secrets in source control.
-   [ ] Privacy notice and deletion process available.
-   [ ] Backups and restore tested.

### Payments (only if paid services launch)

-   [ ] Private service and price clearly identified.
-   [ ] Terms, renewal and refund policy visible.
-   [ ] Gateway sandbox tests pass.
-   [ ] Webhook signatures verified.
-   [ ] Duplicate events handled safely.
-   [ ] No official application fee is collected without authorization.

### Operations

-   [ ] Error monitoring enabled.
-   [ ] Support contact available.
-   [ ] Incident response owner identified.
-   [ ] Production runbook written.
-   [ ] Rollback process tested.

------------------------------------------------------------------------

# PART O --- OPEN DECISIONS

## 27. Decisions to finalize before implementation

Do not let the coding agent silently choose these business decisions.

  -----------------------------------------------------------------------
  Decision                Current proposal        Status
  ----------------------- ----------------------- -----------------------
  Product name            SarkariPath             Validate
                                                  trademark/domain

  Initial audience        Indian government-job   Validate with
                          aspirants               interviews

  Initial geography       One selected region or  Founder decision
                          a small national        
                          category                

  Initial job categories  2--3 categories only    Founder decision

  Primary language        English, then Hindi     Validate users

  Frontend                React + TypeScript      Proposed

  Backend                 Java + Spring Boot      Proposed

  Database                MySQL                   Proposed

  Hosting                 Managed cloud service   Select after cost
                                                  review

  Payment gateway         Select a compliant      Pending
                          provider                

  Premium price           Test ₹99--₹199/month    Validate
                          hypothesis              

  Mock test pricing       Test ₹199--₹499/package Validate
                          hypothesis              

  AI provider             Select after            Pending
                          cost/privacy evaluation 

  Legal business          Obtain CA/legal advice  Pending
  structure                                       
  -----------------------------------------------------------------------

## 28. Final implementation order

Follow this order and avoid scope creep:

1.  Validate one customer problem.
2.  Finalize product name, branding and disclaimer.
3.  Build UI prototype.
4.  Review prototype with target users.
5.  Build Spring Boot and database foundation.
6.  Build job source and verification workflow.
7.  Build public job discovery.
8.  Build candidate accounts and dashboard.
9.  Build saved jobs and reminders.
10. Build eligibility checker.
11. Add mock tests.
12. Validate paid membership and integrate payment sandbox.
13. Add AI assistant only after the source data is reliable.
14. Complete security, privacy and operational reviews.
15. Soft launch and measure customer behavior.

**The first release should be small, trustworthy and useful. The
business should grow from real customer demand, not from a large feature
list.**

------------------------------------------------------------------------

## 29. Product success definition

The first release is successful when: - Users can discover accurate,
source-linked job information. - Users understand that SarkariPath is an
independent private platform. - Candidates can save jobs and manage
deadlines. - Admins can verify and correct information. - The product
works securely on mobile and desktop. - A small group of real users
returns because the product is useful.

The business is validated when a defined customer segment repeatedly
uses the product and some customers voluntarily pay for a clearly
described private service.

**Founder principle:** Build trust first, solve one painful problem,
prove willingness to pay, then scale.

---

# ADDENDUM 1.1 — Competitor Research, Student Earning Platform, Localization, Pricing & Infrastructure

**Research date:** 13 December 2026  
**Purpose:** Extend the original SarkariPath PRD with a researched competitor landscape and a practical differentiator: help students prepare for government exams while finding legitimate private-sector work, internships and flexible income opportunities.

> Research note: competitor websites change frequently. The observations below are based on publicly visible official pages and should be rechecked before product or investment decisions. This is a product-planning comparison, not a legal or financial opinion.

## 1. Updated product direction

Do not position the product as only another government-job notification website. Position it as an **India Student Career & Earning Platform** with three connected journeys:

1. **Prepare:** discover government exams, check eligibility, plan study, practise mock tests and track deadlines.
2. **Earn:** discover verified part-time work, internships, apprenticeships, fresher roles and flexible jobs.
3. **Get career-ready:** improve English communication, interview skills, computer skills, resume quality and role-specific skills.

Suggested one-line promise:

**“Prepare for your future, earn while you study, and find your next career opportunity.”**

This combination is promising, but it is not entirely unique by itself. National Career Service (NCS) already lists government, private and international jobs, internships, skill courses, career centres, counsellors and job fairs. Apna lists fresher, part-time, work-from-home and full-time jobs. Internshala lists internships, fresher jobs and training. Therefore, the product must win through a better student-specific experience, verified opportunities, a study-work balance planner, local-language guidance and transparent trust controls—not merely by putting government and private jobs on one website.

## 2. Competitor research and comparison

### 2.1 Competitor snapshot

| Competitor | Main strength visible on its website | What it means for SarkariPath | Opportunity to differentiate |
|---|---|---|---|
| Sarkari Result — https://www.sarkariresult.com/ | Government recruitment updates and exam-related information such as jobs, results, admit cards, syllabus and answer keys. | Strong direct competitor for government-exam information and search traffic. | Go beyond notification pages: personalised eligibility, source verification history, study plan, deadline reminders, local-language explanation and student earning journey. |
| FreeJobAlert — https://www.freejobalert.com/ | Latest recruitment notifications, central/state/bank/railway/PSU categories, qualification and last-date information, closing-soon updates. | Strong direct competitor for job alerts and state-wise discovery. | Better matching by candidate profile, explain why a job matches, alert users before deadlines, and provide verified private internships/part-time jobs in the same dashboard. |
| National Career Service (NCS) — https://www.ncs.gov.in/ | Government employment service with government, private and international jobs, internships, skill courses, career centres, counsellors, job fairs and other career resources. Its website states that NCS services are free. | Important competitor and also a public-service reference point. It already covers a broad employment journey. | Do not claim that private jobs plus government jobs is unique. Focus on a simpler student-first workflow, exam-preparation integration, weekly time planner, regional-language learning and independently verified employer/job details. Keep basic discovery free. |
| Testbook — https://testbook.com/ | Competitive-exam preparation, practice questions, mock tests, study material, doubt resolution, live classes and paid learning products. | Strong competitor for exam preparation and paid test-prep content. | Connect preparation with real career options and earning opportunities; offer a free basic study planner and explain which skills can help the student earn while preparing. |
| Apna — https://www.apna.co/ | Private-sector jobs across categories including freshers, part-time, work-from-home, full-time, night shifts, jobs for women and 10th/12th-pass candidates. | Strong competitor for private jobs and entry-level hiring. | Build an exam-candidate-specific filter: hours per day, shift, weekly off, commute, exam date compatibility, minimum education, language and verified pay structure. |
| WorkIndia — https://www.workindia.in/jobs/ | Local jobs, jobs near the candidate, work-from-home and urgent roles; its site describes direct employer contact and says job seekers can use the service without a fee. | Strong competitor for local and blue/grey-collar hiring. | Add study-friendly shifts, student-safe employer checks, transparent deductions, job schedule and a “can I manage this with my exam preparation?” view. |
| Internshala — https://internshala.com/ | Internships, fresher jobs, work-from-home/part-time filters and optional training. Its help content says students can search and apply for jobs/internships free; stipend varies by posting. | Strong competitor for student internships and early-career opportunities. | Bring internships, paid projects, apprenticeships and flexible jobs together with government-exam preparation and a verified weekly study-work timetable. |

### 2.2 What the competitors already do well

- **Government notifications:** Sarkari Result and FreeJobAlert already have strong discovery and update habits. Reproducing the same list of notifications is not a sufficient business advantage.
- **Government + private employment:** NCS already provides a broad employment-services model. Do not advertise this combination as completely new.
- **Exam preparation:** Testbook already offers extensive mock tests, practice and paid courses. Avoid trying to match its entire content catalogue at launch.
- **Private entry-level jobs:** Apna and WorkIndia already serve many fresher, local and flexible-job categories.
- **Student internships:** Internshala already connects students with internships, fresher jobs and training.

### 2.3 Recommended market gap

The product hypothesis to validate is:

> A student preparing for SSC, banking, railway, state PSC, police or another government exam needs a safe way to earn income without losing control of their study schedule. Existing platforms may help with one part of the journey, but SarkariPath can make the combined decision—job fit, verified employer, work hours, commute, pay, exam schedule and preparation plan—easier in one place.

This is a hypothesis, not a proven market gap. Interview at least 30–50 students from different education levels and states before investing heavily. Ask what they currently use, whether they work while preparing, what jobs they trust, how many hours they can work, what salary/stipend they need and what they would pay for. Do not ask only whether they like the idea; ask what they currently do and what they have already paid for.

## 3. Student earning and private-career features

### 3.1 Job categories to support

Start with clear categories and do not mix them into one vague “part-time job” label:

- **Part-time jobs:** fixed hours, hourly or monthly pay, clear weekly schedule.
- **Paid internships:** defined learning outcomes, duration, stipend and supervisor.
- **Apprenticeships:** formal apprenticeship opportunities, eligibility and official application route where applicable.
- **Fresher/full-time jobs:** entry-level roles, including customer support, operations, sales, back office, IT support and junior technical roles.
- **Remote jobs:** remote roles with clear location/eligibility restrictions; do not label hybrid or occasional work-from-home as fully remote.
- **Weekend/evening jobs:** shifts that may suit college students, subject to local law and safe working conditions.
- **Freelance/project work:** only when the scope, payment terms, client identity and deliverables are clear. Mark it as contract/project work, not salaried employment.
- **Skill-based paid projects:** small, supervised projects such as basic website updates, spreadsheet work, content editing or design tasks. Avoid unpaid “test projects” that produce usable commercial work.

### 3.2 Student-friendly roles to research first

| Role | Typical fit | What the listing must disclose |
|---|---|---|
| Customer support / chat support | Students with communication skills and suitable shift availability | Voice or non-voice, language, shift, weekly off, fixed pay/incentives, training and work location. |
| Back-office / data operations | Students comfortable with computers and accurate data entry | Actual work, typing/computer requirements, shift, pay basis, targets and whether personal equipment is required. |
| Sales / inside sales | Students comfortable speaking to customers | Fixed salary versus incentives, targets, lead source, travel and whether the role is commission-only. |
| Tutoring / doubt support | Students strong in a school subject or language | Subject, learner age, online/offline mode, schedule, pay and safeguarding expectations. |
| Retail / store assistant | Students available for local shifts | Store address, shift duration, weekly off, standing/physical requirements and salary. |
| Delivery / field operations | Students with suitable transport and local availability | Per-order versus fixed pay, fuel/vehicle costs, insurance, safety, location and realistic net earnings. |
| Junior IT / website support | Students with basic coding, WordPress, QA or IT skills | Required skills, mentor, project scope, paid status, work hours and experience expectations. |
| Paid internship | Students seeking experience in a chosen field | Stipend, duration, hours, learning outcomes, mentor, certificate conditions and conversion claims. |

Do not promise a universal ₹25,000–₹30,000 monthly salary to students. This may be possible in some full-time roles, cities, industries or experienced/target-driven roles, but many part-time student roles and internships pay less. Display the actual employer-declared amount and distinguish fixed salary, stipend, incentives, commission, per-task pay and estimated take-home. If a role requires full-time hours, label it clearly so students do not mistake it for a study-friendly role.

### 3.3 Features that can make this genuinely useful

**A. Study + Work Compatibility Score**

Ask the student for available hours, preferred shift, exam date, commute limit, study target and days unavailable. Compare these with the employer's declared schedule. Show a simple explanation such as: “Likely compatible: 4-hour evening shift; your selected study plan has 3 hours remaining.” Do not imply that a score guarantees academic success.

**B. Weekly Study–Work Planner**

A single weekly calendar with work shifts, study sessions, mock tests, exam dates, commute buffers and rest time. Allow students to set a maximum work-hour limit and receive a warning when the combined schedule becomes unrealistic.

**C. Verified Opportunity Card**

Every job card should show employer name, employer verification status, source of listing, job type, location, remote/hybrid/on-site status, salary/stipend range, fixed/incentive split, work hours, weekly off, education, experience, application route, last verified date and report-job action.

**D. Net Earnings Calculator**

Estimate take-home from employer-declared pay after disclosed expenses such as commute, equipment, platform fees (if any), incentives and deductions. Label the output as an estimate; never invent deductions or imply guaranteed earnings.

**E. Student Profile / Skill Passport**

Store education, course, city, languages, availability, skills, projects, certificates, resume and job preferences. Let the user control which information is visible to employers. Do not expose phone number or documents publicly by default.

**F. Career Readiness Checklist**

A guided checklist for resume, email writing, interview preparation, English communication, computer basics, Excel, typing, customer support and role-specific skills. Track completion and link to free learning resources where possible.

**G. English Speaking Practice**

Start with short daily lessons: self-introduction, common interview questions, workplace phrases, phone etiquette, email writing and customer conversations. Include speech practice only after obtaining clear microphone permission. Provide text-first alternatives for users who cannot or do not want to use speech input.

**H. Interview Practice Studio**

Role-based mock interview questions for customer support, BPO, sales, back office, IT support, internships and fresher roles. AI can provide practice feedback, but clearly label it as automated feedback and allow human-reviewed content. Do not claim that completing practice guarantees selection.

**I. Local Opportunity Feed**

Filter by district/city, commute radius, transport availability, language requirement, shift and work mode. Give students the option to select “near my college/home” without making precise location public.

**J. Scam Warning Centre**

Teach students to identify registration fees, interview fees, security deposits, paid training conditions, fake offer letters, requests for OTP/bank PIN, suspicious personal UPI payments and unrealistic salary claims. Let users report listings and employers. Warn users not to pay a recruiter to obtain a job. Investigate reports and suspend suspicious listings pending review.

### 3.4 Trust and employer verification workflow

Employer onboarding should collect and verify:

- Legal/business name and business contact details.
- Company website and official company email where available.
- Authorised recruiter identity and role.
- Business registration or other suitable proof, based on risk and business type.
- Work location and role details.
- Pay structure, working hours, weekly off, employment type and any deductions.
- Whether the employer is the direct employer or a staffing/recruitment agency.
- A declaration that the listing is accurate and does not require candidates to pay recruitment fees.

Verification levels:

1. **Unverified:** listing is not visible publicly until basic checks are completed, or is clearly marked as unverified in a controlled review queue.
2. **Contact checked:** contact channel is checked, but the company is not fully verified.
3. **Business checked:** business identity and recruiter authority have been reviewed.
4. **Listing rechecked:** role, pay, location and availability were recently reconfirmed.

Never use “100% genuine” or “guaranteed job” as a blanket claim. Verification reduces risk but cannot guarantee future employer behaviour. Keep a record of evidence, reviewer, timestamp and changes. Provide a fast report-and-takedown process.

**Critical policy:** Do not charge students an application fee, interview fee, registration fee or security deposit to access a job. Monetise employers for recruitment tools or clearly disclosed optional learning products instead. If a third-party employer asks candidates for money, block or investigate the listing and show a warning.

## 4. Suggested product differentiators — priority order

| Priority | Feature | Why it matters | MVP decision |
|---|---|---|---|
| P0 | Combined student dashboard: government exams + private jobs + study planner | Gives the product a clear identity and one place to return to. | Build first. |
| P0 | Job and employer verification workflow | Trust is essential when students are vulnerable to job scams. | Build before accepting public employer listings. |
| P0 | Filters for hours, shifts, pay type, city, remote and education | Helps students find realistic jobs. | Build first. |
| P0 | Study–work weekly calendar | Makes the student-specific proposition tangible. | Build a simple version first. |
| P0 | Job report, block and moderation queue | Enables fraud response. | Build first. |
| P1 | Skill Passport and resume builder | Helps students apply more effectively. | Add after MVP validation. |
| P1 | English and interview practice | Strong engagement and learning value. | Start with curated text lessons; add AI later. |
| P1 | Net earnings calculator | Helps compare offers transparently. | Add after pay data quality is good. |
| P1 | Local language job explanation | Improves accessibility and comprehension. | Start with 2–3 languages. |
| P2 | AI career coach and role recommendations | Potentially valuable but requires reliable data and safety controls. | Add after sufficient user/job data. |
| P2 | Employer ATS, bulk hiring and interview scheduling | Potential B2B revenue. | Build only after employer demand is validated. |

## 5. Language and state-wise strategy

### 5.1 Yes, support multiple languages—but launch in stages

A multi-language experience is a strong idea for India. However, translating every page into all Indian languages on day one will increase cost and create quality problems, especially for legal notices, eligibility rules and exam terminology.

Recommended rollout:

- **Pilot:** English + Hindi + one state language based on the first launch state. If the pilot is Karnataka, use Kannada; if West Bengal, use Bengali; if Maharashtra, use Marathi.
- **Expansion:** Add Telugu, Tamil, Marathi, Bengali, Gujarati, Malayalam, Punjabi, Odia and other languages based on actual traffic and student demand.
- **Long term:** Work toward broad coverage, potentially including the 22 scheduled languages, only when translation review and support operations can maintain accuracy.

### 5.2 Localization requirements

- Add a language selector visible in the header and account settings.
- Save the preferred language in the user's profile; also support browser/device language as a first-visit suggestion.
- Localize navigation, forms, validation messages, notifications, help pages, learning content and accessibility labels.
- Keep official recruitment body names, advertisement numbers, exam names and important legal terms in their original form; add a reviewed translation alongside them.
- Show the original official notification PDF/link next to any translated summary.
- Never let machine translation silently alter age limits, dates, category rules, qualifications, fees, reservation rules or application instructions.
- Store content with language codes and translation status (draft, machine translated, human reviewed, published, outdated).
- Provide a “Report translation issue” option.
- Support Unicode fonts and test mobile rendering, search, sorting and PDF downloads for each language.
- Search should handle common transliterations and spelling variants where practical.

### 5.3 State-wise personalization

Let users select home state, preferred work states, exam states, district/city and language. Use these preferences to rank state recruitment, local private jobs, state-specific exam calendars and local career events. Do not assume that a user can apply to a state job just because it appears in the feed; show domicile, language, residency and other eligibility restrictions from the official notice.

## 6. Monetization and what to charge

### 6.1 Recommended principle

Keep basic government-job discovery, official-source links, basic private-job search and the ability to apply through the employer's official route free for candidates. NCS explicitly says its government services are free; students are price-sensitive and should not be charged just to see a job or apply for employment.

Monetize optional value, not access to a job:

- Candidate premium: advanced alerts, study planner enhancements, saved comparison, mock-test analytics and premium practice content.
- Learning products: optional interview practice packs, English speaking practice and role-specific courses.
- Employer plans: paid job posting, verified employer dashboard, applicant management and hiring analytics, subject to a clear employer verification policy.
- Institutional plans: colleges/coaching centres can purchase career-readiness dashboards, job fairs or student workshops.
- Carefully disclosed sponsorships/ads, never disguised as official notices or job recommendations.

Do not charge a percentage of a candidate's salary or collect money from candidates for interviews, recruitment registration or guaranteed placement.

### 6.2 Candidate pricing to test (not final pricing)

| Plan | Suggested test price | What it includes |
|---|---:|---|
| Free | ₹0 | Public job discovery, official source links, basic filters, basic profile, limited saved jobs and basic reminders. |
| Student Plus monthly | ₹49–₹79/month | More alerts, study-work planner, progress tracking and selected practice material. |
| Student Plus annual | ₹399–₹599/year | Same premium features at a lower effective monthly cost. |
| Mock test pack | ₹49–₹149 per pack | Clearly described test series or practice pack; do not lock official job information behind it. |
| Career readiness pack | ₹99–₹299 one-time | Structured interview, resume or communication practice content. |

Test willingness to pay with real pre-orders or a small pilot; do not assume that a large number of free users will convert. Offer a scholarship/free-access route for students who cannot pay. Do not use dark patterns or automatic renewals without clear consent and cancellation.

### 6.3 Employer-side pricing to test

| Employer product | Initial pricing hypothesis | Notes |
|---|---:|---|
| Single verified job post | ₹499–₹1,499 per listing | Only after employer verification and real candidate traffic. |
| Small employer monthly plan | ₹2,999–₹7,999/month | Limited active jobs and applicant tools. |
| College/institution plan | Custom pilot | Price based on student count and services delivered. |

These are validation hypotheses, not market-verified rates. Interview local employers and staffing firms. Do not sell “guaranteed applicants” or “guaranteed hires.”

### 6.4 Simple revenue examples

- 1,000 paying users × ₹499/year = ₹4,99,000 gross annual subscription revenue.
- 5,000 paying users × ₹499/year = ₹24,95,000 gross annual subscription revenue.
- 10,000 paying users × ₹499/year = ₹49,90,000 gross annual subscription revenue.

These are arithmetic examples, not forecasts. They exclude GST/taxes, payment fees, refunds, marketing, support, content, salaries and infrastructure. Revenue is not profit.

## 7. Annual server and operating cost estimate

### 7.1 Important assumptions

These are planning ranges for a small MVP, not a cloud-provider quote. Actual cost depends on active users, traffic, database size, file downloads, backups, SMS/OTP volume, email volume, monitoring, availability targets and region. Cloud prices can change. Use the provider's live calculator before purchasing.

Suggested initial deployment:

- React frontend served as static assets through a CDN or static hosting.
- One Java Spring Boot application initially (modular monolith; do not start with many microservices).
- MySQL database with automated backups.
- Object storage for resumes and permitted documents; avoid storing identity documents unless truly required.
- Email service for alerts; SMS/WhatsApp/OTP only when necessary and after pricing checks.
- Monitoring, logs, domain, TLS and backups.
- One production environment and a low-cost staging environment.

### 7.2 Indicative yearly infrastructure budget

| Stage | Example usage assumption | Indicative infrastructure budget/year | What it may cover |
|---|---|---:|---|
| Development / closed pilot | Founder testing and a few hundred early users | ₹15,000–₹40,000 | Small VPS/app host, database on same or small managed service, domain, basic backups and low-volume email. |
| Early public MVP | Roughly 1,000–10,000 monthly active users, modest traffic | ₹40,000–₹1,20,000 | Better app capacity, separate database or managed database, backups, storage, CDN, logs and email. |
| Growing product | Roughly 10,000–50,000 monthly active users, increasing traffic | ₹1,20,000–₹4,00,000 | Larger app/database resources, staging, monitoring, backups, CDN and more messaging. |
| Higher traffic | 50,000+ monthly active users or heavy exam-season spikes | ₹4,00,000–₹12,00,000+ | Capacity planning, multiple app instances, managed database, load balancing, observability and stronger backup/recovery. |

These user counts are only rough planning labels; monthly active users alone do not determine cost. A website with large PDFs, heavy mock tests, high concurrent traffic or frequent SMS can cost much more than a text-heavy site with the same number of users.

### 7.3 Example low-cost AWS starting point

AWS Lightsail's official pricing page shows Linux bundles starting at about US$5/month, with larger bundles such as US$12/month (2 GB RAM) and US$24/month (4 GB RAM) shown on its pricing page. Mumbai-region transfer allowances are lower than many other regions, so check the regional allowance and overage conditions. A 4 GB server can be a starting point for a small Java application, but do not assume it can safely host a growing production workload and database indefinitely.

A rough planning example:

- App VPS: 4 GB class, approximately US$24/month before applicable taxes and add-ons.
- Database: separate managed database or a separate server when reliability matters.
- Domain, storage, backups, CDN, email and monitoring: budget separately.
- Staging environment: small and scaled down, or turned off when not needed where safe.

Do not deploy Kubernetes for the first MVP just to demonstrate Kubernetes knowledge. A single well-managed app deployment plus database, backups and monitoring is cheaper and easier to operate. Add containers and CI/CD early if useful; add Kubernetes only when operational needs justify it.

### 7.4 Other cost items people often forget

| Item | Budgeting advice |
|---|---|
| Domain and DNS | Usually a modest yearly amount; renewals can differ from first-year promotional pricing. |
| Email | Estimate monthly transactional email volume and attachment usage. |
| SMS / OTP | This can become a significant variable cost. Avoid SMS for every event; use email/push where suitable and price SMS routes before launch. |
| WhatsApp notifications | Requires approved business messaging setup and template/usage pricing; do not assume it is free. |
| Payment gateway | Razorpay's public pricing page currently lists a standard domestic platform fee of 2% + GST per successful transaction, with terms and exceptions. Confirm current commercial terms before launch. |
| Object storage and CDN | Cost depends on document size, downloads and outbound bandwidth. Compress and cache public assets. |
| Backups | Keep automated database backups and test restores. Backups are not useful unless recovery has been tested. |
| Monitoring and logs | Set retention limits and alerts; uncontrolled logs can increase bills. |
| AI APIs | Keep AI out of the critical path initially. Add a per-user budget, rate limits, caching and a fallback to curated content. |
| Human operations | Job verification, translation review, support and moderation may cost more than the server. Include staff/contractor cost in the business plan. |

### 7.5 Cost-control actions

1. Start with a modular monolith rather than separate microservices.
2. Serve React static files through a CDN/static host.
3. Compress images and PDFs; cache public job pages.
4. Use database indexes and pagination; do not load thousands of jobs in one request.
5. Keep file uploads private and time-limited; scan uploads where appropriate.
6. Use email for low-priority notifications; reserve SMS for high-value reminders and OTP.
7. Set cloud budgets and billing alerts before production.
8. Track cost per 1,000 active users and cost per notification.
9. Do not use an LLM to generate every job summary on every page load; prepare reviewed summaries and cache them.
10. Run load tests before major recruitment-result/exam announcement spikes.

## 8. Revised navigation and dashboard design

### Public navigation

- Home
- Government Jobs
- Private Jobs
- Part-time & Weekend Jobs
- Internships & Apprenticeships
- Exams & Results
- Mock Tests
- Skills & English Practice
- Career Guidance
- Pricing
- Sign in / Register

### Candidate dashboard sections

1. **Your next steps:** recommended government jobs, private jobs and skill actions.
2. **Government exam tracker:** saved exams, eligibility status, application deadlines, admit cards, results and official source links.
3. **Earn while studying:** jobs matching available hours, commute, skills and language.
4. **Weekly planner:** work shifts, study sessions, mock tests and rest.
5. **Career readiness:** resume status, English practice, interview preparation and skills.
6. **Applications:** jobs saved/applied through external employer route; do not claim application status unless the employer integration confirms it.
7. **Trust centre:** saved employers, reported jobs, safety guidance and privacy settings.

### Admin dashboard additions

- Employer onboarding and verification queue.
- Job listing review and expiry queue.
- Salary/pay-structure validation checklist.
- Candidate reports and scam investigation queue.
- Employer suspension and appeal history.
- Translation review and version management.
- Job freshness SLA dashboard.
- Metrics for fake-job reports, stale jobs, expired listings, application click-outs and user complaints.

## 9. Backend and data model additions

Add these modules to the existing modular monolith:

- `employer`: employer accounts, business profile, recruiter users and verification status.
- `privatejob`: private job listings, job types, pay structures, schedules, skills, expiry and external application URLs.
- `internship`: internship/apprenticeship-specific details, stipend, duration, learning outcomes and mentor information.
- `jobverification`: evidence, checks, reviewer, timestamps, verification level and recheck schedule.
- `jobreport`: candidate reports, reason, evidence, moderation status and resolution.
- `studentplanner`: availability, study schedule, work shifts, exam calendar and compatibility calculation.
- `skillprofile`: candidate skills, language proficiency, projects, resume metadata and certificates.
- `learning`: curated lessons, English practice, interview question sets and progress.
- `localization`: language catalogue, translations, review status and content version.
- `notification`: user preferences, templates, delivery status, retry policy and provider cost metadata.

Suggested new tables (adapt to the existing schema rather than duplicating equivalent tables):

- `employers`, `employer_users`, `employer_verification_documents`, `employer_verification_events`
- `private_jobs`, `private_job_skills`, `private_job_schedules`, `private_job_compensation`
- `internship_details`, `apprenticeship_details`
- `job_verification_checks`, `job_reports`, `job_moderation_actions`
- `candidate_availability`, `candidate_skills`, `candidate_languages`, `candidate_job_preferences`
- `study_work_plans`, `study_work_plan_items`
- `learning_modules`, `learning_lessons`, `learning_progress`, `interview_practice_attempts`
- `languages`, `localized_content`, `translation_reviews`
- `notification_preferences`, `notification_deliveries`

For pay, avoid a single ambiguous salary string. Store `pay_type` (fixed_monthly, hourly, stipend, commission, per_task, range, unpaid), `min_amount`, `max_amount`, `currency`, `period`, `fixed_component`, `variable_component`, `deductions_disclosed`, and `employer_confirmed_at`. Render a human-readable summary from structured fields.

## 10. API additions

Public candidate APIs:

- `GET /api/v1/private-jobs` — filters: city, state, job type, work mode, hours, shift, pay type, education, language, experience and skills.
- `GET /api/v1/private-jobs/{jobId}` — full job details, employer verification level, source and last checked timestamp.
- `GET /api/v1/internships` — stipend, duration, schedule, skills and application filters.
- `GET /api/v1/employers/{employerId}/public-profile` — only approved public employer details.
- `POST /api/v1/job-reports` — report a suspicious or inaccurate listing.
- `GET /api/v1/candidate/availability` and `PUT /api/v1/candidate/availability`.
- `GET /api/v1/candidate/study-work-plan` and `PUT /api/v1/candidate/study-work-plan`.
- `GET /api/v1/candidate/job-matches` — explain the matching factors, not only a hidden score.
- `GET /api/v1/learning/modules` and `POST /api/v1/learning/progress`.
- `GET /api/v1/locales` and `PUT /api/v1/candidate/language-preference`.

Employer APIs (authenticated employer role):

- `POST /api/v1/employer/jobs`
- `PUT /api/v1/employer/jobs/{jobId}`
- `GET /api/v1/employer/jobs`
- `GET /api/v1/employer/applicants` (only where candidate consent and platform workflow allow it)
- `POST /api/v1/employer/verification-submissions`

Admin APIs (strict role and audit logging):

- `GET /api/v1/admin/employers/pending-verification`
- `POST /api/v1/admin/employers/{employerId}/verification-decision`
- `GET /api/v1/admin/job-reports`
- `POST /api/v1/admin/private-jobs/{jobId}/moderation-decision`
- `POST /api/v1/admin/translations/{contentId}/review-decision`

Do not expose verification documents, personal IDs, private candidate information or internal risk notes through public endpoints.

## 11. Revised delivery roadmap

### Phase 0 — Validation (before coding the full platform)

- Interview 30–50 students across at least two education levels and more than one state.
- Interview 10–15 small/medium employers and staffing partners.
- Compare their existing workflow with NCS, Apna, WorkIndia, Internshala and government job-information portals.
- Collect sample real job listings and check what employers can prove about pay, shift and identity.
- Create a clickable prototype and test whether students understand the difference between government jobs, private jobs, internships and paid courses.
- Decide the first state, city and languages based on actual demand.

### Phase 1 — Focused MVP

- Government job catalogue with official-source links, last verified timestamp and admin review.
- Private jobs and internships with a small manually verified employer pool.
- Student profile and preference filters.
- Study-work availability and basic weekly planner.
- Job report/scam moderation workflow.
- English/Hindi plus one state language, with human review of critical content.
- Free candidate access for core job discovery and applications.

### Phase 2 — Student career tools

- Resume builder and skill passport.
- English communication and interview practice.
- Basic mock tests and learning progress.
- Job compatibility explanation and net earnings estimator.
- Candidate notifications with preferences and opt-out.

### Phase 3 — Monetization experiments

- Test optional candidate premium pricing with a small cohort.
- Test employer paid job posts only after the platform has relevant candidates and strong verification.
- Pilot college partnerships and career workshops.
- Measure refund rates, complaints, conversion and retention—not just registrations.

### Phase 4 — Scale and intelligent matching

- More states and languages.
- Employer self-service with moderation.
- Better recommendations and fraud-risk signals.
- AI career assistant grounded in approved content and transparent sources.
- Scale infrastructure only after measuring actual traffic and bottlenecks.

## 12. Success metrics

Track metrics that show real value and safety:

- Percentage of government listings with valid official source and recent verification.
- Percentage of private listings with completed employer checks.
- Stale/expired listing rate.
- Job report rate and time to moderation decision.
- Candidate job application click-through and employer response rate where measurable.
- Number of students who complete a verified interview or employment outcome (only count outcomes with evidence/consent).
- Study planner weekly active usage and schedule completion.
- Learning module completion and mock-test improvement.
- Candidate retention after 30 and 90 days.
- Premium conversion, refunds and cancellation rate.
- Infrastructure cost per 1,000 monthly active users.
- Candidate complaints involving fees, fraud, misleading pay or privacy.

Do not optimize only for page views, registrations or number of job listings. A smaller catalogue of current, legitimate and relevant jobs is more valuable than a huge stale catalogue.

## 13. Legal, safety and privacy additions

- Clearly identify SarkariPath as an independent private platform, not a government website or recruitment authority.
- Do not use government emblems, seals, logos, confusing domain names or visual identity that implies official affiliation.
- Link to official recruitment notices and application portals; the recruiting authority's notice is the final source for eligibility, fees, dates and selection.
- Do not scrape sites in breach of terms, access controls or copyright. Prefer official feeds, permitted APIs, direct employer submissions and human research. Store source URLs and attribution; get legal advice on content reuse.
- Do not collect candidate government application passwords, OTPs, bank PINs or payment credentials.
- Minimize sensitive documents. If a resume or certificate is uploaded, explain purpose, visibility, retention and deletion.
- Obtain clear consent before sharing candidate profiles with employers.
- Provide account deletion, data access/correction and privacy controls as required by applicable Indian law.
- Review applicable Indian data protection, consumer protection, advertising, labour and intermediary obligations with qualified counsel before launch.
- Ensure under-18 users are handled carefully; consider restricting job applications to eligible adults and obtaining legal advice on age-related obligations.
- Do not promise a job, salary, exam selection or guaranteed placement.

## 14. Official research references

The following sources were reviewed for this addendum. Recheck current content and pricing before implementation.

1. Sarkari Result — https://www.sarkariresult.com/
2. FreeJobAlert latest notifications — https://www.freejobalert.com/latest-notifications/
3. FreeJobAlert state government jobs — https://www.freejobalert.com/state-government-jobs/
4. National Career Service — https://www.ncs.gov.in/
5. Testbook — https://testbook.com/
6. Apna — https://www.apna.co/
7. WorkIndia jobs — https://www.workindia.in/jobs/
8. Internshala — https://internshala.com/
9. Internshala jobs guide — https://internshala.com/blog/internshala-for-jobs/
10. AICTE National Internship Portal / Internshala programme information — https://internship.aicte-india.org/internships/internshala
11. AWS Lightsail pricing — https://aws.amazon.com/lightsail/pricing/
12. AWS Lightsail data transfer FAQ — https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-data-transfer-allowance.html
13. Google Cloud Run pricing — https://cloud.google.com/run/pricing
14. Razorpay pricing — https://razorpay.com/pricing/

## 15. Final recommendation

Build the first version for one clear audience: **students preparing for government exams who also need a safe, realistic way to earn or gain experience.**

Do not attempt to build a full job portal, a full coaching platform, a full recruitment ATS and an AI assistant all at once. First validate the student problem, secure a small pool of trustworthy employers, and deliver a high-quality government-job catalogue plus student-friendly job matching and a study-work planner.

The product's strongest promise should be practical and honest: help students make better career decisions, avoid misleading jobs, manage their time and discover verified opportunities. The platform cannot guarantee selection or income; it can make the path clearer and safer.
