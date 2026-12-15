Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
Obande Edgar – Sct-253-041/2023  
Oino Peauttoh – Sct-253-019/2023  
Muli Greta – Sct-253-026/2024  
Osoro Lynn – Sct-253-028/2024
campusfix-team-alpha/
├── README.md
├── week7/ designII-spec.md 

​
My component:
User Management and Authentication Subsystem

What it does:
Manages user registration, secure login authentication (JWT-based), role assignment (Student, Maintenance Staff, Administrator), and profile updates within the CampusFix platform.

Requirements it satisfies:
- REQ-AUTH-01: Users shall be able to register with a valid university email address.
- REQ-AUTH-02: Users shall authenticate securely using encrypted passwords.
- REQ-USER-03: Administrators shall be able to assign and manage user roles (Student, Staff, Admin).

Classes and modules involved:
- User (Core entity class handling attributes like id, email, passwordHash, role)
- AuthController (REST controller handling HTTP endpoints for login and registration)
- AuthService (Business logic layer for token generation and credential validation)
- UserRepository (Data access layer handling database interaction for user records)

Interfaces offered to other members:
- `AuthService.validateToken(String token): User` - Validates session tokens for incoming requests from other modules (e.g., Ticket submission or Facility tracking).
- `User.getRole(): String` - Exposes user roles for authorization checks.

Interfaces I rely on from other members:
- NotificationService module (from Obande Edgar) to trigger email/SMS alerts upon successful account creation or password resets.
- Logging and Auditing utility (from Oino Peauttoh) for tracking failed login attempts.

Design decisions I made, and what they cost:
- Decision: Chose JSON Web Tokens (JWT) for stateless session handling instead of server-side sessions.
- Cost: Increased implementation complexity regarding secure client-side token storage and token revocation handling on logout.
- 
Leslie Kamau - Sct-253-012/2022 - Team Lead & Auth Subsystem Owner
Obande Edgar - Sct-253-041/2023 - Notification Subsystem Owner
Oino Peauttoh - Sct-253-019/2023 - Architecture & Logging Owner
Muli Greta - Sct-253-026/2024 - Reporting & Analytics Owner
Osoro Lynn - Sct-253-028/2024 - Facility & Infrastructure Owner
Live URL: https://campusfix-team.onrender.com


