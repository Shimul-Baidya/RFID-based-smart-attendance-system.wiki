# Software Requirements Specification

## RFID-Based Smart Attendance System

**Prepared by**

Shimul Baidya, Md. Ahad Siddiki  
Arpita Roy, Zakia Binta Syeed  
Joyoshree Shaha, Jemima Rahman Appi  

**July 2026**

---

## Table of Contents

- [1. Introduction](#1-introduction)
   - [1.1 Purpose](#11-purpose)
   - [1.2 Intended Audience](#12-intended-audience)
   - [1.3 Intended Use](#13-intended-use)
   - [1.4 Product Scope](#14-product-scope)
   - [1.5 Risk Definition](#15-risk-definition)
- [2. Overall Description](#2-overall-description)
   - [2.1 User Classes and Characteristics](#21-user-classes-and-characteristics)
      - [2.1.1 System Administrator](#211-system-administrator)
      - [2.1.2 Teacher](#212-teacher)
      - [2.1.3 Student](#213-student)
      - [2.1.4 Staff](#214-staff)
   - [2.2 User Needs](#22-user-needs)
      - [2.2.1 Teacher Needs](#221-teacher-needs)
      - [2.2.2 Student Needs](#222-student-needs)
      - [2.2.3 Staff Needs](#223-staff-needs)
      - [2.2.4 System Administrator Needs](#224-system-administrator-needs)
   - [2.3 Operating Environment](#23-operating-environment)
      - [2.3.1 Hardware Platform](#231-hardware-platform)
      - [2.3.2 Operating System](#232-operating-system)
      - [2.3.3 Software Components and Applications](#233-software-components-and-applications)
      - [2.3.4 Database Compatibility](#234-database-compatibility)
   - [2.4 Constraints](#24-constraints)
   - [2.5 Assumptions](#25-assumptions)
- [3. Requirements](#3-requirements)
   - [3.1 Functional Requirements](#31-functional-requirements)
      - [3.1.1 Creating Student Profiles and Assigning RFID Cards](#311-creating-student-profiles-and-assigning-rfid-cards)
      - [3.1.2 Marking Attendance with an RFID Card](#312-marking-attendance-with-an-rfid-card)
      - [3.1.3 Generate Reports](#313-generate-reports)
      - [3.1.4 Export Attendance Report](#314-export-attendance-report)
      - [3.1.5 Attendance Confirmation Notification](#315-attendance-confirmation-notification)
      - [3.1.6 Manual Correction Request Notification](#316-manual-correction-request-notification)
      - [3.1.7 Email Notification for Attendance Updates](#317-email-notification-for-attendance-updates)
      - [3.1.8 Teacher Alert for Irregular Students](#318-teacher-alert-for-irregular-students)
      - [3.1.9 Report Generation and Export Notification](#319-report-generation-and-export-notification)
      - [3.1.10 Low Attendance Alert](#3110-low-attendance-alert)
      - [3.1.11 User (Student, Teacher & Admin) Profile Management](#3111-user-student-teacher-admin-profile-management)
      - [3.1.12 Role-Based Dashboard Access](#3112-role-based-dashboard-access)
      - [3.1.13 Comment / Remark Management](#3113-comment-remark-management)
      - [3.1.14 Managing Remarks (Edit / Delete)](#3114-managing-remarks-edit-delete)
      - [3.1.15 Providing Justification for Correction Requests](#3115-providing-justification-for-correction-requests)
      - [3.1.16 Viewing Teacher Feedback](#3116-viewing-teacher-feedback)
   - [3.2 Non-Functional Requirements](#32-non-functional-requirements)
      - [3.2.1 Performance Requirements](#321-performance-requirements)
      - [3.2.2 Safety Requirements](#322-safety-requirements)
      - [3.2.3 Security Requirements](#323-security-requirements)
      - [3.2.4 Software Quality Attributes](#324-software-quality-attributes)
      - [3.2.5 Business Rules](#325-business-rules)

---

# 1. Introduction

## 1.1 Purpose
This Software Requirements Specification (SRS) describes the functional and non-functional requirements of the RFID-Based Attendance Management System.

The system was built with the goal to make attendance faster, easier, and more reliable. Rather than calling student's names manually or filling registers by hand, students simply tap their RFID cards and their attendance marked as present. It saves time and also accurate. It helps reduce the mistakes that can happen when attendance is recorded manually.

The system makes it more convenient for teachers and administrator to take the attendance and keep attendance records. Attendance records are stored in an organized manner. So it is easy to access whenever needed. The system also allows reports to be generated quickly, saving time and effort.

Security wasn't an afterthought either. Only authorized users can access attendance records, keeping student data protected. And if the institution ever needs to add features or make adjustments down the line, the system is built to accommodate that there is no need to start from scratch.

## 1.2 Intended Audience
- **End Users( Students & Teachers):** To understand how the system automates attendance tracking, generates reports, and minimizes manual entry in classrooms.
- **Administrators:** To verify that the system effectively tracks and logs daily attendance data in compliance with institutional policies and departmental requirements.
- **Developers:**  To fully understand the functional and  non-functional requirements, database structure, and hardware integration protocols needed to build the core attendance platform.
- **Hardware Integrators:** To align the physical RFID reader configurations, scanning frequencies, and micro-controller logic with the software backend requirements.
- **System Architect:** To design a secure system architecture and data model that handles concurrent hardware-to-software data transmissions reliably.
- **Testers:** To design detailed test cases, hardware-software integration scenarios, and validation workflows to ensure accurate, real-time logging of attendance without data gaps.
- **Project Manager:**To manage the project's scope, monitor both hardware  installation and software development, and ensure the final product meets the  end user's interests.

## 1.3 Intended Use
The intended uses of the system:
- RFID-Based Attendance Management System  is designed to replace the traditional paper based or manual attendance methods with a fast, secure and reliable digital solution
- Students will mark their attendance by tapping their assigned RFID cards on an RFID reader during their scheduled attendance period. Then the system will verify the student's identity and automatically record the attendance along with date and time
- Teachers will use the RFID system to manage attendance, generate attendance reports, and create attendance sessions for extra classes.
- Admins will manage the system's settings, manage user accounts, maintain academic schedules and overall system operation
- RFID system is intended for use in classroom, lab so that it can provide secure access through authentication and maintain the attendance system more efficiently and accurately

## 1.4 Product Scope
The system will support the following functionalities:
- **Attendance Automation:** Automatically record attendance where RFID card is scaned.
  - Students can mark attendance only when the teacher opens the attendance session and.
  - Support full and fractional attendance.
  - Record attendance for extra classes.
  - Support multiple attendance sessions in a single day
  - Marks attendance status(Present/Absent/Late) with with date and time veryfing class schedule and time.
  - Attendance can not be marked present after specific time.
  - Instant attendance confirmation if RFID card gets swap.

- **User Management:** Manage users and their RFID credentials.
  - Add, update, and delete user profiles (students/employees).
  - Assign a unique RFID ID to each user.
  - Maintain department or class or session wise categorization.

- **Attendance Management and Real-Time Monitoring:**
  - Students can view their daily attendance records.
  - Students can view their attendance percentage.
  - Allow teachers to add comments to attendance records.
  - Students can request attendance updates within 24 hours.
  - View students present in an ongoing class.

- **Teacher Dashboard:**
  - View students absent for three consecutive days.
  - Customize attendance settings.
  - Create extra attendance slots.

- **Class Management:**
  - Support class shifting.
  - Handle odd-even student groups.
  - Support laboratory courses conducted across multiple days.

- **Notifications:** Provide a notification system for users.
  - Generate notifications for absent students.
  - Generate early warning notifications for at-risk students.
  - Generate instant notifications for invalid or unknown RFID cards.

- **Admin Control Panel:** Provide administrative control over the system.
  - Secure administrator login.
  - Role-based access control (Admin, Teacher, Staff, Student).
  - Configure system settings such as attendance timings, academic calender, attendance marks and holidays.

- **Data Storage & Security:** Ensure secure storage and protection of data.
  - Centralized database storage using  PostgreSQL.
  - Secure authentication and encrypted communication.
  - Database backup and recovery support.

## 1.5 Risk Definition
- **Signal Interference:** RFID frequency may get disrupted by nearby electronic devices. Thus causing the system to misread RFID cards.
- **Card Spoofing:** A student cloning another student's RFID card giving proxy attendance.
- **Power Outage:** As the system goes offline, attendance can't be recorded. Therefore manual attendance is required to persist the record which is time consuming.
- **Hardware Failure:** The RFID reader may fail to detect or read an RFID card. Thus preventing the student's attendance from being recorded.
- **Human Error:** If the administrator misconfigures the class schedule or course room mapping. This will lead to incorrect attendance record generation and need manual correction on that record.
- **Confusing UI/Communication:** Lack of clear communication between system and user might make it difficult for the students to use the system, e.g. not giving a clear signal to the user if the RFID card punch is detected and recorded.
- **User Authentication and Access Control:** Unauthorized access to the system may lead to tampering/deleting of the attendance records and academic fraud, making it challenging for the teachers to grade students properly based on the attendance records.
- **Scalability Issues:** As the department grows in size and the number of students increases, the system may struggle to scale up as per user needs.
- **Systen Support:** Inadequate support from the admins or delayed updates could affect the system’s performance and security, reducing the effectiveness of the automation.
- **Downtime and Data Loss:** If the system experiences frequent downtimes or crashes, it can disrupt academic activities and waste time, affecting both students and teachers and poor backup procedures could lead to loss of important academic data due to system failures or human error.

# 2. Overall Description

## 2.1 User Classes and Characteristics
### 2.1.1 System Administrator
**Characteristics**
- Authorized personals responsible for creating and managing the entire attendance management system.
- Has solid technical knowledge to operate, maintain and scale up the system.

**Roles**
- Monitors the whole system through automated logs and other tools maintaining fruitful operation of the system.
- If a descrepency happens between the users users of the system, admins come in to help with the information stored in the system log.
- Provides with regular updates and scales up the system as per user needs.
- Keeps backup of data and has access to update or permanently delete any data when needed.

### 2.1.2 Teacher
**Characteristics**
- Faculty member responsible for conducting classes.
- Uses the system to monitor and manage student attendance.

**Roles**
- Opens and closes attendance sessions for scheduled classes.
- Reviews attendance statistics and attendance percentages.
- Generates attendance reports for assigned courses.

### 2.1.3 Student
**Characteristics**
- Registered student enrolled in the Department.
- Assigned a unique RFID card for attendance.

**Roles**
- Marks attendance by scanning the RFID card.
- Views daily attendance records.
- Receives notifications regarding attendance status.

### 2.1.4 Staff
**Characteristics**
- Authorized staff responsible for managing the attendance system in a particular department/institution.
- Has basic technical knowledge to operate the system.

**Roles**
- Creates, updates, and removes user accounts.
- Registers RFID cards and assigns them to students and teachers.
- Manages departments, courses, classrooms, and academic sessions.

## 2.2 User Needs
This section of the SRS articulates the expectations of the end-users within the context of the RFID based Attendance System.
### 2.2.1 Teacher Needs
- Needs a quick , automated way to track attendance to save class time compared to manual roll calls.
- Needs real-time visibility into active attendance sessions and instant access to statistical trends(e.g. visual statistical analysis).
- Needs the ability to effortlessly generate and export accurate attendance reports for grading and compliance.
- Needs the authorization to Modify or Correct Attendance if needed and A comment or remarks sections for further consideration.

### 2.2.2 Student Needs
- Needs a seamless and quick verification process (simple card tap) to log attendance without a delay.
- Needs instant feedback (e.g. notification, email) upon scanning and a personal dashboard to keep track of daily records and total attendance percentages.
- Needs an easy, timely mechanism to request attendance updates or corrections in case of discrepancies.

### 2.2.3 Staff Needs
- Needs a user-friendly interface to manage user profiles, map academic schedules, and register new hardware credentials (RFID tags).
- Needs the authorization and capability to manually adjust records or schedules when human errors or system anomalies occur.

### 2.2.4 System Administrator Needs
- Needs an automated logging mechanism to track system activities ,also that can debug errors or discrepancies.
- Needs automated, secure backup and recovery mechanisms to prevent permanent data loss.
- Needs a system capable of handling expanding departmental data and increased concurrent user traffic without performance drops.

## 2.3 Operating Environment

### 2.3.1 Hardware Platform
The RFID Based Smart Attendance System will operate using these hardware components:
- **RFID Readers:** RC522 or equivalent 13.56 MHz High-Frequency (HF) RFID reader modules.
- **RFID Tags:** ISO 14443A standard Mifare 1K smart cards assigned to each registered student.
- **Server Machine:** A server computer or cloud-based server will be used to host the backend application and database.
- **Client Workstations:** Administrative desktops or laptops with a minimum of 4 GB RAM.
- **Mobile Devices:** Handsets with a minimum screen resolution of 360×640 pixels for responsive web viewing.

### 2.3.2 Operating System
The system is platform-independent for client access. Supported operating systems include:
- **Desktop Clients:** Microsoft Windows 10/11, macOS 12+, and Linux (Ubuntu 22.04 LTS or equivalent).
- **Mobile Clients:** Android 11+ and iOS 15+.
- **Server OS:** Ubuntu Linux 24.04 LTS or higher.

### 2.3.3 Software Components and Applications
The system utilizes and interacts with the following software stack:
- **Backend Application:** Python 3.11+ executing the FastAPI framework (v0.110+).
- **Database Client Driver:** Asyncpg (v0.29+) or SQLAlchemy (v2.0+) for asynchronous Python-to-PostgreSQL communication.
- **Client Web Browsers:** Google Chrome (v120+), Mozilla Firefox (v115+), Microsoft Edge (v120+), and Safari (v16+).

### 2.3.4 Database Compatibility
The storage layer adheres to the following environment rules:
- **Database Management System:** PostgreSQL version 14 or higher.
- **Data Integrity:** Transactional logging enabled with automated daily incremental backups stored on a detached volume.

## 2.4 Constraints
- **Signle RFID per user:** Each student is assigned a unique RFID card. If a student uses another student's RFID card to mark attendance, the system cannot detect it digitally. The teacher must identify such cases manually.
- **RFID Dependency:** Student attendance can be recorded only using valid RFID cards and RFID readers.
- **Internet availability:**A Stable internet connection is required for  the RFID reader to communicate with database.
- **Power supply:**RFID reader and server need a continuous proper power supply.
- **Attendance time restriction:**Attendance can only be marked during the scheduled attendance session. After the attendance period ends, only an administrator or teacher can modify the attendance record.
- **Security Requirements:** User authentication must be maintained to protect attendance records and personal information from unauthorized access.
- **Schedule Dependency:**The system depends on academic calendars, class schedules and classroom assignments. Incorrect information may result in inaccurate attendance records.

## 2.5 Assumptions
The Software Requirements Specification (SRS) is prepared with the assumption that the RFID Attendance Management System will be used by students, teachers, and administrators in a university environment. The following assumptions are considered during the design and development of the system.
- **User Participation**
It is assumed that all users will use the system according to their responsibilities and follow the normal attendance process.
- **RFID Card Availability**
Every student is expected to have a valid university RFID card that can be used to record attendance.
- **Device and Network Support**
The classrooms are assumed to have working RFID scanners and a stable internet connection whenever attendance is taken.
- **Basic User Knowledge**
The system assumes that users have basic familiarity with using university web applications and RFID-enabled ID cards.
- **Accurate University Data**
Student, teacher, course, and class information provided by the university is assumed to be correct and regularly updated.
- **Administrator Management**
It is expected that administrators will maintain the system, manage attendance records, and perform necessary updates when required.
- **Notification Service**
The email service is assumed to be available so that attendance confirmations can be sent to students without interruption.
- **Institutional Policies**
The system is designed with the expectation that it will be used in accordance with the university's attendance rules and academic policies.

# 3. Requirements

## 3.1 Functional Requirements

### 3.1.1 Creating Student Profiles and Assigning RFID Cards

As an Admin, I want to create a profile for each student and add their academic information.

I also want to assign an RFID card to the student, so they can be identified correctly and use the card to mark attendance.

#### Success

- The Admin can create a student profile by entering the student's name, roll, batch, session, department, and semester.

- One RFID card can be assigned to one student.

- After assigning the card, it is connected to the correct student profile.

- If a student receives a new RFID card, the Admin can replace the old card information.

- The Admin can also remove a card when it is lost, damaged, or no longer used.

- A confirmation message appears after the profile is created or the card is assigned successfully.

- The student can then use the assigned RFID card to record attendance.

#### Failure

- The profile is not created if important student information is missing.

- The same RFID card cannot be assigned to two different students.

- A student cannot have more than one active RFID card at the same time.

- If the RFID card number is invalid, the system shows an error message.

- Sometimes a card may not be updated or removed properly. In that case, the Admin is informed that the action was unsuccessful.

- Anyone without Admin permission is prevented from creating student profiles or assigning RFID cards.

### 3.1.2 Marking Attendance with an RFID Card

As a Student, I want to tap my RFID card on the reader,
so that my attendance is recorded automatically.

#### Success

- The reader detects the student's RFID card and matches it with the correct profile.

- A beep or indicator light confirms that the card has been read.

- Attendance is saved with the date, time, course, and class slot.

- Only one attendance record is created for the same class.

#### Failure

- An invalid or unregistered RFID card is rejected.

- The card is detected, but the attendance is not saved.

- Incorrect student, course, date, or time information is recorded.

- Multiple taps create duplicate attendance records.

### 3.1.3 Generate Reports

As an Admin or Teacher, I want to create an attendance report by selecting the department, batch, section, course, student, and date range, so that I can check student attendance whenever necessary.

#### Success

- The Admin or Teacher can select the department, batch, section, course, student, and date range before generating the report.

- The report is generated using the latest attendance information stored in the system.

- The report includes the student's ID, name, total number of classes, present days, absent days, late attendance, fractional attendance, and attendance percentage.

- Students whose attendance is below the required percentage are clearly marked, allowing the Teacher or Admin to identify them easily.

- When an attendance record is corrected, the updated information is also displayed in the report.

- If fractional attendance is provided, it is included in the final attendance percentage calculation.

- Only Teachers and Admins are permitted to access and generate attendance reports.

#### Failure

- If no attendance record is available for the selected date range, the system displays the following message:*"No attendance data available."*

- If the user leaves any required field empty, the system asks the user to complete the missing field.

- Students or other unauthorized users are not allowed to access the attendance report.

- If the attendance information cannot be loaded, the system displays an appropriate error message.

- If the selected end date is earlier than the start date, the system asks the user to select a valid date range.

### 3.1.4 Export Attendance Report

As an Admin or Teacher, I want to export an attendance report in PDF or Excel format, so that I can submit it to the department, share it with the authority, or keep it as an official record.

#### Success

- The Admin or Teacher can export the attendance report in either PDF or Excel format.

- The exported file contains the same information displayed in the filtered attendance report.

- The exported report includes the institution name, department name, course title, teacher name, section, report generation date, and the name of the person who created the report.

- The system automatically creates a suitable file name using information such as the course name and selected date range.

- Only authorized Teachers and Admins are allowed to export attendance reports.

- After the file is generated successfully, the system displays a confirmation message.

#### Failure

- If the report contains a large number of student records, the system must export all records without losing or skipping any information.

- If the export process fails, the system displays an error message and provides an option to try again.

- If any attendance information is missing, the exported report displays *"Incomplete"* instead of leaving the field empty.

- Students or other unauthorized users are not allowed to export attendance reports.

- If no attendance data is available, the system informs the user before starting the export process.

### 3.1.5 Attendance Confirmation Notification

As a Student, I want to receive a notification after punching my RFID card, so that I can know whether my attendance has been recorded successfully.

#### Success

- A notification is sent to the student after the RFID card is punched successfully.

- The notification shows the course name, class time, date, punch time, and attendance status.

- The student can view the attendance notification from the student dashboard.

- Only one attendance notification is sent for each class.

- If the same RFID card is punched multiple times, only the first valid punch is counted.

- If the RFID device is offline during the punch, the notification appears after the attendance data is synchronized with the system.

#### Failure

- If the student punches the RFID card but the attendance is not saved, the system shows that the attendance recording was unsuccessful.

- If the attendance is recorded but the notification is not delivered, the student may not know whether the attendance was confirmed.

- If the notification contains an incorrect course name, date, time, punch time, or attendance status, the information must be corrected.

- The system must not send repeated notifications for the same class.

- Multiple card punches must not create duplicate attendance records.

- If the RFID device loses its connection, the attendance must be updated after the device reconnects and synchronizes the stored data.

### 3.1.6 Manual Correction Request Notification

As a Student, I want to receive updates about my attendance correction request, so that I can know whether the Teacher or Admin has approved or rejected it.

#### Success

- After the student submits an attendance correction request, the system displays a confirmation message showing that the request was submitted successfully.

- The Teacher or Admin receives a notification when a new correction request is submitted.

- After the request is reviewed, the student receives a notification about the final decision.

- If the request is approved, the attendance record is updated automatically.

- If the request is rejected, the notification includes the Teacher's or Admin's comment explaining the reason.

- Until the request is reviewed, its status is displayed as *"Pending."*

#### Failure

- If the correction request is not saved, the system displays an error message and asks the student to submit it again.

- If the request is submitted but the Teacher or Admin does not receive a notification, the request must still remain visible in the pending request list.

- If the Teacher or Admin approves or rejects the request but the student does not receive an update, the latest request status must remain visible on the student's dashboard.

- If an approved request does not update the attendance record, the system displays an error and keeps the request available for review.

- The system does not allow the student to submit more than one active correction request for the same class.

- A rejected request cannot be completed without a comment from the Teacher or Admin.

### 3.1.7 Email Notification for Attendance Updates

As a Student, I want to receive important attendance updates through email, so that I can keep a copy of my attendance information outside the system.

#### Success

- The student receives an email for important attendance updates, such as being marked absent, having low attendance, or receiving a decision on an attendance correction request.

- The email includes the student's name, course name, date, attendance status, and any necessary instructions.

- The same attendance update is also available on the student's dashboard.

- The system sends only one email for each attendance event or update.

- When a correction request is approved or rejected, the student receives the final decision through email.

- If an email cannot be delivered, the notification remains available on the student's dashboard.

#### Failure

- If an important attendance update occurs but the email is not sent, the update must still appear on the student's dashboard.

- The system must not send an email containing an incorrect course name, date, attendance status, or student information.

- The system must prevent duplicate emails from being sent for the same attendance update.

- If email delivery fails, the corresponding dashboard notification must not be removed or missed.

- If the student's email address is not verified, the system displays a warning and asks the student to verify it before receiving email notifications.

### 3.1.8 Teacher Alert for Irregular Students

As a Teacher, I want to receive alerts about students who are frequently absent or have low attendance, so that I can review their attendance and take the necessary academic action.

#### Success

- The system identifies students who have repeated absences or attendance below the required percentage.

- The Teacher receives alerts based on the selected course and section.

- Each alert displays the student's name, ID, total number of absences, attendance percentage, and last attendance date.

- The Teacher can filter the alerts by course, section, date, or attendance percentage.

- The Teacher can open the student's complete attendance history directly from the alert.

- Approved leave and corrected attendance records are considered before a student is marked as irregular.

#### Failure

- If a student's attendance falls below the required percentage but no alert is generated, the system fails to notify the Teacher about the attendance shortage.

- The alert must not display incorrect absence counts, attendance percentages, or student information.

- A student with approved leave or corrected attendance must not be incorrectly marked as irregular.

- The system must highlight repeated absences when a student misses several consecutive classes.

- If the student's attendance history cannot be opened from the alert, the system displays an error message and provides another option to view the record.

### 3.1.9 Report Generation and Export Notification

As an Admin or Teacher, I want to receive a notification when a report is ready, so that I can download, print, or share it without confusion.

#### Success

- The system displays a notification after the report is generated or exported successfully.

- The notification shows the report type, selected filters, date range, and report creation time.

- The Admin or Teacher can open or download the report directly from the notification.

- Generated reports are saved in the system so that authorized users can view or download them again later.

- If the report contains a large amount of data, the system notifies the user only after the complete file is ready.

#### Failure

- If the report is created but no notification is received, the report must still remain available in the saved reports section.

- If report generation fails, the system displays an error message explaining the reason and provides an option to try again.

- If the report's view or download option does not work, the system displays an error and allows the user to retry.

- If an export fails, the system must not save or provide a damaged or incomplete file.

- Students and other unauthorized users are not allowed to generate, view, or download attendance reports.

### 3.1.10 Low Attendance Alert

As a Student, I want to get an alert when my attendance becomes too low, so that I can attend the next classes regularly and avoid an attendance shortage.

#### Success

- The system updates the attendance percentage after every class.

- When the percentage goes below the required level, the student receives an alert.

- The alert shows the course name, current percentage, required percentage, and the shortage.

- Students can see the warning from their dashboard.

- The system also shows how many upcoming classes the student may need to attend to improve the percentage.

- For each course, the correct attendance limit and fractional attendance value are used in the calculation.

#### Failure

- The attendance becomes low, but the student does not receive any alert.

- The alert shows the wrong attendance percentage or shortage amount.

- The system uses the wrong attendance limit for a course.

- Fractional attendance is not included correctly in the calculation.

- The warning remains visible even after the attendance goes above the required percentage.

### 3.1.11 User (Student, Teacher & Admin) Profile Management

As a student,

I want to view and update my personal profile, so that my information remains accurate.
#### Success

- Student can view their profile.
- Student can update their personal information (e.g email or phone number).
- Student can not modify their RFID number or assigned role.
- Changes are saved successfully after updating.

#### Failure

- The system displays an error if the email address is in an invalid format.

- If the database connection fails, the profile is not updated and an error message is displayed.

- Students cannot update another student's profile.

- If the session expires while updating the profile, the user must log in again.

As a teacher,

I want to view and update my profile, so that my contact information is always up to date.
#### Success
- Teacher can view their profile.
- Teacher can update permitted personal information.
- Teacher cannot modify their RFID number or role.
- Changes are saved successfully.

#### Failure
- Required fields cannot be left blank.

- Teachers cannot edit another teacher's or student's profile.

- If the update fails due to a server or database error, no changes are saved.
- If the login session expires, the teacher is redirected to the login page.

As an admins,

I want to manage the profiles of students, teachers, and admins
#### Success
- Admin can add, edit, and delete user profiles.

- Admin can assign RFID cards to users.

- Admin can assign or update user roles.

- Duplicate RFID assignments are not allowed.

#### Failure
- The system prevents assigning the same RFID card to multiple users and creating duplicate user accounts using the same email or ID.

- An administrator cannot delete their own account while logged in.

- The system displays an error if an RFID card is not recognized or is already assigned.

- If the database connection fails, no changes are saved and an error message is displayed.

- Only authorized administrators can manage user profiles.

### 3.1.12 Role-Based Dashboard Access
As a user (Student, Teacher, or Admin),
I want to access a dashboard based on my assigned role, so that I can use only the features and information relevant to my responsibilities.

#### Success
- Users can log in using valid information.
- The system authenticates the user before granting access.
- The system identifies the user's assigned role after successful login.
- Students are redirected to the Student Dashboard.
- Teachers are redirected to the Teacher Dashboard.
- Administrators are redirected to the Administrator Dashboard.
- Each dashboard displays only the features and information permitted for that role.
- Users cannot access dashboards or functions assigned to other roles.
- The system displays an "Access Denied" message if a user attempts to access an unauthorized feature.

#### Failure
- The system displays an error message if the user enters an invalid username or password.
- If a user account is inactive or disabled, access to the dashboard is denied. the system redirects the user to the login page.
- If the user's role is missing or invalid, the system redirects the user to an error page and prevents login.
- If the database or authentication server is unavailable during login, the system displays an appropriate error message and does not grant access.

### 3.1.13 Comment / Remark Management
As a Teacher, I want to add custom comments or remarks to a student's daily attendance record,
 so that I can document specific reasons for anomalies (e.g., medical appointments, competitions, or machine failures).

#### Success
- The teacher can validate specific reasons (e.g., "Left early for medical appointment", "Left for competition", "RFID machine failure") before submitting.
- The system provides a text input field (up to 250 characters) next to each student's attendance status on the attendance marking dashboard.
- The system successfully saves the remark along with the timestamp and the teacher's ID when the attendance is submitted.
- An indicator icon appears next to the student's name in the attendance log to signify that a remark is attached.

#### Failure
- If the teacher types a remark exceeding 250 characters, the system blocks further typing, highlights the text box in red, and displays an error message: "Remark cannot exceed 250 characters."
- If the connection drops while saving the remark, the system does not discard the text, displays a retry prompt: "Failed to save remark due to a network error. Please try again", and allows the user to re-submit.

### 3.1.14 Managing Remarks (Edit / Delete)
As a Teacher, I want to edit or delete the remarks I previously submitted,
 so that I can correct typos or update information if a student's situation changes.

#### Success
- The teacher can see an "Edit" and "Delete" button next to any previously saved remark in the history view.
- Editing a remark updates the text immediately in the database upon clicking "Save", and appends an "(Edited)" tag next to it.
- Deleting a remark prompts a confirmation dialog ("Are you sure you want to delete this remark?") before permanently removing it.

#### Failure
- If a teacher attempts to edit a remark belonging to a class session they are not assigned to, the system denies the request and displays an error message: "Access Denied: You do not have permission to modify this record."

### 3.1.15 Providing Justification for Correction Requests
As a Student, I want to attach an explanatory comment when submitting a manual attendance correction request,
so that I can provide the teacher with the necessary justification to approve my request.

#### Success
- When initiating a "Manual Attendance Correction Request", a mandatory text field labeled "Reason for Request" must be filled out by the student.
- The request cannot be submitted to the teacher if this remark field is left completely blank or contains only whitespace.
- The student can submit necessary documents or images as proof.

#### Failure
- If the student clicks "Submit Request" without filling in the remark field, the system prevents submission, focuses on the empty text box/image drop box, and displays a warning: "Please provide a reason or remark to justify your correction request."

### 3.1.16 Viewing Teacher Feedback
As a Student, I want to view the comments or remarks left by my teacher on my attendance history,
so that I can understand the context behind any flagged or modified attendance statuses.

#### Success
- On the student's Attendance History panel, any date containing a teacher remark displays a clickable "Comment" icon.
- Clicking the icon opens a clean, read-only tooltip or modal displaying the full text of the teacher's remark and the date it was posted.

#### Failure
- If a student clicks on a day that does not have a remark due to a system rendering glitch, the modal fails gracefully by closing automatically or displaying: "No remarks available for this date" instead of breaking the UI page layout.

## 3.2 Non-Functional Requirements

### 3.2.1 Performance Requirements

- **Response Time:** The system shall record attendance within 1 second after a successful RFID scan under normal operating conditions.

- **Web Page Loading Time:** Web pages shall load within 2–3 seconds on a stable network connection.

- **Scalability:** The system shall support at least 200 concurrent users during peak periods and allow the integration of additional RFID devices without noticeable performance degradation.

- **RFID Processing Efficiency:** The system shall handle rapid consecutive RFID scans without delays or data loss, ensuring smooth operation during peak attendance periods, such as class start times.

- **Database Performance:** The database shall efficiently handle large volumes of attendance records and support fast retrieval for reporting and analytics.

### 3.2.2 Safety Requirements

- **Data Protection:** The system shall safeguard attendance data by preventing unauthorized access and ensuring that data is not lost or corrupted during failures.

- **Transaction Integrity:** In the event of power or network interruptions, the system shall ensure that attendance transactions are either fully completed or not recorded at all, maintaining data consistency.

- **Backup and Recovery:** The system shall perform regular automated backups and provide mechanisms for quick data recovery in case of system failure.

- **Hardware Safety:** RFID devices and related hardware shall be installed and maintained properly to prevent physical damage and ensure safe operation.

### 3.2.3 Security Requirements

- **User Authentication:** Access to system features shall be restricted to authorized users based on their roles through secure authentication mechanisms.

- **Data Encryption:** Sensitive information, including login credentials and attendance data, shall be protected using secure password hashing and encrypted communication protocols, such as HTTPS with TLS 1.2 or higher.

- **Access Control:** Role-based access control shall be implemented to ensure that only authorized personnel can modify attendance records or system configurations.

- **RFID Security:** Measures shall be implemented to minimize the unauthorized use or duplication of RFID cards.

### 3.2.4 Software Quality Attributes

- **Usability:** The system shall provide a clear and user-friendly interface that minimizes user effort and provides immediate feedback for user actions.

- **Reliability:** The system shall achieve at least 99% uptime during operational hours and prevent duplicate attendance entries from repeated RFID scans.

- **Maintainability:** The system shall be designed using a modular architecture to allow easy updates, bug fixes, and feature enhancements.

- **Portability:** The system shall be compatible with multiple devices and browsers, ensuring accessibility across different platforms.

### 3.2.5 Business Rules

- **Attendance Eligibility:** Only registered users with assigned RFID cards shall be able to record attendance. Each RFID card shall be uniquely associated with a single user, and attendance records shall not be altered without proper authorization.

- **Attendance Time Window:** Attendance shall only be recorded within a predefined time window for each class session.

- **Duplicate Scan Handling:** Multiple scans of the same RFID card within a short period shall be treated as a single attendance entry.

- **Administrative Control:** Only authorized administrators shall be able to modify or delete attendance records, and all such actions shall be logged for auditing purposes.
