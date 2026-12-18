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



README.md
WEEK/ 5 DESIGN-SPEC.MD
 CampusFix Architecture & Design Rationale

 1. System Overview
CampusFix is an online issue-reporting and tracking platform designed for Multimedia University of Kenya to streamline campus maintenance workflows. The system enables students and staff to submit maintenance requests, allows facility managers to assign tasks to technicians, and provides administration with real-time analytics on repair status. The system boundary encompasses the CampusFix web application (client interface, backend API server, background notification worker, and database). External actors sitting outside the boundary include Students, Staff/Technicians, **Facility Administrators**, and external third-party services (**Google OAuth** and **Twilio/SendGrid Communications Gateway**).

## 2. Constraints
1. **Technical Constraint:** The backend must be containerized and deployed within lightweight server environments with limited RAM (max 1 GB RAM allocated to application runtime). *This limits component choices to lightweight runtime frameworks (e.g., Node.js/TypeScript) rather than heavy enterprise suites.*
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

## Decision Record 1: Asynchronous Background Processing for Notifications
* **Decision:** Implement a Redis-backed BullMQ asynchronous job queue for handling email and SMS notifications instead of synchronous HTTP calls inside request handlers.
* **Driven by:** **NFR-01 (Response Latency & Usability)** — Issue submission HTTP responses must complete within 500 milliseconds.
* **Options Considered:** 
  1. *Synchronous Execution:* Sending email/SMS directly inside the HTTP POST API route.
  2. *Asynchronous Job Queue:* Enqueuing jobs into a background worker queue (Chosen).
* **Chosen Option and Reasons:** Option 2 was chosen because external third-party API gateways (Twilio/SendGrid) introduce variable network latencies (1–3 seconds). Offloading these calls to a background queue allows the API to return a success response to the user immediately.
* **Trade-off Accepted:** Increased operational complexity by requiring a Redis instance alongside the main API server.
* **Requirements it supports:** FR-06 (Automated Notifications), NFR-01 (Response Latency), NFR-03 (Performance).

---

## Decision Record 2: Modular Monolith Backend Architecture
* **Decision:** Build the core backend application as a single Modular Monolith instead of multiple microservices.
* **Driven by:** **Constraint 2 (Organizational: Single Developer & 1-Semester Deadline)**.
* **Options Considered:** 
  1. *Microservices Architecture:* Splitting Auth, Issues, Notifications, and Analytics into individual deployable services.
  2. *Modular Monolith Architecture:* Structuring the application into distinct, decoupled module directories within a single codebase (Chosen).
* **Chosen Option and Reasons:** Option 2 significantly reduces deployment complexity, setup overhead, and inter-service communication latency while keeping code clean for a single developer.
* **Trade-off Accepted:** Independent scaling of individual application functions is lost; the entire monolith must be scaled together.
* **Requirements it supports:** FR-01 through FR-07, Constraint 2 (Organizational Time Limit).

---

## Decision Record 3: PostgreSQL Relational Database Management System
* **Decision:** Select PostgreSQL as the core transactional data store over MongoDB.
* **Driven by:** **Data Integrity & Relational Requirements (FR-03, FR-04, FR-05)** — Strict relational dependencies exist between Users, Facilities, Issues, Tech Assignments, and Audit Logs.
* **Options Considered:** 
  1. *MongoDB (NoSQL Document Store):* Flexible schema, easy rapid setup.
  2. *PostgreSQL (Relational DBMS):* Strong ACID guarantees, strict foreign-key integrity, structured schema (Chosen).
* **Chosen Option and Reasons:** Maintenance reports rely heavily on relational links (e.g., student ID -> ticket ID -> assigned technician ID -> location code). PostgreSQL guarantees ACID compliance and prevents orphaned records.
* **Trade-off Accepted:** Schema modifications require strict SQL migrations during development compared to dynamic document structures.
* **Requirements it supports:** FR-02, FR-03, FR-04, FR-05, NFR-05 (Data Compliance).


# Architectural Traceability Matrix

