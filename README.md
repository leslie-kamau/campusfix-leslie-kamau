Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
Obande Edgar – Sct-253-041/2023  
Oino Peauttoh – Sct-253-019/2023  
Muli Greta – Sct-253-026/2024  
Osoro Lynn – Sct-253-028/2024
campusfix-team-alpha/
├── README.md
├── week8/ testing-debugging.md 

​
Owners Table:
Issue Reporting Subsystem: Owner: Leslie Kamau | Reviewer: Obande Edgar
User Authentication Subsystem: Owner: Obande Edgar | Reviewer: Oino Peauttoh
Maintenance Scheduling: Owner: Oino Peauttoh | Reviewer: Muli Greta
Resource Allocation: Owner: Muli Greta | Reviewer: Osoro Lynn
Notification Subsystem: Owner: Osoro Lynn | Reviewer: Leslie Kamau
5. Environment and Schedule: Details automated test frameworks, test data fixtures, and CI execution timelines.
6. Exit Criteria: Dictates that every requirement must have a passing test, code coverage must exceed 70%, and zero critical/serious defects can remain open.  
7. Defects Workflow: Details logging, assignment, fixing, peer retesting, and closure lifecycle.  
Traceability Table: Maps project functional requirements to specific Test Case IDs (TC-01 through TC-40).
CI Test Gate & Failed PR Link: Configured GitHub Actions workflow to block merges on test failures. A historical record of a failing PR subsequently fixed and merged is documented under docs/test-plan.md.
Part 2: Individual Subsystem Implementation & Testing (leslie-kamau)
Subsystem: Issue Reporting & Escalation Core Logic (src/issues/)
Core Logic Implemented: Input validation for issue descriptions, category matching, priority classification rules, and state transitions (Open \rightarrow In-Progress \rightarrow Resolved).

(tests/defects-leslie-kamau.md)
Debugging Method Used: Targeted log messages and stack trace inspection via Node/Jest test runner.
Defect Record:
Defect ID: DEF-01
Problem (what was seen): HTTP POST request to /api/v1/issues returned a 500 Internal Server Error during public interface testing, despite valid payloads.
Cause (what was really wrong): An unhandled NullReferenceException occurred when the controller attempted to extract user metadata from an unauthenticated request mock context.
Fix (what changed): Added an optional chaining middleware guard and an explicit fallback check for request context user tokens in src/issues/issue.controller.ts.
Evidence (the test, commit or result): Commit fix(issues): handle missing auth context in issue controller and passing test result for TC-08.
Found by test: TC-08 (Public Interface Test)
Retested by (a teammate): Obande Edgar

