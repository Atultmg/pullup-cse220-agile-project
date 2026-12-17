# Project Plan — Product Backlog and Sprint 1

CSE 220 Principles of Software Engineering · Agile Project Management Simulation

## Product Backlog

The product backlog contains 10 user stories written in the standard format "As a [user], I want [goal] so that [benefit]". Each story was estimated in story points (relative size, using 1, 2, 3, 5, 8) and given a priority. High-priority stories form the core attendance flow and were taken into Sprint 1 first; low-priority stories remain in the backlog for a later sprint. The total backlog size is 39 story points.

| ID | User Story | Story Points | Priority | Status |
|---|---|---|---|---|
| US-01 | As a teacher, I want to log in and start a class session so that attendance can begin. | 5 | High | Done |
| US-02 | As a teacher, I want to generate a rotating QR code so that students can scan to check in and screenshots cannot be reused. | 8 | High | Done |
| US-03 | As a student, I want to scan the QR code to mark my attendance quickly. | 5 | High | Done |
| US-04 | As a teacher, I want students outside the classroom Wi-Fi to wait for my approval so that remote check-ins are prevented. | 5 | High | In Progress |
| US-05 | As a teacher, I want to approve or reject waiting attendance requests. | 3 | High | In Progress |
| US-06 | As a student, I want to be marked Present or Late automatically based on the 10-minute window. | 3 | Medium | Sprint 1 — To Do |
| US-07 | As a teacher, I want to end the class session so that no more scans are accepted. | 2 | Medium | Sprint 1 — To Do |
| US-08 | As a teacher, I want to view the class attendance report. | 3 | Medium | Sprint 1 — To Do |
| US-09 | As a teacher, I want to export the attendance report as a CSV file. | 2 | Low | Product Backlog |
| US-10 | As a student, I want to view my attendance history. | 3 | Low | Product Backlog |

## Sprint 1 Plan

Sprint 1 is a two-week sprint (9–22 December 2026).

**Sprint goal:** deliver the complete core attendance flow — a teacher can start a class, students can check in by QR scan with Wi-Fi verification and approval, Present/Late is decided automatically, and the teacher can end the class and see the report.

Eight user stories (US-01 to US-08, 34 story points) were selected for the sprint; US-09 and US-10 stay in the product backlog.

| Task | Assigned Role | Deadline | Status |
|---|---|---|---|
| Set up Trello board and product backlog | Scrum Master | Dec 10 | Done |
| Write user stories and estimate story points | Product Owner | Dec 11 | Done |
| Design UML diagrams (use case, class, sequence, activity) | Developer | Dec 13 | Done |
| US-01 Teacher login and start class | Developer | Dec 15 | Done |
| US-02 Rotating QR code generation | Developer | Dec 16 | Done |
| US-03 Student QR scan check-in | Developer | Dec 17 | Done |
| US-04 Same-Wi-Fi check and waiting state | Developer | Dec 18 | In Progress |
| US-05 Approve/reject waiting requests | Developer | Dec 19 | In Progress |
| US-06 Automatic Present/Late marking | Developer | Dec 20 | To Do |
| US-07 End class session | Developer | Dec 21 | To Do |
| US-08 Attendance report view | Developer | Dec 22 | To Do |
| Write and run test cases (unit to UAT) | Tester / QA | Dec 22 | To Do |
| Push documents to GitHub and merge pull request | Documentation | Dec 22 | To Do |

## Project Roles (solo simulation)

This project was completed individually, which the assignment allows, so one person performed all the Agile roles. To keep the simulation honest, the roles were separated by phase: planning work (Product Owner and Scrum Master) first, design work (Developer) next, and checking work (Tester/QA) last.

| Role | Responsibility | How it was done solo |
|---|---|---|
| Product Owner | Owns the product backlog; writes user stories; sets priorities; decides what is in scope. | Wrote the 10 user stories from the teacher's and student's point of view and prioritised the core attendance flow first. |
| Scrum Master | Facilitates the Agile process; plans the sprint; keeps the board updated; removes blockers. | Set up the Trello board, planned Sprint 1 with deadlines, and moved cards between columns as work progressed. |
| Developer | Designs the system (UML diagrams) and builds the features in the sprint. | Produced the use case, class, sequence, and activity diagrams and managed the feature work story by story. |
| Tester / QA | Designs test cases and verifies each feature, including negative cases. | Wrote 12 test cases (unit, integration, system, UAT) after the design was fixed, so testing checked the design instead of copying it. |
| Documentation | Keeps requirements, diagrams, and test documents organised and version controlled. | Maintained the GitHub repository folders, commit messages, and the report. |
