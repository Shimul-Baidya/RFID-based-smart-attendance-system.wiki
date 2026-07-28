## Description

The **Model-View-Controller (MVC)** is a software architectural pattern that divides an application into three separate components: **Model**, **View**, and **Controller**. The main purpose of this pattern is to separate the application's data, user interface, and control logic so that each part has its own responsibility. This makes the code more organized and easier to understand.

The **Model** is responsible for handling the application's data and business logic. It manages the data, performs necessary processing, and communicates with the database whenever data needs to be stored, updated, or retrieved. The Model does not directly interact with the user interface.

The **View** is the part of the application that users can see and interact with. It displays information received from the Model and presents it in a user-friendly way. The View only focuses on showing data and does not contain business logic.

The **Controller** acts as a bridge between the Model and the View. It receives user requests from the View, processes those requests, communicates with the Model to perform the required operations, and then updates the View with the appropriate information.

By separating these responsibilities, the MVC pattern makes applications easier to develop, maintain, and update. Since each component has a specific role, changes in one part usually have little impact on the others, making the code more organized and manageable.


## Short Practical MVC Example

### Process Description
A student taps their RFID card on the RFID reader before entering the classroom. 

1. **User Interaction & Controller:** The RFID UID captured by the reader is sent to the `AttendanceController`.
2. **Business Logic & Model Processing:** The controller forwards the request to the `AttendanceModel`, which performs the following tasks:
   - Validates the RFID card.
   - Retrieves the student's information from the database.
   - Verifies the student's class schedule.
   - Checks for duplicate attendance records for the current session.
   - Saves the attendance record in the database if all validation steps pass.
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