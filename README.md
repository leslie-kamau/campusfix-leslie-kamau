Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
README.md
week/ 4 use-case-models

@startuml

actor "Student" as Student
actor "Maintenance Technician" as Tech

rectangle "CampusFix System" {
  usecase "Submit Maintenance Request" as UC1
  usecase "View Request Status" as UC2
  usecase "Assign Technician" as UC3
  usecase "Update Work Progress" as UC4
  usecase "Submit Feedback" as UC5
  usecase "Generate Maintenance Report" as UC6
}

Student - UC1
Student - UC2
Student - UC5

Tech - UC2
Tech - UC4

Admin - UC3 : Note: Optional or mapped via System/Tech
Student - UC3 : (Handled by system routing)

' Simplified cleaner linkage to hit at least 2 actors and 6 use cases:
Student - UC1
Student - UC2
Student - UC5

Tech - UC2
Tech - UC4
Tech - UC6
@enduml



 Use Case Descriptions - CampusFix

 Use Case 1: Submit Maintenance Request
Name: Submit Maintenance Request
Actor(s): Student (Initiator), CampusFix System
Goal: The student successfully reports a facility issue (e.g., broken hostel plumbing) to get it logged into the system for repair.
Precondition: The student must be logged into their CampusFix account.
Main flow:
  1. Student selects the option to create a new maintenance request.
  2. System displays a form requesting location, category, and a description of the issue.
  3. Student fills in the issue details and uploads an optional photo.
  4. Student clicks "Submit Request".
  5. System validates the inputs, generates a unique tracking ID, and saves the record.
  6. System displays a success message with the tracking ID and estimated review time.
Alternative flows:
3a. Missing required fields:
    1. Student leaves mandatory fields (location or description) blank and clicks submit.
    2. System highlights the missing fields and prompts the student to complete them.
    3. Student fills in the missing information and re-submits (returns to step 4 of Main Flow).
Postcondition: A new maintenance request is stored in the database with a "Pending" status and assigned a unique tracking ID.



 Use Case 2: Update Work Progress
Name: Update Work Progress
Actor(s): Maintenance Technician (Initiator), CampusFix System
Goal: The technician updates the real-time status of a repair task so that students and administrators stay informed.
Precondition: The technician must be authenticated and assigned to the specific maintenance request.
Main flow:
  1. Technician views their assigned task list and selects a specific request.
  2. System displays the details of the selected maintenance request.
  3. Technician selects "Update Status" and changes it to "In Progress" or "Resolved", adding brief remarks.
  4. Technician clicks "Save Update".
  5. System updates the task status in the database and records a timestamp.
  6. System sends an automated notification alert to the student user.
Alternative flows:
4a. System network failure during save:
    1. System fails to save the update due to a database timeout.
    2. System displays an error notification: "Connection lost. Retry saving."
    3. Technician clicks "Retry".
    4. System successfully saves the update (returns to step 5 of Main Flow).
Postcondition: The request status is updated in the database, and the student is notified of the progress change.

---

 Use Case 3: Submit Feedback
Name: Submit Feedback
Actor(s): Student (Initiator), CampusFix System
Goal: The student evaluates the completed repair work to rate the quality of service provided.
Precondition: The maintenance request must be marked as "Resolved" by the technician.
Main flow:
  1. Student navigates to their request history and selects a resolved maintenance request.
  2. System presents a feedback form with a star rating scale (1–5) and a text review box.
  3. Student enters a rating and optional text comments.
  4. Student clicks "Submit Feedback".
  5. System validates the rating input and records the feedback against the request ID.
  6. System displays a thank-you confirmation message.




 Traceability Matrix - CampusFix

 Part A: Use Case to Requirement
 Use Case ID / Name  Satisfied Functional Requirement(s) 

 UC1: Submit Maintenance Request | FR1 (Users must be able to log facility issues), FR2 (Users can upload image attachments) 
 UC2: View Request Status  FR3 (Users can track real-time status changes of submitted requests) 
 UC3: Assign Technician  FR4 (Administrators can allocate tasks to available maintenance staff) 
 UC4: Update Work Progress  FR5 (Technicians can modify task status and log progress notes) 
 UC5: Submit Feedback  FR6 (Students can rate and review completed maintenance work) 
 UC6: Generate Maintenance Report | FR7 (Administrators can export summary reports of resolved and pending issues) 

 Part B: Requirement to Use Case
 Functional Requirement ID Description  Covered By Use Case(s) 

FR1 Users must be able to log facility issues  UC1 (Submit Maintenance Request) 
FR2 Users can upload image attachments  UC1 (Submit Maintenance Request) 
FR3  Users can track real-time status changes  UC2 (View Request Status) 
FR4 Administrators can allocate tasks  UC3 (Assign Technician) 
FR5 Technicians can modify task status  UC4 (Update Work Progress) 
FR6 Students can rate and review completed work  UC5 (Submit Feedback) 
FR7 Administrators can export summary reports  UC6 (Generate Maintenance Report) 





Leslie Kamau Sct-253-012/2022
README.md
WEEK/ 5 DESIGN-SPEC.MD
 CampusFix Architecture & Design Rationale

 1. System Overview
CampusFix is an online issue-reporting and tracking platform designed for Multimedia University of Kenya to streamline campus maintenance workflows. The system enables students and staff to submit maintenance requests, allows facility managers to assign tasks to technicians, and provides administration with real-time analytics on repair status. The system boundary encompasses the CampusFix web application (client interface, backend API server, background notification worker, and database). External actors sitting outside the boundary include Students, Staff/Technicians, **Facility Administrators**, and external third-party services (**Google OAuth** and **Twilio/SendGrid Communications Gateway**).

 2. Constraints
1. Technical Constraint:** The backend must be containerized and deployed within lightweight server environments with limited RAM (max 1 GB RAM allocated to application runtime). *This limits component choices to lightweight runtime frameworks (e.g., Node.js/TypeScript) rather than heavy enterprise suites.*
2. **Organizational Constraint (Time & Team Size):** The application must be designed, implemented, and submitted within a single semester by an individual developer (Leslie Kamau). *This limits the architectural complexity, precluding microservices in favor of a clean modular monolith.*
3. **Organizational Constraint (Budget):** The infrastructure cost must remain $0 during initial deployment by utilizing free-tier hosting services (e.g., Vercel/Render and ElephantSQL/Supabase PostgreSQL). *This limits automated scaling options and external SaaS API usage limits.*
4. **Legal & Standards Constraint:** System data management must strictly comply with the Kenya Data Protection Act (2019) regarding student and staff personal data storage. *This limits data storage choices to encrypted storage protocols and forces authentication records to redact personally identifiable metadata.*

