# Daily Scrum 1 - Sprint 1

**RFID-Based Smart Attendance System | Team Zero Six**

## Date, Time and Platform

25 August 2026, 10:00 PM, Discord

## Updates Documented For

Md. Ahad Siddiki (MAS), Arpita Roy (AR), Zakia Binta Syeed (ZBS), and Joyoshree Saha (JS)

## Scrum Master

Joyoshree Saha (JS)

## Team Task Updates

### Md. Ahad Siddiki

**Assigned Feature:** Student Profile and RFID Assignment

**Completed / Progress:**
- Reviewed the assigned feature and its requirements.
- Created `feature/student-profile-rfid_by_Ahad`.
- Created the initial MVC files for the Student and RFID feature.
- Agreed on the RFID lookup interface required by the attendance feature.
- Started identifying the required Student and RFID database fields.

**Planned Next:**
- Finalize the Student/RFID database structure.
- Implement the models and controller.
- Add duplicate validation and unit tests.

**Challenges / Blockers:** Waiting for the shared database connection and schema.

**Status:** In progress; implementation is not complete.

*Reported Toggl time: 1 hour 23 minutes.*

---

### Arpita Roy

**Assigned Feature:** Role-Based Dashboard Access

**Completed / Progress:**
- Reviewed the assigned feature and requirements.
- Created `role_based_dashboard_by_arpita`.
- Created initial permissions, schema, service, and router files.
- Defined the initial role-based permission logic.

**Planned Next:**
- Finalize the dashboard API and permission logic.
- Integrate `get_current_user()` and the shared authentication dependency.
- Test dashboard access for different user roles.

**Challenges / Blockers:** Waiting for the shared authentication interface and final User schema.

**Status:** In progress; authentication integration remains.

*Reported Toggl time: 2 hours 20 minutes.*

---

### Zakia Binta Syeed

**Assigned Feature:** Attendance Report Filtering and Search

**Completed / Progress:**
- Reviewed requirements and identified report filters, response fields, calculations, and dependencies.
- Created `attendance-report-filtering-by-zakia`.
- Created the initial schema, repository, service, and controller files.
- Added initial tests; four tests passed.
- Added report-design documentation and pushed the work to GitHub.

**Planned Next:**
- Connect the feature with the final Attendance model.
- Connect shared authentication and authorization.
- Complete filtering and search during Scrum 2.

**Challenges / Blockers:** Waiting for the final shared Attendance model and authentication system.

**Status:** Scrum 1 increment completed; the complete feature remains in progress.

*Reported Toggl time: 4 hours 53 minutes.*

---

### Joyoshree Saha

**Assigned Feature:** Mark Attendance Using Simulated RFID

**Completed / Progress:**
- Created the Product Backlog and Sprint 1 Backlog.
- Organized the Trello card and tracked work in Toggl.
- Helped assign one use case to each team member and estimate completion time.
- Reviewed the attendance requirements and SRS Section 3.1.2.
- Pulled the latest shared project structure from main.
- Created and pushed `attendance-by-joyoshree`.
- Confirmed the Student/RFID interface with Ahad.
- Prepared the initial API contract and validation rules.

**Planned Next:**
- Write initial unit tests.
- Create the attendance schema and model.
- Start implementing the simulated RFID attendance workflow.

**Challenges / Blockers:** The shared database and *AttendanceSession* structures are not finalized. The feature also depends on the Student/RFID implementation.

**Status:** Planning completed; implementation and tests have not started. In progress, no implementation commit has been made yet.

*Reported Toggl time: 4 hours 23 minutes.*

---

### Jemima Rahman

**Assigned Feature:** Attendance Confirmation Notification

**Current Status:** Reviewed the assigned feature and analyzed the requirements for the attendance report, including the possible filters, required response fields, calculations, and dependencies. Also reviewed the existing project structure and identified which folders and files may be needed for implementing the report feature. No actual implementation or code changes have been made yet.

**Next Steps:**
- Create the required feature folders and files based on the existing project structure.
- Plan the report schema, service, and router structure.
- Identify the required filters for department, batch, section, course, student, and date range.
- Plan the attendance summary and percentage calculations.
- Review the existing Student and Attendance models before implementation.

**Status:** Analyzing requirements and project structure; implementation has not started yet.

---

## Summary of Impediments

- Shared database connection and schema are not finalized.
- Report and attendance features depend on final shared model contracts.
- Dashboard and report features depend on the shared authentication interface.

## Agreements and Decisions

- Attendance will use `Student.id`, `RFIDCard.uid`, `RFIDCard.student_id`, and active-card status `active`.
- Course identifiers use three-digit integers, for example 401 and 412.
- Members will work on personal feature branches and push meaningful tested increments.

## Next Steps

- Finalize database, model, AttendanceSession, and authentication contracts.
- Follow the agreed flow: update tests, implement a small part, run tests, commit, push, and post a Scrum update.
- Joyoshree will begin with schema tests and will report a commit only after the tested increment exists.

## Record Scope

*This document consolidates the supplied Scrum updates for Ahad, Arpita, Zakia, and Joyoshree. No implementation status was inferred for members whose updates were not supplied.*
