# Daily Scrum 3 - Sprint 1

**RFID-Based Smart Attendance System | Team Zero Six**

## Date, Time and Platform

**30 August 2026, 10:00, 30 Minutes, Discord**

## Attendees

Arpita Roy (AR), Joyoshree Saha (JS), Zakia Binta Syeed (ZBS), Shimul Baidya (SB), Md. Ahad Siddiki (MAS), and Jemima Rahman (JR)

## Scrum Master

**Zakia Binta Syeed**

---

# Team Task Updates

## Arpita Roy

**Assigned Feature:** Role-Based Dashboard Access

### Completed / Progress:

* Tested the dashboard endpoint through Swagger UI using an admin role with mock input.
* Tested invalid role handling and verified the expected **403 Forbidden** response.
* Captured screenshots of both successful and unauthorized access results.
* Added automated tests using `pytest` and verified that **4/4 tests passed**.
* Added documentation for the dashboard feature.
* Committed and pushed the latest changes to `role_based_dashboard_by_arpita`.

### Planned Next:

* Start implementing the frontend dashboard UI for different user roles.
* Complete the integration with the authentication dependency.
* Perform testing with actual authenticated users once authentication integration is available.

### Challenges / Blockers:

Authentication integration is still pending, so testing with actual authenticated users is not complete yet.

### Status:

**In progress**

### Branch:

`role_based_dashboard_by_arpita`

### Reported Toggl Time:

**1 hour 33 minutes**

---

## Joyoshree Saha

**Assigned Feature:** Mark Attendance Using Simulated RFID

### Completed / Progress:

* Implemented RFID scan request and response schemas.
* Added a validated `AttendanceRecord` SQLAlchemy model.
* Implemented RFID card, session-window, and enrollment validation.
* Added service-level and database-level duplicate protection.
* Implemented `POST /attendance/scan`.
* Added meaningful HTTP error mapping for attendance scan failures.
* Registered the attendance router with FastAPI.
* Added unit tests and API integration tests.
* Followed PEP 8 and added Sphinx-compatible documentation.
* Completed Ruff checks and full-project verification.
* Committed and pushed all tested increments.

### Tests:

**Full-suite result: [insert actual full-suite result]**

### Planned Next:

* Verify the feature against the shared PostgreSQL database.
* Validate the attendance flow using shared seed data.
* Complete integration testing with the team's shared database and authentication components.
* Address any integration issues identified during deployment testing.

### Challenges / Blockers:

Live PostgreSQL verification depends on deployment and seed data for the shared database.

### Status:

**Feature implementation complete; integration pending**

### Branch:

`attendance-by-joyoshree`

---

## Zakia Binta Syeed

**Assigned Feature:** Attendance Report Filtering and Search

### Completed / Progress:

* Connected attendance reports to PostgreSQL.
* Added report filtering functionality.
* Implemented attendance percentage calculations.
* Added attendance-related authorization and error handling.
* Imported and verified the database schema.
* Added automated tests.
* Updated feature documentation.
* Verified that **15 tests passed**.
* Verified that **GitHub Actions passed**.
* Committed and pushed the latest implementation.

### Tests:

**15 tests passed**

**GitHub Actions: Passed**

### Planned Next:

* Connect the team's shared authentication and models.
* Add real attendance data for demonstration.
* Perform final integration testing.
* Submit the pull request and request team review.

### Challenges / Blockers:

The feature still needs to be connected with the team's shared authentication and model structure for complete integration testing.

### Status:

**In progress**

### Branch:

`attendance-report-filtering-by-zakia`

### Commits:

* PostgreSQL integration
* Scrum 3 tests
* Documentation

### Reported Toggl Time:

**4 hours**

---

## Shimul Baidya

**Assigned Feature:** Authentication Setup (JWT-based)

### Completed / Progress:

* Set up the local PostgreSQL database with the master schema.
* Built the base FastAPI application skeleton.
* Configured and verified the SQLAlchemy database connection.
* Added a health check route to verify the application-to-database connection.
* Set up core security utilities.
* Implemented password hashing functionality.
* Prepared JWT token generation logic.

### Planned Next:

* Complete the login and authentication flow.
* Define the SQLAlchemy `User` model.
* Define the required user schemas.
* Build the authentication service.
* Implement the `/login` endpoint.
* Generate JWT tokens through the login flow.
* Test authentication by securing the first protected route.

### Challenges / Blockers:

No major blocker was reported. However, several team features are waiting for the shared authentication components to be completed and integrated.

### Status:

**In progress**

### Branch:

**authentication_by_shimul**

---
## Md. Ahad Siddiki

**Assigned Feature:** Student Profile and RFID Assignment

### Completed / Progress

- Connected SQLAlchemy models to PostgreSQL via the database engine and session dependency in `app/database.py`, wired through FastAPI's `get_db`.
- Finalized the Student and RFIDCard fields in `student_model.py` and `rfid_model.py`, including:
  - Foreign-key relationship between Student and RFIDCard.
  - Unique constraints on `registration_number`, email, and RFID `uid`.