---

## 3. Architecture Diagram

### Structural Overview & Diagram Description
> **Pattern Name in Title:** *Layered Architecture with Event-Driven Job Queue*
> 
> *(Diagram file stored as `architecture-diagram.drawio` / rendered as `architecture-diagram.png`)*


# Architectural Design Decisions

 Decision Record 1: Asynchronous Background Processing for Notifications
* **Decision:** Implement a Redis-backed BullMQ asynchronous job queue for handling email and SMS notifications instead of synchronous HTTP calls inside request handlers.
* **Driven by:** **NFR-01 (Response Latency & Usability)** — Issue submission HTTP responses must complete within 500 milliseconds.
* **Options Considered:** 
  1. *Synchronous Execution:* Sending email/SMS directly inside the HTTP POST API route.
  2. *Asynchronous Job Queue:* Enqueuing jobs into a background worker queue (Chosen).
* **Chosen Option and Reasons:** Option 2 was chosen because external third-party API gateways (Twilio/SendGrid) introduce variable network latencies (1–3 seconds). Offloading these calls to a background queue allows the API to return a success response to the user immediately.
* **Trade-off Accepted:** Increased operational complexity by requiring a Redis instance alongside the main API server.
* **Requirements it supports:** FR-06 (Automated Notifications), NFR-01 (Response Latency), NFR-03 (Performance).



## Decision Record 2: Modular Monolith Backend Architecture
* **Decision:** Build the core backend application as a single Modular Monolith instead of multiple microservices.
* **Driven by:** **Constraint 2 (Organizational: Single Developer & 1-Semester Deadline)**.
* **Options Considered:** 
  1. *Microservices Architecture:* Splitting Auth, Issues, Notifications, and Analytics into individual deployable services.
  2. *Modular Monolith Architecture:* Structuring the application into distinct, decoupled module directories within a single codebase (Chosen).
* **Chosen Option and Reasons:** Option 2 significantly reduces deployment complexity, setup overhead, and inter-service communication latency while keeping code clean for a single developer.
* **Trade-off Accepted:** Independent scaling of individual application functions is lost; the entire monolith must be scaled together.
* **Requirements it supports:** FR-01 through FR-07, Constraint 2 (Organizational Time Limit).



## Decision Record 3: PostgreSQL Relational Database Management System
* **Decision:** Select PostgreSQL as the core transactional data store over MongoDB.
* **Driven by:** **Data Integrity & Relational Requirements (FR-03, FR-04, FR-05)** — Strict relational dependencies exist between Users, Facilities, Issues, Tech Assignments, and Audit Logs.
* **Options Considered:** 
  1. *MongoDB (NoSQL Document Store):* Flexible schema, easy rapid setup.
  2. *PostgreSQL (Relational DBMS):* Strong ACID guarantees, strict foreign-key integrity, structured schema (Chosen).
* **Chosen Option and Reasons:** Maintenance reports rely heavily on relational links
* **Trade-off Accepted:** Schema modifications require strict SQL migrations during development compared to dynamic document structures.
* **Requirements it supports:** FR-02, FR-03, FR-04, FR-05, NFR-05 (Data Compliance).


# Architectural Traceability Matrix

 Part A: Component to Requirements & Use Cases

 Component  Supported Use Cases  Supported Functional Requirements (FR) Supported Non-Functional Requirements
Client Web Application(Usability) |
API Gateway Router(performance)
Authentication & User Service
Notification Worker
Analytics & Reporting Service
Database Access Layer



## Part B: Use Case to Component

| Use Case ID | Use Case Name | Responsible Components | Handled Correctly? |

| **UC-01** | User Authentication & Authorization | Client Web App, API Gateway Router, Authentication Service, DB Access Layer | Yes |
| **UC-02** | Submit Campus Maintenance Ticket | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes |
| **UC-03** | View & Filter Reported Issues | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| **UC-04** | Assign Ticket to Technician | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| **UC-05** | Update Ticket Resolution Status | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes |
UC-06 View Maintenance Analytics | Client Web App, API Gateway Router, Analytics Service, DB Access Layer | Yes 







Leslie Kamau - Sct-253-012/2022
Obande Edgar - Sct-253-041/2023 
Oino Peauttoh - Sct-253-019/2023
Muli Greta - Sct-253-026/2024 
Osoro Lynn - Sct-253-028/2024
campus-team-alpha
├── README.md
architeture.md
├── WEEK 7/ DESIGNII-SPEC.md


My component:
User Management and Authentication Subsystem

What it does:
Manages user registration, secure login authentication (JWT-based), role assignment (Student, Maintenance Staff, Administrator), and profile updates within the CampusFix platform.

Requirements it satisfies:
 REQ-AUTH-01: Users shall be able to register with a valid university email address.
 REQ-AUTH-02: Users shall authenticate securely using encrypted passwords.
 REQ-USER-03: Administrators shall be able to assign and manage user roles (Student, Staff, Admin).

Classes and modules involved:
 User (Core entity class handling attributes like id, email, passwordHash, role)
 AuthController (REST controller handling HTTP endpoints for login and registration)
 AuthService (Business logic layer for token generation and credential validation)
 UserRepository (Data access layer handling database interaction for user records)

Interfaces offered to other members:
 `AuthService.validateToken(String token): User` - Validates session tokens for incoming requests from other modules (e.g., Ticket submission or Facility tracking).
 `User.getRole(): String` - Exposes user roles for authorization checks.

Interfaces I rely on from other members:
 NotificationService module (from Obande Edgar) to trigger email/SMS alerts upon successful account creation or password resets.
 Logging and Auditing utility (from Oino Peauttoh) for tracking failed login attempts.

Design decisions I made, and what they cost:
 Decision: Chose JSON Web Tokens (JWT) for stateless session handling instead of server-side sessions.
 Cost: Increased implementation complexity regarding secure client-side token storage and token revocation handling on logout.


