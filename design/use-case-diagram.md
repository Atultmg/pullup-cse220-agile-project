# Use Case Diagram — PULLUP Attendance System

The use case diagram shows the two actors and what each can do. The **Student** logs in, scans the QR code, and views personal attendance. The **Teacher** logs in, starts the class and generates the QR code, approves attendance, views the report, and ends the class. Login is shared by both actors.

```mermaid
flowchart LR
    Student([Student])
    Teacher([Teacher])

    subgraph PULLUP["PULLUP Attendance System"]
        Login((Login))
        Scan((Scan QR Code))
        ViewMine((View My Attendance))
        Start((Start Class and Generate QR))
        Approve((Approve Attendance))
        Report((View Attendance Report))
        End((End Class))
    end

    Student --- Login
    Student --- Scan
    Student --- ViewMine
    Teacher --- Login
    Teacher --- Start
    Teacher --- Approve
    Teacher --- Report
    Teacher --- End
```
