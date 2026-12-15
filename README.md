Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
Obande Edgar – Sct-253-041/2023  
Oino Peauttoh – Sct-253-019/2023  
Muli Greta – Sct-253-026/2024  
Osoro Lynn – Sct-253-028/2024
campusfix-team-alpha/
├── README.md
├── week5/ design-spec.md 

​
# CampusFix Architecture & Design Rationale

 1. System Overview
CampusFix is an online issue-reporting and tracking platform designed for Multimedia University of Kenya to streamline campus maintenance workflows. The system enables students and staff to submit maintenance requests, allows facility managers to assign tasks to technicians, and provides administration with real-time analytics on repair status. The system boundary encompasses the CampusFix web application (client interface, backend API server, background notification worker, and database). External actors sitting outside the boundary include Students, Staff/Technicians, Facility Administrators, and external third-party services (Google OAuth and Twilio/SendGrid Communications Gateway).

2. Constraints
1. Technical Constraint: The backend must be containerized and deployed within lightweight server environments with limited RAM (max 1 GB RAM allocated to application runtime). *This limits component choices to lightweight runtime frameworks (e.g., Node.js/TypeScript) rather than heavy enterprise suites.
2. Organizational Constraint (Time & Team Size):The application must be designed, implemented, and submitted within a single semester by an individual developer (Leslie Kamau). This limits the architectural complexity, precluding microservices in favor of a clean modular monolith.
3. Organizational Constraint (Budget): The infrastructure cost must remain $0 during initial deployment by utilizing free-tier hosting services (e.g., Vercel/Render and ElephantSQL/Supabase PostgreSQL). This limits automated scaling options and external SaaS API usage limits.
4. Legal & Standards Constraint:System data management must strictly comply with the Kenya Data Protection Act (2019) regarding student and staff personal data storage. *This limits data storage choices to encrypted storage protocols and forces authentication records to redact personally identifiable metadata.



 3. Architecture Diagram

 Structural Overview & Diagram Description
> Pattern Name in Title: Layered Architecture with Event-Driven Job Queue
> 
> (Diagram file stored as `architecture-diagram.drawio` / rendered as `architecture-diagram.png`)*
 Architectural Design Decisions

 Decision Record 1: Asynchronous Background Processing for Notifications
Decision: Implement a Redis-backed BullMQ asynchronous job queue for handling email and SMS notifications instead of synchronous HTTP calls inside request handlers.
  Driven by: NFR-01 (Response Latency & Usability) — Issue submission HTTP responses must complete within 500 milliseconds.
  Options Considered: 
  1. Synchronous Execution: Sending email/SMS directly inside the HTTP POST API route.
  2. Asynchronous Job Queue:Enqueuing jobs into a background worker queue (Chosen).
 Chosen Option and Reasons: Option 2 was chosen because external third-party API gateways (Twilio/SendGrid) introduce variable network latencies (1–3 seconds). Offloading these calls to a background queue allows the API to return a success response to the user immediately.
Trade-off Accepted: Increased operational complexity by requiring a Redis instance alongside the main API server.
  Requirements it supports: FR-06 (Automated Notifications), NFR-01 (Response Latency), NFR-03 (Performance).



 Decision Record 2: Modular Monolith Backend Architecture
Decision: Build the core backend application as a single Modular Monolith instead of multiple microservices.
 Driven by:Constraint 2 (Organizational: Single Developer & 1-Semester Deadline).
  Options Considered:
  1. Microservices Architecture:Splitting Auth, Issues, Notifications, and Analytics into individual deployable services.
  2. Modular Monolith Architecture:Structuring the application into distinct, decoupled module directories within a single codebase (Chosen).
  Chosen Option and Reasons: Option 2 significantly reduces deployment complexity, setup overhead, and inter-service communication latency while keeping code clean for a single developer.
  Trade-off Accepted: Independent scaling of individual application functions is lost; the entire monolith must be scaled together.
Requirements it supports: FR-01 through FR-07, Constraint 2 (Organizational Time Limit).


 Decision Record 3: PostgreSQL Relational Database Management System
Decision: Select PostgreSQL as the core transactional data store over MongoDB.
Driven by:Data Integrity & Relational Requirements (FR-03, FR-04, FR-05) — Strict relational dependencies exist between Users, Facilities, Issues, Tech Assignments, and Audit Logs.
  Options Considered:
  1. MongoDB (NoSQL Document Store): Flexible schema, easy rapid setup.
  2. PostgreSQL (Relational DBMS): Strong ACID guarantees, strict foreign-key integrity, structured schema (Chosen).
  Chosen Option and Reasons:Maintenance reports rely heavily on relational links (e.g., student ID -> ticket ID -> assigned technician ID -> location code). PostgreSQL guarantees ACID compliance and prevents orphaned records.
Trade-off Accepted: Schema modifications require strict SQL migrations during development compared to dynamic document structures.
Requirements it supports: FR-02, FR-03, FR-04, FR-05, NFR-05 (Data Compliance).

 Architectural Traceability Matrix

Part A: Component to Requirements & Use Cases

| Component | Supported Use Cases | Supported Functional Requirements (FR) | Supported Non-Functional Requirements (NFR) |

| Client Web Application | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-01 (Usability) |
| API Gateway Router | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07 | NFR-02 (Security), NFR-04 (Availability) |
| Authentication & User Service | UC-01 | FR-01 | NFR-02 (Security), NFR-05 (Privacy/Compliance) |
| Issue Management Service | UC-02, UC-03, UC-04, UC-05 | FR-02, FR-03, FR-04, FR-05 | NFR-03 (Performance) |
| Notification Worker | UC-02, UC-05 | FR-06 | NFR-01 (Latency), NFR-03 (Performance) |
| Analytics & Reporting Service | UC-06 | FR-07 | NFR-03 (Performance) |
| Database Access Layer | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-07 | NFR-05 (Security & Compliance) |



 Part B: Use Case to Component

| Use Case ID | Use Case Name | Responsible Components | Handled Correctly? |

| UC-01 | User Authentication & Authorization | Client Web App, API Gateway Router, Authentication Service, DB Access Layer | Yes |
| UC-02 | Submit Campus Maintenance Ticket | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes |
| UC-03 | View & Filter Reported Issues | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| UC-04 | Assign Ticket to Technician | Client Web App, API Gateway Router, Issue Management Service, DB Access Layer | Yes |
| UC-05 | Update Ticket Resolution Status | Client Web App, API Gateway Router, Issue Management Service, Notification Worker, DB Access Layer | Yes 
 | UC-06 |View Maintenance Analytics | Client Web App, API Gateway Router, Analytics Service, DB Access Layer | Yes 


