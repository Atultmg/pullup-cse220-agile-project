# Class Diagram — PULLUP Attendance System

The class diagram shows the main classes. A **Teacher** conducts many **ClassSessions**; each ClassSession contains many **AttendanceRecords**; and each **Student** has many AttendanceRecords over time. The ClassSession holds the current `qrToken` used for the rotating QR code, and AttendanceRecord stores the status (Present, Late, or Waiting for approval) and scan time.

```mermaid
classDiagram
    class Student {
        +studentID
        +name
        +login()
        +scanQR()
    }
    class Teacher {
        +teacherID
        +name
        +startClass()
        +approveAttendance()
        +endClass()
    }
    class ClassSession {
        +sessionID
        +subject
        +date
        +qrToken
        +generateQR()
        +endClass()
    }
    class AttendanceRecord {
        +recordID
        +status
        +scanTime
        +saveRecord()
    }

    Teacher "1" --> "*" ClassSession : conducts
    ClassSession "1" --> "*" AttendanceRecord : contains
    Student "1" --> "*" AttendanceRecord : has
```