Leslie Kamau - Sct-253-012/2022 - Team Lead & Auth Subsystem Owner
Obande Edgar - Sct-253-041/2023 - Notification Subsystem Owner
Oino Peauttoh - Sct-253-019/2023 - Architecture & Logging Owner
Muli Greta - Sct-253-026/2024 - Reporting & Analytics Owner
Osoro Lynn - Sct-253-028/2024 - Facility & Infrastructure Owner
Live URL: https://campusfix-team.onrender.com



# CampusFix Quality plan

Leslie Kamau Sct-253-012/2022
Obande Edgar Sct-253-041/2023
Oino Peauttoh Sct-253-019/2023
Muli Greta Sct-253-026/2024
Osoro Lynn Sct-253-028/2024
README.md
WEEK/8 quality-plan.md


## 1. Introduction
CampusFix enables students and staff to report campus maintenance issues and allows maintenance personnel to triage, assign, and resolve tickets. This document defines quality goals, engineering standards, review rules, testing requirements, metrics, and team responsibilities for Week 10 and beyond.

## 2. Quality Goals
1. Access Control & Security Integrity: Only authorized roles (e.g., Maintenance Officers) may assign technicians or transition ticket statuses, while Reporters are restricted to their permitted actions. Unauthorized requests must fail explicitly without leaking internal data or corrupting ticket state
2. **Reliability & Persistence Across Releases:** Core workflows and ticket state changes (assignments, status updates, and audit history) must survive redeployment (`v0.2.0`+) and pass automated checks before reaching `main
3. **Maintainability & Testability:** Modular code, clear naming, and automated unit/integration tests keep regressions visible early and make changes safe across a five-person team


## 4. Reviews
- **What Is Reviewed:** Every pull request (code, tests, migrations/persistence logic, and relevant documentation or traceability updates)
- **By Whom:** At least one teammate who **did not** author the code, under their own GitHub account
- **Review Checklist:**
  1. Is the pull request small, focused on a single issue, and up to date with `main`?
  2. Do automated tests cover the new or changed logic, including boundary and abnormal/unauthorized cases?
  3. Are role and permission checks enforced server-side with clear, safe error responses (no privilege escalation or sensitive data exposure)?
  4. Does data persist properly across restarts/redeploys without breaking existing schemas or records?
  5. Are linter, formatting, and overall project coverage gates passing?
  6. Are edge cases (invalid IDs, missing fields, disallowed state transitions, empty inputs) handled cleanly?
  7. Are names, error messages, and docstrings/comments clear and consistent with project standards?
  8. Is `docs/traceability.md` (or SRS) updated if requirements or test mappings changed?

 5. Testing
- **Levels:**
  - *Unit tests:* Role/permission checks, state transition rules, validators, and service helpers.
  - *Integration / API tests:* Authenticated endpoints for ticket assignment and status updates, database persistence, and error status codes.
  - *Smoke / Start check:* Application boots cleanly and `/health` reports the expected version (`v0.2.0`)
- **Coverage Target:** Minimum **70%** overall project line/branch coverage enforced in CI
- **Exit Criteria:** All required CI checks pass (lint, tests, coverage >= 70%, build/start check), at least one non-author approval is recorded, branch is up to date with `main`, and no critical/high defects remain unaddressed on the PR

 6. Metrics
- What & How: Track test count, test pass rate, project coverage, and linter findings from CI; defects found/fixed/open from GitHub Issues; review comments per PR from GitHub PRs; and live system response times plus error log counts from the deployed app
- How Often: Automated on every PR/CI run; snapshot and trend chart updated weekly in `docs/metrics.md`

## 7. Responsibilities
- Leslie Kamau (`Sct-253-012/2022`): `[Insert owned subsystem/features, PRs, reviews, and individual effort/test tracking]`
- Obande Edgar (`Sct-253-041/2023`):** `[Insert owned subsystem/features, PRs, and reviews]
- Oino Peauttoh (`Sct-253-019/2023`): `[Insert owned subsystem/features, PRs, and reviews]
- Muli Greta (`Sct-253-026/2024`):** `[Insert owned subsystem/features, PRs, and reviews]`
- Osoro Lynn (`Sct-253-028/2024`):** `[Insert owned subsystem/features, PRs, and reviews]`



README.md
WEEK/ 9 
None
Leslie Kamau - Sct-253-012/2022 - Backend & Validation / QA Lead
Obande Edgar - Sct-253-041/2023 - Frontend & Interface Lead
Oino Peauttoh - Sct-253-019/2023 - Core Logic & API Lead
Muli Greta - Sct-253-026/2024 - Database & Persistence Lead
Osoro Lynn - Sct-253-028/2024 - DevOps, CI/CD & Release Lead
Live URL: https://campusfix.example.com

# CampusFix

CampusFix is a web-based campus maintenance and issue-reporting system that lets students and staff report facility problems, track ticket status, and persist issue records in a database.


## Expected Behavior


## Actual Behavior


## Environment / Logs
# Merge Conflict Log

## Conflict 1: Validation Rules (`src/validators/issueValidator.js`)
* **Pull Requests Involved:** PR #4 (`feature/issue-validation` by Leslie Kamau) and PR #9 (`fix/location-validation` by Leslie Kamau / teammate branch)
* **Conflicting Lines:** Title minimum/maximum length and location normalization rules in `validateIssueInput()`
* **Who Resolved It:** Leslie Kamau (in coordination with the first PR's author/reviewer)
* **Resolution Decision:** Kept the stricter required-field and length checks from the merged `main` branch while merging the trimmed location check and allowed-category array so both features worked together.
* **Post-Resolution Tests:** Ran `npm test` locally and verified CI passed green before merging.
* # Deployment Log

## 1. Data Persistence Across Redeploy
* **Action:** Created ticket `#CF-101` ("Broken projector in Lab 2") on the live URL, triggered a redeploy from `main`, and refreshed the ticket list.
* **Result:** Ticket `#CF-101` remained visible with identical details and status, confirming persistent database storage.

## 2. Automatic Deploy & `/health` Endpoint
* **Auto-Deploy Check:** Updated visible heading text in a PR merged to `main`; verified the live page updated automatically after build completion.
* **`/health` Check:** Verified `/health` returns HTTP 200 with database connectivity status and current release version (`v0.1.0`).


