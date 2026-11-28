Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
Obande Edgar – Sct-253-041/2023  
Oino Peauttoh – Sct-253-019/2023  
Muli Greta – Sct-253-026/2024  
Osoro Lynn – Sct-253-028/2024
campusfix-team-alpha/
├── README.md
├── week1/
│   └── problem-statement.md
├── week2/
│   └── model-justification.md
└── week3/
    └── srs-draft.md
    # Week 1: Problem Statement & Stakeholder Analysis

## 1. Problem Statement
In a university environment, facilities faults—such as broken computers, damaged laboratory lights, leaking water pipes, faulty classroom doors, and malfunctioning projectors—frequently occur. Currently, these issues are reported through informal, fragmented channels including verbal complaints, WhatsApp messages, emails, or paper forms

This lack of structured reporting creates significant operational issues
* **Lack of Visibility:** Difficulty determining which faults remain unresolved or are recurring.
* **No Prioritization:** Inability to identify and escalate urgent issues efficiently.
* **Unclear Accountability:** Ambiguity regarding who is assigned to fix specific problems.
* **Untracked Service Levels:** Inability to measure wait times or verify if maintenance meets expected response times

CampusFix closes this gap by providing a centralized digital platform to track facilities problems from initial report to verified resolution

## 2. Stakeholder Analysis
| Stakeholder Role | Description & Needs | Primary System Goals |
| :--- | :--- | :--- |
| Students & Teaching Staff | Report campus facilities issues (e.g., broken equipment, leaks). | Fast reporting, real-time status updates, and confirmation of fixes. |
| Triage / Admin Staff | Review incoming reports, assess urgency, and assign tasks. | Easy request triage, priority management, and staff assignment. |
| Maintenance Staff | Receive assigned tasks, perform repairs, and update status. | Task queue management, status updating, and resolution logging. |
| University Management | Oversee overall campus maintenance and response times. | Performance metrics, service level tracking, and recurring fault reports

## 3. System Scope
CampusFix is designed as a focused software prototype demonstrating an end-to-end software engineering process

* In Scope:
  * User authentication for reporting and administrative management.
  * Fault reporting interface with category and location selection.
  * Triage module for priority assignment and staff routing.
  * Maintenance portal for task tracking and status updates.
  * Resolution confirmation and ticket closure
* Out of Scope:
  * Hardware/IoT integration for automated fault detection.
  * Complex procurement or inventory/financial billing software integration.
  * # Week 2: Software Process Model & Individual Project Plan

## 1. Software Process Model Justification
For the initial individual phase and subsequent prototype development of CampusFix, an **Agile (Scrum/Iterative)** process model is selected.

### Justification:
1. Incremental Refinement:CampusFix starts as an individual foundation and evolves into a team project with expanding requirements (e.g., change requests, refactoring). An iterative process supports progressive additions without requiring fixed, static initial designs.
2. Early Prototyping: Agile emphasizes delivering functional modules early, facilitating early feedback on UI and request workflows
3. Adaptability: The project demands handling real change requests later in the semester, making rigid models like the traditional Waterfall model unsuitable

## 2. Individual Project Plan (Weeks 1 – 5)

| Week | Milestone / Goal | Deliverables | Status |
| :--- | :--- | :--- | :--- |
| Week 1 | Problem Formulation | `week1/problem-statement.md` detailing problem definition and stakeholder analysis. | Completed |
| Week 2 | Process cohesion & Planning | `week2/model-justification.md` with model selection and project schedule. | Completed |
| Week 3 | Requirements Specification | `week3/srs-draft.md` containing functional and non-functional requirements
| Week 4 | System Architecture & Use Case Modeling | `week4/use-cases-architecture.md` and initial UML diagrams. 
| Week 5 | Prototype Design & Class/Sequence Diagrams | `week5/design-spec.md` with detailed UML class and sequence models Planned |
# Week 3: Software Requirements Specification (SRS) Draft

## 1. Introduction
### 1.1 Purpose
This document outlines the functional and non-functional requirements for the CampusFix prototype

### 1.2 Scope
CampusFix allows students and staff to submit maintenance requests, enables administrators to triage and assign work, and allows maintenance personnel to process requests to resolution

---

## 2. Functional Requirements (FR)

### 2.1 User Management & Authentication
* FR-01: System shall allow users (Students, Staff, Maintenance, Admin) to log in securely with their credentials.
* FR-02: System shall enforce role-based access control (RBAC).

### 2.2 Fault Reporting
* FR-03: Students/Staff shall be able to submit a new problem report specifying:
  * Location (Building, Room, Lab number)
  * Fault Category (IT Equipment, Plumbing, Electrical, Furniture, Structural)
  * Description of the problem
  * Optional photo/attachment upload.