## Part A: Component to Requirements & Use Cases

| Component | Supported Use Cases | Supported Functional Requirements (FR) | Supported Non-Functional Requirements (NFR) |
| :--- | :--- | :--- | :--- |
| **Client Web Application** | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-01 (Usability) |
| **API Gateway Router** | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07 | NFR-02 (Security), NFR-04 (Availability) |
| **Authentication & User Service** | UC-01 | FR-01 | NFR-02 (Security), NFR-05 (Privacy/Compliance) |
| **Issue Management Service** | UC-02, UC-03, UC-04, UC-05 | FR-02, FR-03, FR-04, FR-05 | NFR-03 (Performance) |
| **Notification Worker** | UC-02, UC-05 | FR-06 | NFR-01 (Latency), NFR-03 (Performance) |
| **Analytics & Reporting Service** | UC-06 | FR-07 | NFR-03 (Performance) |
| **Database Access Layer** | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-05 (Security & Compliance) |

---

## Part B: Use Case to Component

| Use Case ID | Use Case Name | Responsible Components | Handled Correctly? |
| :--- | :--- | :--- | :--- |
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
CampusFix enables students and staff to report campus maintenance issues and allows maintenance personnel to triage, assign, and resolve tickets. This document defines quality goals, engineering standards, review rules, testing requirements, metrics, and team responsibilities for Week 10 and beyond[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span).

## 2. Quality Goals
1. **Access Control & Security Integrity:** Only authorized roles (e.g., Maintenance Officers) may assign technicians or transition ticket statuses, while Reporters are restricted to their permitted actions. Unauthorized requests must fail explicitly without leaking internal data or corrupting ticket state[span_5](start_span)[span_5](end_span).
2. **Reliability & Persistence Across Releases:** Core workflows and ticket state changes (assignments, status updates, and audit history) must survive redeployment (`v0.2.0`+) and pass automated checks before reaching `main`[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).
3. **Maintainability & Testability:** Modular code, clear naming, and automated unit/integration tests keep regressions visible early and make changes safe across a five-person team[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).