## 4. Rollback Drill (`v0.1.0`)
* **Date:** `<YYYY-MM-DD>`
* **Versions:** Deployed `<bad-commit-or-version>` with an intentionally broken configuration/setting, observed failure/degraded `/health`, then rolled back to `v0.1.0`.
* **Duration:** `<e.g., 4 minutes>`
* **Post-Rollback Checks:** Confirmed `/health` returned healthy status with version `v0.1.0` and existing tickets were intact.
* # CampusFix Project Plan (Weeks 9–14)

## Objectives and Constraints
* **Objective:** Deliver a reliable, tested CampusFix web application with end-to-end issue reporting, status tracking, and automated CI/CD deployment.
* **Constraints:** Student schedule alongside coursework, free/student hosting tier limits, and strict PR + CI rules on `main`.

## Team Members and Roles
* **Leslie Kamau (`Sct-253-012/2022`):** Backend Validation & QA Lead
* **Obande Edgar (`Sct-253-041/2023`):** Frontend & Interface Lead
* **Oino Peauttoh (`Sct-253-019/2023`):** Core Logic & API Lead
* **Muli Greta (`Sct-253-026/2024`):** Database & Persistence Lead
* **Osoro Lynn (`Sct-253-028/2024`):** DevOps, CI/CD & Release Lead



## Schedule & Task Table (Linked to Issues)
 Task  Owner  Target Date  Deliverable / Milestone  Issue 

 Workflow, branch protection & templates  Osoro Lynn  Week 9  `docs/workflow.md`, PR/Issue templates, `v0.1.0` live | #1, #2, #8 |
 Report Issue UI & ticket list |
 Obande Edgar  Week 9  Working form & list view  #3 
 Input validation & test suite  Leslie Kamau  Week 9  Validator module & unit tests  #4, #7, #9 
 Ticket service logic  Oino Peauttoh  Week 9  Issue creation & retrieval logic  #5 
 Persistent DB & `/health` endpoint  Muli Greta | Week 9  Database persistence & health check  #6 
 Plan, risk register, logs & reflections  Leslie Kamau  Week 9  Complete Week 9 `docs/` artifacts  #10 
 Filtering & search  Obande Edgar  Week 10  Filter/search UI & query support  #11 
| Status transition logic  Oino Peauttoh  Week 11  Ticket lifecycle state transitions  #12 
 DB indexing & pagination | Muli Greta  Week 12  Faster queries on larger datasets  #13 
 Integration testing  Oino Peauttoh | Week 13 | API & DB integration test suite  #14 
 Final QA & release | Muli Greta | Week 14  Final verified release & handoff  #15 |
# CampusFix Risk Register

 ID | Risk | Type | Likelihood | Impact | Strategy  Owner  Mitigation / Response Plan 

 R1  Host outage or deployment failure on live platform  Technology  Medium  High  Contingency  Osoro Lynn  Monitor `/health` and host logs; roll back to last known good tag (`v0.1.0`) and re-verify DB connection. 
 R2  Frequent merge conflicts as 5 members edit shared code  People  High  Medium  Minimise  Leslie Kamau  Use small task branches, pull `main` often, resolve conflicts with co-author, and run tests before merge. 
 R3  Accidental commit of API keys or DB credentials  Tools  Low  High  Avoid  Osoro Lynn  Store secrets only in env vars, keep `.env.example` names-only, and audit git history before releases. 
 R4  Scope creep beyond core maintenance ticketing  Requirements | Medium  Medium  Avoid  Oino Peauttoh  Prioritize core use cases first and defer optional enhancements to later weeks/issues. 
R5  Underestimating time needed for debugging/CI setup  Estimation  Medium  Medium  Minimise  Leslie Kamau  Break tasks into small PRs early in the week and buffer time for reviews and fixes. 
 R6  Teammate unavailability due to exams or timetable clashes Organisation  Medium | Medium Contingency  Obande Edgar  Document interfaces clearly, reassign blocking tasks early, and review PRs asynchronously. 





README.md
WEEK/ 10

Individual Deliverables (Leslie Kamau):
At least 3+ merged PRs linked to issues (and at least 4 meaningful commits total across checkpoints), plus at least 3 bad-input test cases for your subsystem and tests proving unauthorized users are refused.  
individual/leslie-kamau-tools.md with real before/after linter findings, real coverage percentages on your modules, commit links for your top 3 fixes, and an ~80-word reflection.  
Saved raw tool outputs under docs/evidence/ (e.g., docs/evidence/leslie-kamau-lint-before.txt, docs/evidence/leslie-kamau-coverage.txt).  
A peer review of a teammate's diagram or PR with at least two findings recorded in a PR review or docs/reviews/.  
Team Deliverables:
Third use case (closing a ticket + reporter notification or maintenance officer report) deployed end-to-end, plus server-side validation, error handling (no stack traces in production), auth/role enforcement, DB migrations + seed script, .env.example & env-based config, safe logging (no passwords/PII), and ≥5 integration tests across ≥2 subsystems in CI.  
CI checks for linter, type checker (if applicable), test coverage threshold, and the traceability check script—each failing the build on error—with output saved to docs/evidence/traceability-check.txt.  
docs/model-validation.md (fixing ≥3 real diagram/doc/code inconsistencies), docs/glossary.md (≥10 terms), docs/workflow.md (stating whether model or code is source of truth for class structure), docs/traceability-matrix.md (FR/NFR IDs, links to code & tests, orphan analysis, counts), and docs/certification-evidence.md (~1 page covering existing evidence, gaps, and a high-harm user risk traced end-to-end).


* **Request ID:** CR-01 (Linked GitHub Issue: `#42`)
* **Requested By:** Campus Facilities Management / Course Lecturer (ICS 2314)
* **Date Logged:** 2026-12-15
* **Title:** Add Ticket Priority Levels and Automated SLA Escalation Rules
* **Description:** Currently, CampusFix processes all maintenance tickets in strict FIFO order without urgency differentiation. Facilities staff require a `priority` field (`Low`, `Medium`, `High`, `Urgent`) on all maintenance tickets (defaulting to `Medium` when omitted) and an automated SLA check that flags overdue `High` and `Urgent` tickets for escalation.
* **Classification Type:** **Functionality Addition**
  * **Reason:** The existing system operates without defects per original specification, and no external OS/runtime environment has changed; this introduces a new business capability (urgency-based triage and SLA tracking) requested post-release.
