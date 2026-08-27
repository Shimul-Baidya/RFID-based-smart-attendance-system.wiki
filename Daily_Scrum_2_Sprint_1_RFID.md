# Daily Scrum 2 - Sprint 1
**RFID-Based Smart Attendance System | Team Zero Six**

## Date, Time and Platform
26 August 2026, 10:50 PM, 10 minutes , Discord.

## Attendees
Arpita Roy (AR), Joyoshree Saha (JS), Zakia Binta Syeed (ZBS), and Shimul Baidya (SB), Md. Ahad Siddiki (MAS), Jemima Rahman (JR)

## Scrum Master
Arpita Roy (AR)

## Team Task Updates

### Arpita Roy
**Assigned Feature:** Role-Based Dashboard Access

**Completed / Progress:**
- Created and configured `main.py`.
- Successfully ran the server.
- Tested the dashboard endpoint through Swagger UI with an admin role (mock input).
- Tested invalid role handling and verified 403 Forbidden response.
- Captured screenshots of both successful and unauthorized test results.
- Committed and pushed the latest changes to `role_based_dashboard_by_arpita`.

**Planned Next:**
- Add automated tests using pytest.
- Start implementing the frontend dashboard UI for different user roles.
- Integrate the dashboard with the authentication dependency.

**Challenges / Blockers:** Authentication integration is pending.

**Status:** In progress; not complete.

**Reported Toggl time:** 1 hour 30 minutes

---

### Joyoshree Saha
**Assigned Feature:** Mark Attendance Using Simulated RFID

**Completed / Progress:**
- Implemented the RFID scan request schema.
- Added RFID UID normalization and session ID validation.
- Wrote and passed 3 pytest unit tests.
- Followed PEP 8 and added Sphinx-compatible docstrings.
- Committed and pushed the tested increment.

**Planned Next:**
- Implement the attendance scan response schema.
- Add three-digit course ID and response-field validation.
- Write and run response-schema unit tests.
- Commit and push the next small increment.

**Challenges / Blockers:** The response schema can be developed independently, but the attendance model and service depend on the final shared database and AttendanceSession structure.

**Status:** In progress

**Branch:** `attendance-by-joyoshree`

**Commit:** `feat(attendance): validate RFID scan requests`

**Reported Toggl time:** 1 hour 50 minutes

---

### Zakia Binta Syeed
**Assigned Feature:** Attendance Report Filtering and Search

**Completed / Progress:**
- Added filters for department, batch, section, course, student, and date.
- Connected the report workflow.
- Added attendance total, percentage, and low-attendance status.
- Added tests and updated documentation.
- Committed and pushed the work.

**Planned Next:**
- Connect the shared dependencies.
- Handle remaining edge cases.
- Finish testing and documentation.
- Create the pull request.

**Challenges / Blockers:** Shared PostgreSQL repository and authentication are not merged yet.

**Status:** In progress

**Branch:** `attendance-report-filtering-by-zakia`

**Commits:** `a124720`, `5a353b1`

**Reported Toggl time:** 3 hours

---

### Shimul Baidya
**Assigned Feature:** Authentication Setup (JWT-based)

**Completed / Progress:**
- Added a `.env.example` with the JWT secret, algorithm, and expiry settings.
- Created `app/core/config.py`, a pydantic-settings module that loads env vars and provides a settings singleton.
- Implemented `app/core/security.py`: password hashing (bcrypt via passlib) and helper functions to create/verify JWT tokens, with inline comments.
- Added `app/schemas/user.py` with Pydantic models for `UserCreate` (email + password) and `UserResponse` (id + email).

**Planned Next:**
- Wire up FastAPI routes for `/register` and `/login`.
- Add a temporary in-memory user store / mock DB layer for the demo.
- Write unit tests for the security helpers.

**Challenges / Blockers:** None reported.

**Status:** In progress; groundwork complete, endpoints not yet implemented.

**Reported Toggl time:** Not reported

---

## Summary of Impediments
- Authentication integration remains pending for the dashboard feature.
- Attendance model and service still depend on the final shared database and AttendanceSession structure.
- Shared PostgreSQL repository and authentication are not merged yet, blocking the report feature.

## Agreements and Decisions
No new agreements or decisions were recorded in this update; prior Scrum 1 agreements (`Student.id` / `RFIDCard.uid` / `RFIDCard.student_id` / active-card status; three-digit course IDs; personal feature branches with tested increments) remain in effect.

## Next Steps
- Merge the shared authentication module.
- Finalize the shared database.
- Continue the agreed flow: update tests, implement a small part, run tests, commit, push, and post a Scrum update.
- Scrum 3 Update meeting

## Record Scope
This document consolidates the supplied Scrum updates for Arpita, Joyoshree, Zakia, and Shimul Baidya. No implementation status was inferred for members whose updates were not supplied.