# Requirements Document — PULLUP Attendance System

CSE 220 Principles of Software Engineering · Agile Project Management Simulation

## Functional Requirements

Functional requirements describe what the system must do:

- **FR-1:** The teacher shall log in with a teacher account; student accounts shall not access teacher pages.
- **FR-2:** The teacher shall start a class session from the dashboard.
- **FR-3:** The system shall display a QR code that rotates about every 30 seconds, with each code valid for about 2 minutes.
- **FR-4:** The student shall log in by name after scanning the QR code to mark attendance.
- **FR-5:** The system shall check whether the scan comes from the same college Wi-Fi; off-network scans shall be held as "Waiting for approval".
- **FR-6:** The teacher shall approve or reject each waiting attendance request.
- **FR-7:** The system shall mark a scan within 10 minutes of class start as Present and a later scan as Late.
- **FR-8:** The system shall prevent duplicate records when a student scans more than once in the same class.
- **FR-9:** The teacher shall end the class session, after which no further scans are accepted.
- **FR-10:** The system shall show a Present/Late attendance report for the class and allow it to be exported as a CSV file.

## Non-Functional Requirements

Non-functional requirements describe how well the system must work:

1. **Usability:** a student should complete check-in in under 10 seconds, with no app installation — only a phone camera and browser.
2. **Performance:** the QR code refreshes smoothly on the teacher's board and the report loads within a few seconds for a full class.
3. **Security:** rotating, short-lived QR codes prevent screenshot reuse; teacher pages are restricted to teacher accounts.
4. **Reliability:** exactly one attendance record exists per student per class, even if the student scans repeatedly.
5. **Compatibility:** the system works on any smartphone with a camera and on the teacher's laptop browser.
6. **Maintainability:** requirements, diagrams, and test cases are documented and version controlled so the system can be changed safely later.
