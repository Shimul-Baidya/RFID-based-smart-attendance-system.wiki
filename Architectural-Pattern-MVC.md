## Short Practical MVC Example

### Process Description
A student taps their RFID card on the RFID reader before entering the classroom. 

1. **User Interaction & Controller:** The RFID UID captured by the reader is sent to the `AttendanceController`.
2. **Business Logic & Model Processing:** The controller forwards the request to the `AttendanceModel`, which performs the following tasks:
   * Validates the RFID card.
   * Retrieves the student's information from the database.
   * Verifies the student's class schedule.
   * Checks for duplicate attendance records for the current session.
   * Saves the attendance record in the database if all validation steps pass.
3. **Response & View:** Once processing completes, the `AttendanceView` displays either **"Attendance Recorded Successfully"** or an appropriate error message if any validation fails.

## Reason for Selecting MVC Architecture
- Provides a **clear separation** between data (**Model**), user interface (**View**), and application logic (**Controller**).
- Makes the system **easier to maintain** and update as new features are added.
- Allows **parallel development**, enabling different team members to work on the frontend, backend, and database independently.
- Improves **code reusability** and reduces project complexity.
- Simplifies **testing and debugging** by keeping components independent.
- Makes the system more **scalable and flexible** for future enhancements, such as new hardware or additional attendance features.
---

### MVC Component Breakdown

| Component | Role in Attendance Scan |
| :--- | :--- |
| **Model** (`AttendanceModel`) | Handles data retrieval, validation rules (RFID existence, schedule match, duplicate checks), and saving records to the database. |
| **View** (`AttendanceView`) | Presents feedback to the user (success confirmation or error warnings). |
| **Controller** (`AttendanceController`) | Receives the RFID input data and orchestrates the interaction between the Model and the View. |