* **Priority:** High
* **Affected Items:**
  * **Requirements:** `REQ-04` (Ticket Creation), `REQ-09` (Ticket Queue & Triage), `REQ-12` (Supervisor Notifications)
  * **Design:** Ticket Entity Schema, Sequence Diagram `SEQ-02` (Submit Ticket), Class Diagram `CLS-01` (`Ticket`, `TriageService`)
  * **Code:** `src/models/ticket.py`, `src/services/triage_service.py`, `src/api/tickets_controller.py`, `src/ui/dashboard.js`, `migrations/002_add_ticket_priority.sql`
  * **Tests:** `tests/test_triage_service.py`, `tests/test_tickets_api.py`, `tests/test_migrations.py`
  * **Documentation:** `docs/SRS.md`, `docs/use-cases.md`, `docs/traceability-matrix.md`, `docs/glossary.md`, `CHANGELOG.md`
* **Decision:** **Accepted**
  * **Decided By:** CampusFix Change Control Board (Leslie Kamau, Obande Edgar, Oino Peauttoh, Muli Greta, Osoro Lynn)
  * **Rationale:** High operational value for campus safety (e.g., burst pipes or electrical hazards require immediate escalation), low architectural risk, and fits within the Week 13 maintenance window.
 
* 
# Impact Analysis: CR-01 (Ticket Priority & SLA Escalation)

## 1. Traceability & Affected Artifacts
* **Requirements (`docs/SRS.md`):**
  * Update `FR-04` to accept an optional `priority` attribute (`Low`, `Medium`, `High`, `Urgent`), defaulting to `Medium`.
  * Add `FR-15`: Tickets marked `Urgent` must set an SLA deadline of 4 hours; `High` sets 24 hours; `Medium` sets 72 hours; `Low` sets 168 hours.
* **Design (`docs/diagrams/`):**
  * Update `Ticket` class in `CLS-01` to include `priority: PriorityEnum` and `sla_due_at: datetime`.
  * Update `SEQ-02` to include `TriageService.assign_sla(ticket)` during ticket creation.
* **Code Files & Functions:**
  * `src/models/ticket.py` -> `Ticket.__init__()`, `Ticket.to_dict()` (Owner: Oino Peauttoh)
  * `src/services/triage_service.py` -> `calculate_sla_deadline()`, `is_ticket_overdue()` (Owner: Leslie Kamau)
  * `src/api/tickets_controller.py` -> `create_ticket()`, `update_ticket_priority()` (Owner: Obande Edgar)
  * `src/services/notification_service.py` -> `dispatch_escalation_alert()` (Owner: Osoro Lynn)
  * `src/ui/dashboard.js` -> `renderTicketRow()`, `filterByPriority()` (Owner: Muli Greta)
* **Tests (Unit, Integration, Boundary & Abnormal):**
  * Unit tests for SLA calculation across all 4 priority tiers (`test_triage_service.py`).
  * **Boundary tests:** Ticket evaluated at exact SLA expiration timestamp (`now == sla_due_at`) and 1 second past (`now == sla_due_at + 1s`).
  * **Abnormal input tests:** Submitting invalid priority strings (e.g., `"CRITICAL"`, `""`, `None`, SQL injection payload, numeric `999`) returns `400 Bad Request` without crashing.
* **Database & Stored Data:**
  * **Yes — Schema Change Required:** Add `priority VARCHAR(16) NOT NULL DEFAULT 'Medium'` and `sla_due_at TIMESTAMP NULL` to the `tickets` table.
  * **Migration Strategy:** Idempotent SQL/Python migration (`migrations/002_add_ticket_priority.py`) that checks column existence before altering and backfills existing rows safely.
* **Other Systems:**
  * Email/Webhook alert templates (`notification_service`) must include `[URGENT]` prefix in subject lines.

## 2. Risk Assessment
| Risk ID | Risk Description | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | Existing tickets in production have `NULL` priority, breaking UI sorting/filtering. | Medium | High | Backfill all legacy records with `'Medium'` and default `sla_due_at` in migration script. |
| **RSK-02** | Rollback to `v1.0.0` fails if `v1.0.0` uses strict `SELECT *` ORM mapping against extra columns. | Low | High | Verify `v1.0.0` model ignores unknown columns, or keep rollback down-script tested on staging copy. |
| **RSK-03** | Timezone mismatch (UTC vs EAT `UTC+3`) causes premature SLA escalation. | Medium | Medium | Store and compare all `sla_due_at` timestamps strictly in UTC. |

## 3. Three-Point Effort Estimates (Person-Days)
Formula: $E = \frac{O + 4M + P}{6}$

| Task | Owner | Optimistic ($O$) | Most Likely ($M$) | Pessimistic ($P$) | Expected ($E$) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| DB Migration & Model Update | Oino Peauttoh | 0.25 | 0.50 | 1.00 | **0.54** |
| Triage & SLA Engine + Tests | Leslie Kamau | 0.50 | 0.75 | 1.25 | **0.79** |
| Ticket API Validation & Endpoints | Obande Edgar | 0.25 | 0.50 | 0.75 | **0.50** |
| Escalation Alert Integration | Osoro Lynn | 0.25 | 0.50 | 1.00 | **0.54** |
| Dashboard Priority Filter & Badges | Muli Greta | 0.50 | 0.75 | 1.25 | **0.79** |
| Regression, Release & Rollback Drill | Full Team | 0.25 | 0.50 | 0.75 | **0.50** |
| **Subtotal** | | | | | **3.66** |
| **Contingency Buffer (20%)** | | | | | **0.73** |
| **Total Estimated Effort** | | | | | **4.39 person-days** |


# Deployment & Rollback Log

## Release `v1.1.0` (CR-01)
* **Date:** 2026-12-15
* **Deployed Commit / Tag:** `v1.1.0`
* **Live Health Endpoint Check (`/health`):**
  * Response: `{"status": "ok", "version": "1.1.0", "db_migration": "002_applied"}`
* **Live Verification Checks:**
  1. Verified legacy tickets created under `v1.0.0` still load intact with backfilled `priority: "Medium"`.
  2. Submitted a test ticket with `priority: "Urgent"` and confirmed `sla_due_at` was set to `+4 hours` UTC and appeared at the top of the technician queue.

---

