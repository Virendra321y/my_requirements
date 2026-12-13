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