* **FR-04:** System shall assign a unique Tracking ID and record the submission timestamp for each report

### 2.3 Triage & Escalation
* FR-05: Triage staff shall be able to view all unassigned reports[span_40]
* FR-06: Triage staff shall be able to set problem priority (Low, Medium, High, Urgent)
* FR-07: Triage staff shall assign an open request to specific maintenance personnel

### 2.4 Maintenance & Status Management
* FR-08: Maintenance staff shall view their assigned tasks.
* FR-09: Maintenance staff shall update request status across its lifecycle (`Submitted` -> `Triaged` -> `In Progress` -> `Resolved` -> `Closed`)
* FR-10: System shall notify reporters automatically when status updates occur

### 2.5 Metrics & Reporting
* FR-11: System shall track response and resolution times for each request
* FR-12: System shall allow administrators to view metrics on unresolved issues and recurring faults

---

## 3. Non-Functional Requirements (NFR)

### 3.1 Performance & Usability
* **NFR-01 (Usability):** The reporting form shall be accessible and simple, requiring fewer than 4 steps to submit a report.
* **NFR-02 (Performance):** Status changes and page updates shall load within 2 seconds under normal campus load.

### 3.2 Security & Maintainability
* **NFR-03 (Security):** User data and tickets shall only be accessible to authorized roles.
* **NFR-04 (Maintainability):** The system architecture shall follow modular principles to allow easy integration of change requests and future updates

* @startuml
left to right direction
skinparam packageStyle rectangle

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

Student --> UC1
Student --> UC2
Student --> UC5

Tech --> UC2
Tech --> UC4

Admin --> UC3 : Note: Optional or mapped via System/Tech
Student --> UC3 : (Handled by system routing)

' Simplified cleaner linkage to hit at least 2 actors and 6 use cases:
Student --> UC1
Student --> UC2
Student --> UC5

Tech --> UC2
Tech --> UC4
Tech --> UC6
@enduml
# Use Case Descriptions - CampusFix

Use Case 1: Submit Maintenance Request
 Name: Submit Maintenance Request
 Actor(s): Student (Initiator), CampusFix System
  Goal: The student successfully reports a facility issue (e.g., broken hostel plumbing) to get it logged into the system for repair.
  Precondition:The student must be logged into their CampusFix account.
 Main flow:
  1. Student selects the option to create a new maintenance request.
  2. System displays a form requesting location, category, and a description of the issue.
  3. Student fills in the issue details and uploads an optional photo.
  4. Student clicks "Submit Request".
  5. System validates the inputs, generates a unique tracking ID, and saves the record.
  6. System displays a success message with the tracking ID and estimated review time.
* Alternative flows:
  * *3a. Missing required fields:*
    1. Student leaves mandatory fields (location or description) blank and clicks submit.
    2. System highlights the missing fields and prompts the student to complete them.
    3. Student fills in the missing information and re-submits (returns to step 4 of Main Flow).
  Postcondition: A new maintenance request is stored in the database with a "Pending" status and assigned a unique tracking ID.

---

 Use Case 2: Update Work Progress
 Name: Update Work Progress
 Actor(s): Maintenance Technician (Initiator), CampusFix System
  Goal:The technician updates the real-time status of a repair task so that students and administrators stay informed.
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
* Alternative flows:
  * *3a. Rating omitted:*
    1. Student attempts to submit the text feedback without selecting a star rating.
    2. System refuses the submission and displays an error: "A star rating is required."
    3. Student selects a star rating and clicks "Submit Feedback" again (returns to step 4 of Main Flow).
  Postcondition: The feedback rating and comments are permanently linked to the closed maintenance request record.
  Traceability Matrix - CampusFix

 Part A: Use Case to Requirement
| Use Case ID / Name | Satisfied Functional Requirement(s) |
| :--- | :--- |
| UC1: Submit Maintenance Request | FR1 (Users must be able to log facility issues), FR2 (Users can upload image attachments) |
| UC2: View Request Status | FR3 (Users can track real-time status changes of submitted requests) |
| UC3: Assign Technician | FR4 (Administrators can allocate tasks to available maintenance staff) |
| UC4: Update Work Progress | FR5 (Technicians can modify task status and log progress notes) |
| UC5: Submit Feedback | FR6 (Students can rate and review completed maintenance work) |
| UC6: Generate Maintenance Report | FR7 (Administrators can export summary reports of resolved and pending issues) |