## Rollback Drill (`v1.1.0` -> `v1.0.0` -> `v1.1.0`)
* **Date & Start Time:** 2026-12-15 15:10 EAT
* **Total Duration:** 6 minutes 20 seconds
* **Steps Executed:**
  1. Triggered platform rollback / redeployed git tag `v1.0.0` (`15:10` – `15:12 EAT`).
  2. Queried `/health` endpoint -> confirmed `"version": "1.0.0"`.
  3. Tested `v1.0.0` live functionality: listed existing tickets and submitted a standard ticket without `priority` -> succeeded (`HTTP 201`), confirming backward compatibility with the migrated database schema.
  4. Rolled forward to tag `v1.1.0` (`15:14` – `15:16 EAT`), re-ran idempotent migration check (`002_add_ticket_priority.py`), and verified `/health` returned `"version": "1.1.0"`.
* **Contingency Plan if Migration Broke `v1.0.0`:**
  * Because `002_add_ticket_priority.py` is strictly additive (adds nullable/defaulted columns without dropping or renaming `v1.0.0` columns), `v1.0.0` continued operating cleanly. If `v1.0.0` had failed due to strict schema validation, we would restore the pre-release database snapshot (`backup_pre_v1.1.0.sql`) taken immediately before deployment, verify `v1.0.0` health, and patch `v1.1.0` before re-attempting rollout.

---

## First-Hour Post-Release Monitoring (`15:17` – `16:17 EAT`)
* **Health Endpoint Polling:** Checked `/health` every 10 minutes — `100%` uptime (`HTTP 200`, `"version": "1.1.0"`).
* **Observed Log Warnings / Errors & Actions Taken:**
  * `15:34 EAT` — `WARNING: InvalidPriorityError: Unsupported priority level: 'urgent'` (lowercase input from manual QA test).
  * **Action Taken:** Confirmed API properly returned `HTTP 400` with descriptive JSON error message (`Allowed values: Low, Medium, High, Urgent`); no unhandled `500` errors occurred.
 
  * # Individual Refactoring Report — Leslie Kamau (`Sct-253-012/2022`)

* **Subsystem:** Ticket Triage & SLA Engine (`src/services/triage_service.py`)
* **Refactoring Commit:** `[commit-hash]` — `Refactor: extract SLA threshold lookup and guard clause in triage_service`
* **Pull Request:** `#51` (`refactor/leslie-triage-smell`)

## 1. Code Smell Identified
* **Smell Type:** Long Method & Repeated Conditional Logic (`if/elif` chain for priority thresholds mixed with timestamp parsing).
* **Location:** `src/services/triage_service.py` (lines 18–46 in `v1.1.0`).
* **Original Snippet:**
  ```python


  
  
README.md
WEEK/ 12

# Change Request: CR-01

* **Request ID:** CR-01 (Linked GitHub Issue: `#42`)
* **Requested By:** Campus Facilities Management / Course Lecturer (ICS 2314)
* **Date Logged:** 2026-12-15
* **Title:** Add Ticket Priority Levels and Automated SLA Escalation Rules
* **Description:** Currently, CampusFix processes all maintenance tickets in strict FIFO order without urgency differentiation. Facilities staff require a `priority` field (`Low`, `Medium`, `High`, `Urgent`) on all maintenance tickets (defaulting to `Medium` when omitted) and an automated SLA check that flags overdue `High` and `Urgent` tickets for escalation.
* **Classification Type:** **Functionality Addition**
  * **Reason:** The existing system operates without defects per original specification, and no external OS/runtime environment has changed; this introduces a new business capability (urgency-based triage and SLA tracking) requested post-release.
* **Priority:** High
* **Affected Items:**
  * **Requirements:** `REQ-04` (Ticket Creation), `REQ-09` (Ticket Queue & Triage), `REQ-12` (Supervisor Notifications)
  * **Design:** Ticket Entity Schema, Sequence Diagram `SEQ-02` (Submit Ticket), Class Diagram `CLS-01` (`Ticket`, `TriageService`)
  * **Code:** `src/models/ticket.py`, `src/services/triage_service.py`, `src/api/tickets_controller.py`, `src/ui/dashboard.js`, `migrations/002_add_ticket_priority.sql`
  * **Tests:** `tests/test_triage_service.py`, `tests/test_tickets_api.py`, `tests/test_migrations.py`
  * **Documentation:** `docs/SRS.md`, `docs/use-cases.md`, `docs/traceability-matrix.md`, `docs/glossary.md`, `CHANGELOG.md`
* **Decision:** **Accepted**
  * **Decided By:** CampusFix Change Control Board (Leslie Kamau, Obande Edgar, Oino Peauttoh, Muli Greta, Osoro Lynn)
  * **Rationale:** High operational value for campus safety (e.g., burst pipes or electrical hazards require immediate escalation), low architectural risk, and fits within the Week 13 maintenance window.

# Impact Analysis: CR-01 (Ticket Priority & SLA Escalation)

## 1. Traceability & Affected Artifacts
* **Requirements (`docs/SRS.md`):**
  * Update `FR-04` to accept an optional `priority` attribute (`Low`, `Medium`, `High`, `Urgent`), defaulting to `Medium`.
  * Add `FR-15`: Tickets marked `Urgent` must set an SLA deadline of 4 hours; `High` sets 24 hours; `Medium` sets 72 hours; `Low` sets 168 hours.
* **Design (`docs/diagrams/`):**
  * Update `Ticket` class in `CLS-01` to include `priority: PriorityEnum` and `sla_due_at: datetime`.
  * Update `SEQ-02` to include `TriageService.assign_sla(ticket)` during ticket creation.
* **Code Files & Functions:**
  * `src/models/ticket.py` -> `Ticket.__init__()`, `Ticket.to_dict()` (Owner: Oino Peauttoh)
  * `src/services/triage_service.py` -> `calculate_sla_deadline()`, `is_ticket_overdue()` (Owner: Leslie Kamau)
  * `src/api/tickets_controller.py` -> `create_ticket()`, `update_ticket_priority()` (Owner: Obande Edgar)
  * `src/services/notification_service.py` -> `dispatch_escalation_alert()` (Owner: Osoro Lynn)
  * `src/ui/dashboard.js` -> `renderTicketRow()`, `filterByPriority()` (Owner: Muli Greta)
