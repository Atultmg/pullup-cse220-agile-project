# Activity Diagram — Marking Attendance

The activity diagram shows the flow of decisions. After login and scanning, the first decision checks whether the QR code is valid; an invalid or expired code shows an error and ends the flow. The second decision checks the 10-minute window to mark the student Present or Late, and the record is then saved.

```mermaid
flowchart TD
    Start([Start]) --> Login[Student logs in]
    Login --> Scan[Scan QR code]
    Scan --> Valid{QR code valid?}
    Valid -- No --> Error[Show error: expired or invalid code]
    Error --> End([End])
    Valid -- Yes --> Wifi{Same college Wi-Fi?}
    Wifi -- No --> Waiting[Record held as Waiting for approval]
    Waiting --> Approve{Teacher approves?}
    Approve -- No --> Rejected[Attendance rejected]
    Rejected --> End
    Approve -- Yes --> Window{Within 10 minutes of class start?}
    Wifi -- Yes --> Window
    Window -- Yes --> Present[Mark Present]
    Window -- No --> Late[Mark Late]
    Present --> Save[Save attendance record]
    Late --> Save
    Save --> End
```