## 3. Standards
- **Coding Style:** Follow your project language's standard formatter and linter (`[e.g., ruff/flake8/black for Python, eslint/prettier for JS/TS, checkstyle/spotless for Java]`) with zero errors in CI[span_11](start_span)[span_11](end_span).
- **Naming:** Use `camelCase` or `snake_case` consistently per language conventions for variables/functions, `PascalCase` for classes/components/types, and descriptive nouns/verbs rather than single-letter or vague names.
- **Commits:** Write concise, imperative commit messages (e.g., `Add role check for assigning tickets with tests`) linked to an issue where applicable[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
- **Branches:** Never push directly to `main`. Use short-lived feature/fix branches per task, such as `feature/assign-ticket-role` or `fix/status-validation`[span_14](start_span)[span_14](end_span).
- **Documents:** Keep `docs/quality-plan.md`, `docs/traceability.md`, `docs/metrics.md`, `docs/estimate.md`, and `docs/conflict-log.md` accurate and aligned with implemented behavior[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span).

## 4. Reviews
- **What Is Reviewed:** Every pull request (code, tests, migrations/persistence logic, and relevant documentation or traceability updates)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
- **By Whom:** At least one teammate who **did not** author the code, under their own GitHub account[span_19](start_span)[span_19](end_span).
- **Review Checklist:**
  1. Is the pull request small, focused on a single issue, and up to date with `main`?[span_20](start_span)[span_20](end_span)
  2. Do automated tests cover the new or changed logic, including boundary and abnormal/unauthorized cases?[span_21](start_span)[span_21](end_span)
  3. Are role and permission checks enforced server-side with clear, safe error responses (no privilege escalation or sensitive data exposure)?[span_22](start_span)[span_22](end_span)
  4. Does data persist properly across restarts/redeploys without breaking existing schemas or records?[span_23](start_span)[span_23](end_span)
  5. Are linter, formatting, and overall project coverage gates passing?[span_24](start_span)[span_24](end_span)
  6. Are edge cases (invalid IDs, missing fields, disallowed state transitions, empty inputs) handled cleanly?
  7. Are names, error messages, and docstrings/comments clear and consistent with project standards?[span_25](start_span)[span_25](end_span)
  8. Is `docs/traceability.md` (or SRS) updated if requirements or test mappings changed?[span_26](start_span)[span_26](end_span)

## 5. Testing
- **Levels:**
  - *Unit tests:* Role/permission checks, state transition rules, validators, and service helpers.
  - *Integration / API tests:* Authenticated endpoints for ticket assignment and status updates, database persistence, and error status codes.
  - *Smoke / Start check:* Application boots cleanly and `/health` reports the expected version (`v0.2.0`)[span_27](start_span)[span_27](end_span).
- **Coverage Target:** Minimum **70%** overall project line/branch coverage enforced in CI[span_28](start_span)[span_28](end_span).
- **Exit Criteria:** All required CI checks pass (lint, tests, coverage >= 70%, build/start check), at least one non-author approval is recorded, branch is up to date with `main`, and no critical/high defects remain unaddressed on the PR[span_29](start_span)[span_29](end_span)[span_30](start_span)[span_30](end_span).

## 6. Metrics
- **What & How:** Track test count, test pass rate, project coverage, and linter findings from CI; defects found/fixed/open from GitHub Issues; review comments per PR from GitHub PRs; and live system response times plus error log counts from the deployed app[span_31](start_span)[span_31](end_span).
- **How Often:** Automated on every PR/CI run; snapshot and trend chart updated weekly in `docs/metrics.md`[span_32](start_span)[span_32](end_span).

## 7. Responsibilities
- **Leslie Kamau (`Sct-253-012/2022`):** `[Insert owned subsystem/features, PRs, reviews, and individual effort/test tracking]`[span_33](start_span)[span_33](end_span)[span_34](start_span)[span_34](end_span).
- **Obande Edgar (`Sct-253-041/2023`):** `[Insert owned subsystem/features, PRs, and reviews]`[span_35](start_span)[span_35](end_span)[span_36](start_span)[span_36](end_span).
- **Oino Peauttoh (`Sct-253-019/2023`):** `[Insert owned subsystem/features, PRs, and reviews]`[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span).
- **Muli Greta (`Sct-253-026/2024`):** `[Insert owned subsystem/features, PRs, and reviews]`[span_39](start_span)[span_39](end_span)[span_40](start_span)[span_40](end_span).
- **Osoro Lynn (`Sct-253-028/2024`):** `[Insert owned subsystem/features, PRs, and reviews]`[span_41](start_span)[span_41](end_span)[span_42](start_span)[span_42](end_span).

## Definition of Done (DoD)
- [ ] Linked to an open GitHub issue and scoped as a small PR[span_43](start_span)[span_43](end_span)[span_44](start_span)[span_44](end_span)
- [ ] All automated tests pass (including new role, boundary, and abnormal tests)[span_45](start_span)[span_45](end_span)
- [ ] Linter / style check passes with zero blocking issues[span_46](start_span)[span_46](end_span)
- [ ] Project test coverage meets or exceeds the configured threshold (`70%`)[span_47](start_span)[span_47](end_span)
- [ ] Build / application start check passes[span_48](start_span)[span_48](end_span)
- [ ] Reviewed and approved by at least one teammate who did not write the code[span_49](start_span)[span_49](end_span)
- [ ] Branch is up to date with `main` and any merge conflicts are resolved and logged in `docs/conflict-log.md`[span_50](start_span)[span_50](end_span)
- [ ] Documentation / traceability updated where applicable and merged into `main`[span_51](start_span)[span_51](end_span)
- [ ] Redeployed to the live environment and verified[span_52](start_span)[span_52](end_span)[span_53](start_span)[span_53](end_span)

## Blocked PR Example (Gate Enforcement Proof)
- **Blocked & Fixed PR:** `[Link to your actual GitHub PR that failed lint, tests, or coverage first and succeeded after the fix commit]`[span_54](start_span)[span_54](end_span)

# CampusFix Quality & Pipeline Metrics (Week 10)

| Metric | Question Answered | Week 10 Value | Source | Classification |
| :--- | :--- | :--- | :--- | :--- |
| Total Automated Tests & Pass Rate | How many tests run and what share pass in CI? | `[e.g., X tests, Y% pass]` | `[GitHub Actions run URL / CI log]` | Control, Dynamic |
| Overall Project Coverage | What percentage of the codebase is exercised by tests? | `[e.g., Z%]` | `[CI coverage report / command]` | Control, Dynamic |
| Linter Findings Count | How many style/lint issues were flagged? | `[e.g., N findings]` | `[CI lint step output / command]` | Predictor, Static |
| Defects Found / Fixed / Open | What is our current defect backlog and resolution rate? | `[Found: A, Fixed: B, Open: C]` | `[GitHub Issues label/filter link]` | Control, Dynamic |
| Review Comments per PR | How thoroughly are PRs discussed during code review? | `[e.g., K comments/PR]` | `[GitHub PRs / API or manual count]` | Predictor, Static/Dynamic |
| Live Response Time (2 Pages, >=3x each) | How fast do two live pages/endpoints respond? | `[Page 1: t1, t2, t3; Page 2: t1, t2, t3]` | `[curl / browser timing from live URL]` | Control, Dynamic |
| Live Error Log Count (This Week) | How many application errors occurred in live logs this week? | `[e.g., E errors]` | `[Hosting platform logs / timestamp window]` | Control, Dynamic |

## Trend Chart
`[Embed or link your chart image here, e.g., ![Coverage Over Time](charts/coverage-trend.png), generated from saved weekly records]`[span_81](start_span)[span_81](end_span).

## What These Numbers Do Not Tell You
Metrics such as test counts, coverage percentages, response times, and issue counts summarize observable outputs rather than true user value or hidden edge cases. High test coverage can still miss subtle business-logic misunderstandings or real-world campus workflows if assertions are weak, while fast synthetic response times under light testing may not reflect peak traffic or slow database queries. Similarly, a low open-defect count or high review-comment average can reflect under-reporting or surface-level nitpicks rather than deep architectural soundness. Numbers must therefore be paired with code reviews, real role testing, and human judgment[span_82](start_span)[span_82](end_span)[span_83](start_span)[span_83](end_span).

# Individual Effort & Subsystem Log — Leslie Kamau (`Sct-253-012/2022`)

## Task Estimates vs. Actuals (>= 4 Tasks)
| Issue / Task | Pre-Work 3-Point $(O, M, P)$ | Pre-Work Weighted | Actual Effort (person-days) | Diff (`Actual - Weighted`) | Why It Differed |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `[#__ Task 1]` | `([O], [M], [P])` | `[W1]` | `[A1]` | `[Diff1]` | `[Real reason]` |
| `[#__ Task 2]` | `([O], [M], [P])` | `[W2]` | `[A2]` | `[Diff2]` | `[Real reason]` |
| `[#__ Task 3]` | `([O], [M], [P])` | `[W3]` | `[A3]` | `[Diff3]` | `[Real reason]` |
| `[#__ Task 4]` | `([O], [M], [P])` | `[W4]` | `[A4]` | `[Diff4]` | `[Real reason]` |

## Subsystem Measures (`[Name of Leslie's Subsystem]`)
- **Defects Found / Fixed:** `[X found / Y fixed — link issues/PRs]`[span_93](start_span)[span_93](end_span)
- **Tests Written & Passing:** `[Z written, W passing — list test files]`[span_94](start_span)[span_94](end_span)
- **Module Coverage:** `[C% — command/report source]`[span_95](start_span)[span_95](end_span)
- **Review Comments Given / Received:** `[G given / R received — link PRs]`[span_96](start_span)[span_96](end_span)[span_97](start_span)[span_97](end_span)

- 



