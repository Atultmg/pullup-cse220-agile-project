# Gantt Chart — PULLUP Project Timeline

The Gantt chart shows the four-week project timeline. Requirement analysis and backlog planning come first, design and board setup overlap in week 2, and test case design, GitHub documentation, and the sprint review close the project. Overlapping bars show tasks that were worked on in parallel phases of the sprint.

```mermaid
gantt
    title PULLUP Project — Gantt Chart (4-week timeline)
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Planning
    Requirement analysis           :2026-11-30, 5d
    Product backlog and sprint planning :2026-12-03, 5d
    Trello board setup             :2026-12-07, 4d

    section Design
    UML design (use case, class, sequence, activity) :2026-12-07, 7d

    section Sprint 1
    Core attendance flow (US-01 to US-08) :2026-12-09, 14d

    section Testing and Documentation
    Test case design (unit to UAT) :2026-12-16, 6d
    GitHub repository and documentation :2026-12-18, 5d
    Sprint review and report       :2026-12-21, 2d
```
