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
### Md. Ahad Siddiki

**Assigned Feature:** Student Profile and RFID Assignment

**Completed / Progress:**

- Created the initial `Student` SQLAlchemy model in `app/models/student_model.py`.
- Added basic Student fields such as `id`, `student_number`, `full_name`, `email`, and `status`.
- Created the initial `RFIDCard` SQLAlchemy model in `app/models/rfid_model.py`.
- Added basic RFID fields such as `id`, `uid`, `student_id`, and `status`.
- Added a foreign-key relationship from `RFIDCard.student_id` to `Student.id`.
- Planned to use manually entered RFID UIDs until the physical scanner is available.
- The models were still incomplete and had not yet been tested with PostgreSQL.

**Planned Next:**

- Connect the SQLAlchemy models to PostgreSQL.
- Finalize the remaining Student and RFID fields.
- Implement the student-profile creation endpoint.
- Implement the RFID-assignment and RFID-lookup endpoints.
- Add duplicate validation and unit tests.
- Document the feature using Sphinx.

**Challenges / Blockers:** The PostgreSQL database and schema were available, but integration with the SQLAlchemy models was still in progress.

**Status:** In progress; basic model coding completed, but database integration, endpoints, and tests remained incomplete.

**Reported Toggl time:** 2h 37min

---
### Jemima Rahman

**Assigned Feature:** Attendance Confirmation Notification

**Completed / Progress:**

* Implemented the AttendanceNotification data model.
* Implemented the notification request/response schemas (NotificationCreate, NotificationResponse).
* Committed and pushed 3 tested increments separately (model, then schema, exceptions).
* Followed PEP 8 and added docstrings.
* Opened Pull Request #1 (ready to merge, no conflicts with base branch).

**Planned Next:**

Implement the notification service layer (currently drafted locally with a temporary in-memory store).
Implement the notification router/endpoint for the student dashboard.
Add custom exceptions for duplicate/failed notifications.
Commit and push the next small increments once ready.

**Challenges / Blockers:** The service and model can't yet connect to a real database because the shared app/database (Base) setup is still pending. The model is written to plug in cleanly once that's ready — Base inheritance will be updated and the in-memory store swapped for the real repository layer at that point.

**Status:** In progress

**Branch:** attendance-confirmation-notification-by-Jemima

**Commit:** feat(notification): add AttendanceNotification model, exceptions and schemas

**Reported Toggl time:** Not reported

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