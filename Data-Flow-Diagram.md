# Level 0 Data Flow Diagram

The Level 0 Data Flow Diagram (DFD) illustrates the overall data flow between the RFID-Based Smart Attendance System and its external entities.

<img width="1560" height="1408" alt="dfd_level_0" src="https://github.com/user-attachments/assets/22406139-b169-4c7c-8d16-38430ca90c8a" />

## Overview

- Represents the entire RFID-Based Smart Attendance System as one single process (0.0)
- Shows the system's boundary and all external entities it interacts with
- No internal sub-processes are shown that comes in Level 1

## External Entities & Their Data Flows

- **RFID Reader Device**
  - Sends → Card UID, ID
  - Receives ← Scan Response, OLED Message

- **Academic Admin & Calendar**
  - Sends → Calendar Data, Holiday Lists

- **Teacher**
  - Sends → Class Set up, Manual Edits

- **Student**
  - Sends → Credentials, Correction Requests, Leave Applications, Profile Edits

- **Administrator**
  - Sends → User CRUD, Audit Logs, Backup Status

- **External Gateways (Email/SMS/Storage)**
  - Receives ← Outbound Alerts, DB Backups
  - Sends → Delivery Status, Acknowledgment

# Level 2 Data Flow Diagram

## Level 2 Data Flow Diagram (Process 4.0 -Record and Validate Attendance)
<img width="1200" height="1497" alt="Level2_DFD-Process_4 0By_JS" src="https://github.com/user-attachments/assets/b31fdc26-8071-4a22-897b-082e92e795a0" />




## Level 2 DFD Explanation (Process 4.0 -Record and Validate Attendance)

**Process 4.0: Record and Validate Attendance** has been divided into six smaller subprocesses.

### 4.1 Receive RFID Scan

* The RFID reader captures the unique RFID card number when a user taps the card.
* The UID is forwarded to the attendance system.

### 4.2 Identify User

* The system searches the **User Database** using the RFID UID.
* **If found:** The corresponding student or teacher information is retrieved.
* **If not found:** The attendance request is rejected.

### 4.3 Validate Schedule and Eligibility

The system checks whether:
* The user is active.
* The current time matches the scheduled class.
* The user is allowed to mark attendance for that class.

> **Note:** If validation fails, attendance is rejected.

### 4.4 Check Duplicate Attendance

* Before recording attendance, the system verifies whether attendance has already been recorded for the same user during the current class session.
* **If duplicate exists:** The request is rejected.
* **If no duplicate:** Processing continues.

### 4.5 Save Attendance

If all validation steps succeed, the system stores the attendance record in the **Attendance Database**, including:
* **UserID**
* **CourseID**
* **Date**
* **Time**
* **Attendance Status**


The system then sends a success confirmation.
