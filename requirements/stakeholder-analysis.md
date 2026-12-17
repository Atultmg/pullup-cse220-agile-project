# Stakeholder Analysis — PULLUP Attendance System

CSE 220 Principles of Software Engineering · Agile Project Management Simulation

The stakeholders are the people who use, approve, or are affected by the system. Their interest (how much the system matters to them) and influence (how much power they have over decisions) decide how closely each one must be involved.

| Stakeholder | Interest | Influence |
|---|---|---|
| Teacher | High — starts the class, approves waiting scans, uses the report. | High — main user; approves attendance decisions. |
| Student | High — scans the QR code and is marked Present or Late. | Medium — feedback shapes usability, but rules are set by the teacher. |
| College administration | Medium — wants reliable attendance records for the institution. | High — can require or reject the system for official use. |
| Course instructor | Medium — guides and approves the project topic and deliverables. | High — approves scope and assesses the final submission. |
| College IT support | Low — provides classroom Wi-Fi used by the same-network check. | Medium — network availability affects the Wi-Fi verification feature. |

## Requirements Gathering Techniques

- **Interview:** the teacher's needs were gathered by discussing how attendance is taken now, what goes wrong (late students, proxy attendance, paper records), and what the report must contain.
- **Observation:** manual roll-call in class was observed to measure the time it takes and to see how late arrivals are handled.
- **Document analysis:** existing paper attendance registers were studied to learn the record format (name, date, Present/Late) that the digital report must reproduce.
- **Prototype feedback:** early screens of the check-in flow were shown and adjusted, for example making the Present/Late status clearly visible with coloured pills.
