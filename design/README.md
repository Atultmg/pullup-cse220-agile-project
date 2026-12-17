# Design — UML Diagrams

Four UML diagrams describe the design of PULLUP from different viewpoints. They were drawn from the requirements in [`../requirements/`](../requirements/).

| Diagram | File | What it shows |
|---|---|---|
| Use Case Diagram | [use-case-diagram.md](use-case-diagram.md) | The two actors (Student, Teacher) and what each can do: login, scan QR, view attendance, start class, approve attendance, view report, end class. |
| Class Diagram | [class-diagram.md](class-diagram.md) | The main classes (Student, Teacher, ClassSession, AttendanceRecord) with attributes, methods, associations, and multiplicities. |
| Sequence Diagram | [sequence-diagram.md](sequence-diagram.md) | The order of messages when a student marks attendance, including QR/Wi-Fi verification and teacher approval. |
| Activity Diagram | [activity-diagram.md](activity-diagram.md) | The flow of decisions: QR validity check, Wi-Fi check, approval, and the 10-minute Present/Late window. |
