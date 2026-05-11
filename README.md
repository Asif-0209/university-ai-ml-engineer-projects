# University AI/ML Projects

Selected projects I built during my M.S. in Computer Science at Northern Arizona University.
These were developed under the [Teaching Tools Development](https://github.com/Teaching-Tools-Development) initiative — full source lives in those repositories; this page is a curated index.

---

## Class Ticket System
A per-class ticketing system for academic requests (makeup exams, extensions, regrades).
NAU-email login matched to Canvas via API, field-level encryption of student PII, email-confirmed
ticket submission to prevent spam.

**Stack:** Django, Bootstrap, Fernet encryption, Canvas API
**Repo:** [Teaching-Tools-Development/class_ticket_system](https://github.com/Teaching-Tools-Development/class_ticket_system)

---

## Discord Control Panel
Web dashboard for managing a Discord bot — send messages, view logs, monitor status.
Background thread architecture with SQLite as the communication layer between Django and the bot.

**Stack:** Django, Bootstrap, discord.py, SQLite
**Repo:** [Teaching-Tools-Development/discord_control_panel](https://github.com/Teaching-Tools-Development/discord_control_panel)

---

## Visual API Workflow
A visual workflow builder for chaining Canvas LMS API calls — drag-and-drop nodes,
mock-data mode for testing without hitting real Canvas endpoints.

**Stack:** React, Vite, Node.js/Express, Canvas API
**Repo:** [Teaching-Tools-Development/visual_API_workflow](https://github.com/Teaching-Tools-Development/visual_API_workflow)

---

## OMR Grader
Automated optical mark recognition grader for paper bubble sheets.
Template subtraction with statistical outlier detection for robust bubble detection
regardless of scan quality or student marking style.

**Stack:** Python, OpenCV, NumPy
**Repo:** [Teaching-Tools-Development/OMR-grader](https://github.com/Teaching-Tools-Development/OMR-grader)

---

*M.S. Computer Science, Northern Arizona University (SICCS) — 2026*