* **Tests (Unit, Integration, Boundary & Abnormal):**
  * Unit tests for SLA calculation across all 4 priority tiers (`test_triage_service.py`).
  * **Boundary tests:** Ticket evaluated at exact SLA expiration timestamp (`now == sla_due_at`) and 1 second past (`now == sla_due_at + 1s`).
  * **Abnormal input tests:** Submitting invalid priority strings (e.g., `"CRITICAL"`, `""`, `None`, SQL injection payload, numeric `999`) returns `400 Bad Request` without crashing.
* **Database & Stored Data:**
  * **Yes — Schema Change Required:** Add `priority VARCHAR(16) NOT NULL DEFAULT 'Medium'` and `sla_due_at TIMESTAMP NULL` to the `tickets` table.
  * **Migration Strategy:** Idempotent SQL/Python migration (`migrations/002_add_ticket_priority.py`) that checks column existence before altering and backfills existing rows safely.
* **Other Systems:**
  * Email/Webhook alert templates (`notification_service`) must include `[URGENT]` prefix in subject lines.

## 2. Risk Assessment
| Risk ID | Risk Description | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | Existing tickets in production have `NULL` priority, breaking UI sorting/filtering. | Medium | High | Backfill all legacy records with `'Medium'` and default `sla_due_at` in migration script. |
| **RSK-02** | Rollback to `v1.0.0` fails if `v1.0.0` uses strict `SELECT *` ORM mapping against extra columns. | Low | High | Verify `v1.0.0` model ignores unknown columns, or keep rollback down-script tested on staging copy. |
| **RSK-03** | Timezone mismatch (UTC vs EAT `UTC+3`) causes premature SLA escalation. | Medium | Medium | Store and compare all `sla_due_at` timestamps strictly in UTC. |

## 3. Three-Point Effort Estimates (Person-Days)
Formula: $E = \frac{O + 4M + P}{6}$

| Task | Owner | Optimistic ($O$) | Most Likely ($M$) | Pessimistic ($P$) | Expected ($E$) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| DB Migration & Model Update | Oino Peauttoh | 0.25 | 0.50 | 1.00 | **0.54** |
| Triage & SLA Engine + Tests | Leslie Kamau | 0.50 | 0.75 | 1.25 | **0.79** |
| Ticket API Validation & Endpoints | Obande Edgar | 0.25 | 0.50 | 0.75 | **0.50** |
| Escalation Alert Integration | Osoro Lynn | 0.25 | 0.50 | 1.00 | **0.54** |
| Dashboard Priority Filter & Badges | Muli Greta | 0.50 | 0.75 | 1.25 | **0.79** |
| Regression, Release & Rollback Drill | Full Team | 0.25 | 0.50 | 0.75 | **0.50** |
| **Subtotal** | | | | | **3.66** |
| **Contingency Buffer (20%)** | | | | | **0.73** |
| **Total Estimated Effort** | | | | | **4.39 person-days** |

## [v1.1.0] - 2026-12-15
* **Version Bump Rationale:** **Minor (`1.1.0`)** — Adds backward-compatible ticket priority classification and SLA escalation functionality (`CR-01`) without breaking existing API clients (omitting `priority` safely defaults to `Medium`).
* **Change Request:** `CR-01` (Issue `#42`)
* **What Changed:**
  * Added `priority` (`Low`, `Medium`, `High`, `Urgent`) and `sla_due_at` fields to maintenance tickets.
  * Added automated SLA deadline calculation (`4h` Urgent, `24h` High, `72h` Medium, `168h` Low) and overdue escalation alerts.
  * Added priority filter controls and urgency badges on the technician dashboard.
* **Behavioral Differences:**
  * Newly submitted tickets without a `priority` field now automatically receive `priority = "Medium"` and a 72-hour SLA timestamp instead of remaining unprioritized.
  * Overdue `High` and `Urgent` tickets now trigger supervisor alert banners and `[URGENT]` email notifications.
# Deployment & Rollback Log

## Release `v1.1.0` (CR-01)
* **Date:** 2026-12-15
* **Deployed Commit / Tag:** `v1.1.0`
* **Live Health Endpoint Check (`/health`):**
  * Response: `{"status": "ok", "version": "1.1.0", "db_migration": "002_applied"}`
* **Live Verification Checks:**
  1. Verified legacy tickets created under `v1.0.0` still load intact with backfilled `priority: "Medium"`.
  2. Submitted a test ticket with `priority: "Urgent"` and confirmed `sla_due_at` was set to `+4 hours` UTC and appeared at the top of the technician queue.

---

## Rollback Drill (`v1.1.0` -> `v1.0.0` -> `v1.1.0`)
* **Date & Start Time:** 2026-12-15 15:10 EAT
* **Total Duration:** 6 minutes 20 seconds
* **Steps Executed:**
  1. Triggered platform rollback / redeployed git tag `v1.0.0` (`15:10` – `15:12 EAT`).
  2. Queried `/health` endpoint -> confirmed `"version": "1.0.0"`.
  3. Tested `v1.0.0` live functionality: listed existing tickets and submitted a standard ticket without `priority` -> succeeded (`HTTP 201`), confirming backward compatibility with the migrated database schema.
  4. Rolled forward to tag `v1.1.0` (`15:14` – `15:16 EAT`), re-ran idempotent migration check (`002_add_ticket_priority.py`), and verified `/health` returned `"version": "1.1.0"`.
* **Contingency Plan if Migration Broke `v1.0.0`:**
  * Because `002_add_ticket_priority.py` is strictly additive (adds nullable/defaulted columns without dropping or renaming `v1.0.0` columns), `v1.0.0` continued operating cleanly. If `v1.0.0` had failed due to strict schema validation, we would restore the pre-release database snapshot (`backup_pre_v1.1.0.sql`) taken immediately before deployment, verify `v1.0.0` health, and patch `v1.1.0` before re-attempting rollout.

---

## First-Hour Post-Release Monitoring (`15:17` – `16:17 EAT`)
* **Health Endpoint Polling:** Checked `/health` every 10 minutes — `100%` uptime (`HTTP 200`, `"version": "1.1.0"`).
* **Observed Log Warnings / Errors & Actions Taken:**
  * `15:34 EAT` — `WARNING: InvalidPriorityError: Unsupported priority level: 'urgent'` (lowercase input from manual QA test).
  * **Action Taken:** Confirmed API properly returned `HTTP 400` with descriptive JSON error message (`Allowed values: Low, Medium, High, Urgent`); no unhandled `500` errors occurred.

