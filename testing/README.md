# Test Cases — PULLUP Attendance System

CSE 220 Principles of Software Engineering · Agile Project Management Simulation

Testing followed a level-based strategy: small parts first (unit testing), then the interaction between parts (integration testing), then complete features as the user sees them (system testing), and finally the whole classroom scenario (user acceptance testing). Both positive cases (valid scan, correct approval) and negative cases (expired QR code, wrong Wi-Fi network, scan after the class has ended, duplicate scan) were included, because preventing misuse is a main purpose of PULLUP. Each test case records its objective, input, expected output, actual output, and result.

The same test matrix is available as a spreadsheet: [test-cases.csv](test-cases.csv) (opens in Excel / Google Sheets).

| Test ID | Level | Objective | Input | Expected Output | Actual Output | Result |
|---|---|---|---|---|---|---|
| TC-01 | Unit | generateQR() creates a new token at each rotation | Call generateQR() twice, 30 seconds apart | Two different QR tokens | Same as expected | Pass |
| TC-02 | Unit | Status decision inside the late window | Class start 11:00, scan 11:07 | Status = Present | Same as expected | Pass |
| TC-03 | Unit | Status decision outside the late window | Class start 11:00, scan 11:14 | Status = Late | Same as expected | Pass |
| TC-04 | Integration | Scan flow saves a record through the database | Valid QR scan by a logged-in student on college Wi-Fi | Attendance record saved with status and time | Same as expected | Pass |
| TC-05 | Integration | Approval updates a waiting record | Teacher approves a waiting scan made at 11:06 | Status becomes Present using the original scan time | Same as expected | Pass |
| TC-06 | System | Teacher starts class and QR is displayed | Teacher logs in and clicks Start Class | Rotating QR code shown on the board | Same as expected | Pass |
| TC-07 | System (negative) | Expired QR code is refused | Scan a screenshot of the QR code after 3 minutes | Error message; attendance not marked | Same as expected | Pass |
| TC-08 | System (negative) | Off-network scan waits for approval | Student scans using mobile data instead of college Wi-Fi | Record held as "Waiting for approval", not Present | Same as expected | Pass |
| TC-09 | System (negative) | Scan after class ended is refused | Student scans after the teacher ends the class | "Class has ended" message; no record created | Same as expected | Pass |
| TC-10 | System (negative) | Duplicate scan does not create two records | Same student scans twice in one class | Only one attendance record; already-marked message | Same as expected | Pass |
| TC-11 | UAT | Teacher completes a full class session | Start class, students scan, approve waiting, end class, open report | Report matches the students present in the room | Same as expected | Pass |
| TC-12 | UAT | Student check-in is fast and clear | Student scans the QR code on the board | Present confirmation shown within a few seconds | Same as expected | Pass |