Part B: Requirement to Use Case
| Functional Requirement ID | Description | Covered By Use Case(s) |
| :--- | :--- | :--- |
| FR1 | Users must be able to log facility issues | UC1 (Submit Maintenance Request) |
| FR2| Users can upload image attachments | UC1 (Submit Maintenance Request) |
| FR3 | Users can track real-time status changes | UC2 (View Request Status) |
| FR4 | Administrators can allocate tasks | UC3 (Assign Technician) |
| FR5 | Technicians can modify task status | UC4 (Update Work Progress) |
| FR6 | Students can rate and review completed work | UC5 (Submit Feedback) |
| FR7 | Administrators can export summary reports | UC6 (Generate Maintenance Report) |

CampusFix Architecture & Design Rationale

 1. System Overview
CampusFix is an online issue-reporting and tracking platform designed for Multimedia University of Kenya to streamline campus maintenance workflows. The system enables students and staff to submit maintenance requests, allows facility managers to assign tasks to technicians, and provides administration with real-time analytics on repair status. The system boundary encompasses the CampusFix web application (client interface, backend API server, background notification worker, and database). External actors sitting outside the boundary include Students, Staff/Technicians, Facility Administrators, and external third-party services (Google OAuth and Twilio/SendGrid Communications Gateway).

2. Constraints
1. Technical Constraint: The backend must be containerized and deployed within lightweight server environments with limited RAM (max 1 GB RAM allocated to application runtime). This limits component choices to lightweight runtime frameworks (e.g., Node.js/TypeScript) rather than heavy enterprise suites.
2. Organizational Constraint (Time & Team Size):The application must be designed, implemented, and submitted within a single semester by an individual developer (Leslie Kamau). This limits the architectural complexity, precluding microservices in favor of a clean modular monolith.
3. Organizational Constraint (Budget):The infrastructure cost must remain $0 during initial deployment by utilizing free-tier hosting services (e.g., Vercel/Render and ElephantSQL/Supabase PostgreSQL). This limits automated scaling options and external SaaS API usage limits.
4. Legal & Standards Constraint: System data management must strictly comply with the Kenya Data Protection Act (2019) regarding student and staff personal data storage. This limits data storage choices to encrypted storage protocols and forces authentication records to redact personally identifiable metadata.

---

 3. Architecture Diagram

Structural Overview & Diagram Description
> Pattern Name in Title: Layered Architecture with Event-Driven Job Queue
> 
> (Diagram file stored as `architecture-diagram.drawio` / rendered as `architecture-diagram.png`)

 Architectural Design Decisions

Decision Record 1: Asynchronous Background Processing for Notifications
Decision: Implement a Redis-backed BullMQ asynchronous job queue for handling email and SMS notifications instead of synchronous HTTP calls inside request handlers.
Driven by:NFR-01 (Response Latency & Usability) — Issue submission HTTP responses must complete within 500 milliseconds.
Options Considered:
  1. Synchronous Execution: Sending email/SMS directly inside the HTTP POST API route.
  2. Asynchronous Job Queue:Enqueuing jobs into a background worker queue (Chosen).
  3. Chosen Option and Reasons:Option 2 was chosen because external third-party API gateways (Twilio/SendGrid) introduce variable network latencies (1–3 seconds). Offloading these calls to a background queue allows the API to return a success response to the user immediately.
  4. Trade-off Accepted: Increased operational complexity by requiring a Redis instance alongside the main API server.
Requirements it supports: FR-06 (Automated Notifications), NFR-01 (Response Latency), NFR-03 (Performance).

---

Decision Record 2: Modular Monolith Backend Architecture
Decision:Build the core backend application as a single Modular Monolith instead of multiple microservices.
Driven by:Constraint 2 (Organizational: Single Developer & 1-Semester Deadline)**.
Options Considered:
  1. Microservices Architecture:Splitting Auth, Issues, Notifications, and Analytics into individual deployable services.
  2. Modular Monolith Architecture: Structuring the application into distinct, decoupled module directories within a single codebase (Chosen).
 Chosen Option and Reasons:Option 2 significantly reduces deployment complexity, setup overhead, and inter-service communication latency while keeping code clean for a single developer.
Trade-off Accepted:Independent scaling of individual application functions is lost; the entire monolith must be scaled together.
Requirements it supports: FR-01 through FR-07, Constraint 2 (Organizational Time Limit).

---

 Decision Record 3: PostgreSQL Relational Database Management System
Decision:Select PostgreSQL as the core transactional data store over MongoDB.
Driven by:Data Integrity & Relational Requirements (FR-03, FR-04, FR-05)** — Strict relational dependencies exist between Users, Facilities, Issues, Tech Assignments, and Audit Logs.
Options Considered:
  1. MongoDB (NoSQL Document Store): Flexible schema, easy rapid setup.
  2. PostgreSQL (Relational DBMS):Strong ACID guarantees, strict foreign-key integrity, structured schema (Chosen).
