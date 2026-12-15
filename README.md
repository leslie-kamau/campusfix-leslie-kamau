Multimedia university of Kenya
Leslie Kamau
Sct-253-012/2022
├── README.md
├── week4/ use-case-model.md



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
  Precondition:The student must be logged into their CampusFix account.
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
* **Postcondition:** A new maintenance request is stored in the database with a "Pending" status and assigned a unique tracking ID.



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
Postcondition:The request status is updated in the database, and the student is notified of the progress change.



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
 Alternative flows:
  3a. Rating omitted:
    1. Student attempts to submit the text feedback without selecting a star rating.
    2. System refuses the submission and displays an error: "A star rating is required."
    3. Student selects a star rating and clicks "Submit Feedback" again (returns to step 4 of Main Flow).
     Postcondition: The feedback rating and comments are permanently linked to the closed maintenance request record.


 Traceability Matrix - CampusFix

 Part A: Use Case to Requirement
 Use Case ID / Name | Satisfied Functional Requirement(s) 

 UC1: Submit Maintenance Request  FR1 (Users must be able to log facility issues), FR2 (Users can upload image attachments) 
 UC2: View Request Status  FR3 (Users can track real-time status changes of submitted requests) 
 UC3: Assign Technician  FR4 (Administrators can allocate tasks to available maintenance staff) 
 UC4: Update Work Progress  FR5 (Technicians can modify task status and log progress notes) 
 UC5: Submit Feedback  FR6 (Students can rate and review completed maintenance work) 
 UC6: Generate Maintenance Report  FR7 (Administrators can export summary reports of resolved and pending issues) 

 Part B: Requirement to Use Case
| Functional Requirement ID | Description | Covered By Use Case(s) |

FR1  Users must be able to log facility issues  UC1 (Submit Maintenance Request) 
FR2  Users can upload image attachments  UC1 (Submit Maintenance Request) 
FR3  Users can track real-time status changes  UC2 (View Request Status) 
FR4  Administrators can allocate tasks  UC3 (Assign Technician) 
FR5  Technicians can modify task status  UC4 (Update Work Progress) 
FR6  Students can rate and review completed work  UC5 (Submit Feedback) FR7  Administrators can export summary reports  UC6 (Generate Maintenance Report) 




 Week 4: Use Case Model - CampusFix

 Use Case Diagram
![Use Case Diagram](use-case-diagram.png)

 Reflection on Requirements
Drawing the use case diagram revealed distinct boundaries and workflow gaps in the initial Week 3 requirements draft. Specifically, the initial description of request tracking was overly vague, treating status tracking as a passive database read rather than an interactive process involving both the student and the technician. Furthermore, mapping out the actors forced the explicit definition of the feedback cycle (UC5), which was previously missing from the functional requirements because the initial focus was heavily weighted toward issue submission rather than post-repair closing. Separating the technician's progress updates (UC4) from the student's view status (UC2) also clarified that internal task updates require distinct operational triggers separate from end-user viewing mechanisms.

 Changes Made to Week 3 SRS (`week3/srs-draft.md`)
 Added **FR6** ("Students can rate and review completed maintenance work") to explicitly support the newly defined Use Case 5.
 Refined FR3 and FR5 to clearly distinguish between student status viewing permissions and technician status-updating workflows. 
  