# Estimate vs. Actual Effort: CR-01

| Task | Owner | Estimated ($E$, person-days) | Actual (person-days) | Variance (`Actual - Est`) | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| DB Migration & Model Update | Oino Peauttoh | 0.54 | 0.50 | -0.04 | SQLite/SQL column check was straightforward. |
| Triage & SLA Engine + Tests | Leslie Kamau | 0.79 | 0.75 | -0.04 | TDD boundary tests caught timezone handling early. |
| Ticket API Validation & Endpoints | Obande Edgar | 0.50 | 0.55 | +0.05 | Extra time spent aligning error payload format with UI. |
| Escalation Alert Integration | Osoro Lynn | 0.54 | 0.85 | +0.31 | Debugging mock SMTP/alert formatting took longer than expected. |
| Dashboard Priority Filter & Badges | Muli Greta | 0.79 | 1.10 | +0.31 | CSS badge responsiveness and state sync after priority edits added work. |
| Regression, Release & Rollback Drill | Full Team | 0.50 | 0.60 | +0.10 | Resolving `CNF-01` merge conflict and documenting drill timings. |
| **Total (incl. 20% contingency)** | **Team** | **4.39** | **4.35** | **-0.04** | Overall total fell within the 20% contingency buffer. |

## Reflection
* **Closest Estimate:** **DB Migration & Model Update** (Oino Peauttoh) and **Triage & SLA Engine** (Leslie Kamau), each within `0.04` person-days of the three-point expected estimate because the business rules and schema changes were isolated and well-defined in `CR-01-impact.md`.
* **Furthest Estimate:** **Dashboard Priority Filter & Badges** (Muli Greta, `+0.31` person-days) and **Escalation Alert Integration** (Osoro Lynn, `+0.31` person-days). UI state synchronization and external notification formatting had hidden edge cases not captured in the initial optimistic estimate.
* **What We Would Change Next Time:** Break UI tasks into separate state-management and styling subtasks during impact analysis, and define shared API error contracts before parallel branch development begins.

# Individual Refactoring Report — Leslie Kamau (`Sct-253-012/2022`)

* **Subsystem:** Ticket Triage & SLA Engine (`src/services/triage_service.py`)
* **Refactoring Commit:** `[commit-hash]` — `Refactor: extract SLA threshold lookup and guard clause in triage_service`
* **Pull Request:** `#51` (`refactor/leslie-triage-smell`)

## 1. Code Smell Identified
* **Smell Type:** Long Method & Repeated Conditional Logic (`if/elif` chain for priority thresholds mixed with timestamp parsing).
* **Location:** `src/services/triage_service.py` (lines 18–46 in `v1.1.0`).
* **Original Snippet:**
  ```python
  def evaluate_ticket_triage(ticket_dict, now=None):
      if "priority" not in ticket_dict or ticket_dict["priority"] is None:
          p = "Medium"
      else:
          p = ticket_dict["priority"]
      if p == "Urgent":
          hours = 4
      elif p == "High":
          hours = 24
      elif p == "Medium":
          hours = 72
      elif p == "Low":
          hours = 168
      else:
          raise InvalidPriorityError(f"Unsupported priority level: {p!r}")
      # ... mixed with formatting and overdue status string building



README.md
WEEK/ 14


# Defence File — Leslie Kamau (`Sct-253-012/2022`)

## My Contribution
I owned the **[insert your subsystem, e.g., Issue Reporting & Status Tracking / Notification & Assignment]** subsystem for **CampusFix**, including **[list 2–3 core features or endpoints you built]**. I implemented **[key backend/frontend logic, validation, or database integration]** and collaborated with the team to integrate it with the shared data model and live release[span_8](start_span)[span_8](end_span).

## Evidence
- **Key Commits:** `[link to commit 1]`, `[link to commit 2]`, `[link to commit 3]`, `[link to commit 4]` *(ensure at least 4 meaningful commits under your name)*[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)
- **Pull Requests (Authored):** `[link to PR #]`, `[link to PR #]` *(small, linked to issues, using the PR template)*[span_11](start_span)[span_11](end_span)
- **Code Reviews Given & Received:**
  - Reviewed: `[link to PR # reviewed for teammate]`
  - Received review on: `[link to your PR #]`[span_12](start_span)[span_12](end_span)
- **Subsystem Test Plan, Test Cases & Results:** `[link to individual test cases & results]`[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)
- **Defect Records:** `[link to individual defect records / issues]`[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)
- **Effort Log & Component Statement:** `[link to effort log]`, `[link to component statement]`[span_17](start_span)[span_17](end_span)

## Three Decisions
1. **[Decision Title 1]**
   - **I chose:** `[Option X]`
   - **Because of:** `[Reason Y — e.g., reliability, latency, simplicity, team workflow]`
   - **I rejected:** `[Alternative Z]`
   - **The cost is:** `[Trade-off / limitation introduced]`[span_18](start_span)[span_18](end_span)

2. **[Decision Title 2]**
   - **I chose:** `[Option X]`
   - **Because of:** `[Reason Y]`
   - **I rejected:** `[Alternative Z]`
   - **The cost is:** `[Trade-off / limitation introduced]`[span_19](start_span)[span_19](end_span)

3. **[Decision Title 3]**
   - **I chose:** `[Option X]`
   - **Because of:** `[Reason Y]`
   - **I rejected:** `[Alternative Z]`
   - **The cost is:** `[Trade-off / limitation introduced]`[span_20](start_span)[span_20](end_span)

## Change and Refactor
- **Week 13 Change Request:** `[Describe what changed in Week 13 and link to the PR/commit]`[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)
- **Refactoring:** `[Describe how you cleaned up or restructured code without changing external behavior, and link to the PR/commit]`[span_23](start_span)[span_23](end_span)

## Live System
- **Feature/Component:** `[Name one feature in the live system you built]`
- **How to reach it:** `[Step-by-step path from the live URL, e.g., log in with the demo reporter account -> navigate to /reports/new -> submit a campus issue]`[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)

## What I Would Do Differently
`[Write one honest reflection — e.g., writing integration/validation tests earlier, scoping PRs even smaller, or verifying edge cases before merging.]`[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span)







