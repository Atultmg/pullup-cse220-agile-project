# Sequence Diagram — Marking Attendance

The sequence diagram shows the order of messages when a student marks attendance: the student scans the QR code, the system verifies the QR validity and Wi-Fi network with the database, the record is saved as "Waiting for approval" if the student is off-network, the teacher approves it, the status is updated to Present or Late, and the result is shown to the student.

```mermaid
sequenceDiagram
    actor Student
    participant System as PULLUP System
    participant DB as Database
    actor Teacher

    Student->>System: Scan QR code and log in by name
    System->>DB: Verify QR token validity
    DB-->>System: QR valid (within ~2 minutes)
    System->>System: Check same college Wi-Fi
    alt On college Wi-Fi
        System->>DB: Save record (Present/Late by 10-minute window)
    else Off-network
        System->>DB: Save record as "Waiting for approval"
        System->>Teacher: Show waiting request
        Teacher->>System: Approve request
        System->>DB: Update status to Present/Late using scan time
    end
    System-->>Student: Show attendance status
```