Chosen Option and Reasons:Maintenance reports rely heavily on relational links (e.g., student ID -> ticket ID -> assigned technician ID -> location code). PostgreSQL guarantees ACID compliance and prevents orphaned records.
Trade-off Accepted: Schema modifications require strict SQL migrations during development compared to dynamic document structures.
Requirements it supports: FR-02, FR-03, FR-04, FR-05, NFR-05 (Data Compliance).
Architectural Traceability Matrix

Part A: Component to Requirements & Use Cases

| Component | Supported Use Cases | Supported Functional Requirements (FR) | Supported Non-Functional Requirements (NFR) |
| :--- | :--- | :--- | :--- |
| Client Web Application | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-01 (Usability) |
| API Gateway Router | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07 | NFR-02 (Security), NFR-04 (Availability) |
| Authentication & User Service | UC-01 | FR-01 | NFR-02 (Security), NFR-05 (Privacy/Compliance) |
| Issue Management Service | UC-02, UC-03, UC-04, UC-05 | FR-02, FR-03, FR-04, FR-05 | NFR-03 (Performance) |
| Notification Worker | UC-02, UC-05 | FR-06 | NFR-01 (Latency), NFR-03 (Performance) |
| Analytics & Reporting Service | UC-06 | FR-07 | NFR-03 (Performance) |
| Database Access Layer | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-05 (Security & Compliance) |

---

Part B: Use Case to Component

| Use Case ID | Use Case Name | Responsible Components | Handled Correctly? |
| :--- | :--- | :--- | :--- |
| UC-01 | User Authentication & Authorization | Client Web App, API Gateway Router, Authentication Service, DB Access Layer | Yes |
| UC-02 | Submit Campus Maintenance Ticket | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes |
| UC-03 | View & Filter Reported Issues | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| UC-04 | Assign Ticket to Technician | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| UC-05 | Update Ticket Resolution Status | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes |
| UC-06 | View Maintenance Analytics | Client Web App, API Gateway Router, Analytics Service, DB Access Layer | Yes |

​Ticket (Attributes: ticketId, description, location, status, createdAt; Operations: createTicket(), updateStatus()
​StatusManager (Operations: validateTransition(), notifyUser()
​Category (Attributes: categoryId, name

authenticateUser(userId) from the User Management subsystem (owned by Obande Edgar) to verify reporter credentials.
sendNotification(userId, message) from the Notification subsystem (owned by Oino Peauttoh) to alert users upon status changes.

1. Classes Implemented: Ticket, StatusManager, and Category.
​2. Operations with Real Logic:
​Ticket.createTicket(): Validates that description and location are non-empty strings before instantiating.
​StatusManager.validateTransition(): Enforces logical workflow rules (e.g., cannot transition from Closed back to In Progress).
​Ticket.updateStatus(): Changes the internal state variable only if validateistungsManager returns true.
​Category.isEmergency(): Calculates priority weight based on category type (e.g., electrical/water hazards

Issue Reporting Subsystem: Owner: Leslie Kamau | Reviewer: Obande Edgar
User Authentication Subsystem: Owner: Obande Edgar | Reviewer: Oino Peauttoh
Maintenance Scheduling: Owner: Oino Peauttoh | Reviewer: Muli Greta
Resource Allocation: Owner: Muli Greta | Reviewer: Osoro Lynn
Notification Subsystem: Owner: Osoro Lynn | Reviewer: Leslie Kamau


Subsystem: Issue Reporting & Escalation Core Logic (src/issues/)
Core Logic Implemented: Input validation for issue descriptions, category matching, priority classification rules, and state transitions (Open \rightarrow In-Progress \rightarrow Resolved).
Test Case Summary Table (tests/test-cases-leslie-kamau.)
Partition for Priority Assignment: Low (1–3 days), Medium (24 hrs), High

src/issues/issue.controller.ts.
Evidence (the test, commit or result): Commit fix(issues): handle missing auth context in issue controller and passing test result for TC-08.
Found by test: TC-08 (Public Interface Test)
Retested by (a teammate): Obande Edgar
  
Regression Test Added: Added tests/regression_auth_context.test.js to ensure unauthenticated or missing context payloads throw clean 401 Unauthorized errors instead of crashing with a 500 error.
Part 4: Peer Review Summary
Teammate Reviewed: Obande Edgar (Sct-253-041/2023) — User Authentication Subsystem  










