# pullup — QR-Based College Attendance System

**Agile Project Management Simulation — Managing the Software Lifecycle with Trello and GitHub**

CSE 220 Principles of Software Engineering · Model Institute of Technology (MIT College)
Submitted by: Atul Ghalan Lama · Instructor: Ujawal Thapa · December 2026

## About the project

Attendance is taken in almost every college class, yet the manual method of calling names one by one wastes class time, is easy to record wrongly, and produces paper records that are hard to search or summarise later. **PULLUP** solves this problem with a QR code:

- The teacher starts a class from a simple dashboard and a QR code appears on the board. The code rotates about every 30 seconds and each code stays valid for roughly two minutes, so a photo or screenshot of the code cannot be reused later.
- Students scan the code with their phones to mark attendance — no app installation, only a phone camera and browser.
- The system checks that the student is really in the class: a scan from the same college Wi-Fi is accepted directly, while a scan from another network goes to the teacher as **"Waiting for approval"** and is accepted only after the teacher approves it.
- Timing decides the mark automatically — a scan within the first 10 minutes of class is **Present**, and a scan after that window is **Late**.
- When the teacher ends the class, the system shows a Present/Late report that can be downloaded as a CSV file.

The real system was built with Python and Flask with a SQLite database. This repository is not the code — it is the **managed project lifecycle** for the CSE 220 course project: an individual simulation of a team Agile process, using **Trello** for planning and **GitHub** for document version control, from requirement analysis through design and testing.

## Project scope

**In scope**

- Two user roles only: Teacher and Student.
- Teacher login, starting a class, and generating a rotating QR code.
- Student check-in by QR scan, with automatic Present/Late marking using a 10-minute late window.
- Same-Wi-Fi verification, with a "Waiting for approval" state and teacher approve/reject for off-network scans.
- Ending the class session and viewing the attendance report.
- Project management artefacts: product backlog, Sprint 1 plan, Gantt chart, Trello board, UML diagrams, test cases, and this GitHub repository.

**Out of scope**

- Location (GPS) tracking of students — the "in the class" check is same Wi-Fi plus teacher approval only, by decision.
- Managing many classes, subjects, or departments at the same time; one class session at a time is supported.
- Native mobile applications; the system is web-based and runs in a phone browser.
- Fee payment, timetable management, and other college administration features.
- New coding in this assignment — the deliverable is the managed project lifecycle (planning, design, and testing documents), as instructed.

## Repository guide

| Folder | Contents |
|---|---|
| [`requirements/`](requirements/) | Functional and non-functional requirements, stakeholder analysis, and requirements gathering techniques |
| [`design/`](design/) | UML diagrams — use case, class, sequence, and activity diagrams |
| [`testing/`](testing/) | Test cases covering unit, integration, system, and user acceptance testing |
| [`docs/`](docs/) | Product backlog, Sprint 1 plan, Gantt chart, and Trello board |

## How the project was managed

- **Trello** was used for project planning — the product backlog of 10 user stories with story points and priorities, organised into Sprint 1 on a board with Product Backlog / Sprint 1 — To Do / In Progress / Done lists.
- **GitHub** was used for document version control — requirements, UML diagrams, and test cases stored with a clear folder structure, meaningful commit messages, and a feature branch merged through a pull request.
- As an individual simulation, the Agile roles (Product Owner, Scrum Master, Developer, Tester/QA, Documentation) were separated by phase: planning first, design next, and testing last against the earlier documents.