- Implemented the student-profile creation endpoint:
  - `POST /students`
  - Backed by `StudentRFIDService`.
- Implemented the RFID-assignment endpoint: `POST /students/{id}/rfid`
- Implemented the RFID-lookup endpoint: `GET /students/by-rfid/{uid}`
- Added student search: `GET /students/search`
- Added single-student lookup: `GET /students/{id}`
- Added duplicate validation in the service layer:
  - Rejects conflicting rolls, registration numbers, or emails with HTTP `409`.
  - Blocks duplicate or already-in-use RFID UIDs.
  - Allows RFID assignment only to active students who do not already have an active card.
- Added a unit test for student-profile validation in `tests/test_student_profile.py`.
- Documented the feature using Sphinx with the documentation source added under `docs/`.

### Planned Next

- Expand unit test coverage to the service layer, including:
  - Duplicate detection.
  - RFID assignment conflicts.
  - RFID lookup.
- Integrate the actual RFID reader/scanner when the physical hardware becomes available, replacing the currently simulated UIDs.
- Add CI to automatically run tests and lint checks on pushed branches.

### Challenges / Blockers

- **None blocking.**
- The remaining RFID hardware integration work cannot begin until the physical scanner is provided, so UIDs are currently being simulated.

### Status

**In Progress**

The complete student-profile and RFID API workflow, including validation, tests, and documentation, has been implemented. **No blocking issues remain.**

---

## Jemima Rahman

**Assigned Feature:** Attendance Confirmation Notification

### Completed / Progress:

* Implemented the Notification data model aligned with the team's shared PostgreSQL `notifications` table.
* Implemented notification request and response schemas:

  * `NotificationCreate`
  * `NotificationResponse`
* Added validation for `notification_type` values.
* Implemented custom exceptions:

  * `NotificationError`
  * `DuplicateNotificationError`
  * `NotificationDeliveryError`
* Implemented the notification service layer with a temporary in-memory store.
* Added deduplication logic based on `deduplication_key`.
* Implemented the notification router:

  * `GET /notifications/users/{user_id}`
* Wrote and passed **10 pytest unit tests** covering schema validation and exception behavior.
* Followed PEP 8 and added docstrings throughout the implementation.
* Opened **Pull Request #1**.
* Committed the work in separate logical commits covering model, schema, exceptions, service/router, schema updates, and tests.

### Tests:

**10 pytest tests passed**

### Planned Next:

* Connect notification creation to the RFID attendance flow.
* Replace the temporary in-memory store with the real repository/database layer.
* Connect the notification system with the shared PostgreSQL database.
* Confirm whether student dashboard UI and email integration are included in Sprint 1.
* Add additional pytest tests for the service layer after connecting to the real data source.

### Challenges / Blockers:

The notification service and model cannot connect to the real database until the shared application/database setup is fully available. The feature also depends on the RFID attendance flow because notifications are triggered after a successful attendance scan.

### Status:

**In progress**

### Branch:

`attendance-confirmation-notification-by-Jemima`

### Commits:

Model, schema, exceptions, service, router, schema/service updates, and pytest tests

---

# Summary of Impediments

* **Authentication integration** is still pending and is blocking complete testing of role-based dashboard access.
* **Shared authentication and models** still need to be connected with the attendance report feature.
* **Live PostgreSQL verification and seed data** are required for complete integration testing of the RFID attendance feature.
* **Notification integration** depends on the shared database layer and the successful RFID attendance flow.
* Several features are implemented independently but require the team's **shared database, authentication, and model components** for final integration.

---

# Agreements and Decisions

* Continue developing features using separate feature branches.
* Follow the agreed development workflow: implement a small increment, test it, document it, commit, and push.
* Use the shared PostgreSQL database and SQLAlchemy models as the common integration layer.
* Complete authentication integration before performing final role-based access testing.
* Connect notification generation to the RFID attendance flow after the attendance and shared database components are available.
* Perform integration testing using real database records and shared authentication rather than relying only on mock inputs.
* Maintain automated tests and documentation for each feature before requesting final review.

---

# Next Steps

* Complete and integrate the shared JWT-based authentication system.
* Finalize the shared PostgreSQL database and SQLAlchemy model integration.
* Integrate the RFID attendance feature with the shared database and seed data.
* Connect attendance reports with shared authentication and models.
* Replace the notification service's temporary in-memory storage with the real database repository.
* Integrate attendance confirmation notifications with successful RFID scans.
* Continue frontend dashboard development for different user roles.
* Perform cross-feature integration testing.
* Submit remaining pull requests and conduct team code reviews.
* Prepare the implemented features for final Sprint 1 verification.

---

# Overall Sprint 1 Status

**Sprint 1 is progressing well, with the major feature implementations substantially developed.** Individual features have been implemented and tested independently, including RFID attendance, attendance reporting, role-based dashboard access, authentication groundwork, and notification handling.

The primary remaining work is **integration**: connecting the individual features to the shared PostgreSQL database, authentication system, common models, and actual attendance data. Once these shared components are integrated, the team will perform end-to-end testing across the complete attendance workflow.

**Overall Status: In Progress — Integration and final verification pending.**
