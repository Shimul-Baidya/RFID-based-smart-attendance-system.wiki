# Welcome to the RFID-based-smart-attendance-system wiki!

## 1. Team Name: Team_Zero_Six
Batch 51, Department of Computer Science & Engineering, Jahangirnagar University, Bangladesh

## Team Members:
1. Md. Ahad Siddiki (MAS) - 371
2. Shimul Baidya (SB) - 359
3. Arpita Roy (AR) - 406
4. Zakia Binta Syeed (ZBS) - 402
5. Jemima Rahman Appi (JRA) - 389
6. Joyoshree Saha (JS) - 388

## 2. Overview of the Project:
The RFID based smart attendance system aims to mitigate a critical inconvenience in regular educational institution's day-to-day operations. The legacy attendance taking system of most schools, colleges and other institution is to call the name/roll of the students one at a time and manually record attendance. This process has to be done repeatitively in every class, which takes about 5-7 minutes which is 10-14% of a standard 50 minutes class time.

Our RFID based attendance system provides a way for the students to punch their student id card in an RFID scanner machine which will be installed in the entrance of the class, and their attendance will be recorded automatically. This will save a lot of time and make space for effective teaching for the teacher. And we are also in the process of devising a system to import attendance from the previous class in the day and manually correct only the ones applicable, thus not requiring to repeat the process in every single class, saving even more time.

This is a cost effective, easy solution for modern educational institution, as RFID card and reader both are available in affordable prices.

## 3. Project flow and screen flow

### Authentication flow

![Authentication flow](Images/shimul/auth_flow.png) 

### RBAC flow

![RBAC flow](project_flow.jpeg)

### System log flow

![System log flow](Images/shimul/system_log_flow.png)

### RFID assign flow
![RFID assign flow](Images/ahad/flow_assignRFID.png)

## 4. User Interface

### Login

#### Logic Screen
![login UI](Images/shimul/login_screen.png)

#### Login Failed
![login failed](Images/shimul/login_failed.png)

#### Forgot Password
![forgot password](Images/shimul/forgot_pass.png)

### Notification User Interface

This section shows the notification user interface designed for the RFID-based smart attendance system.

![Notification User Interface](Images/Notification_UI.jpeg)

### Attendance Closed User Interface

This section shows the attendance closed user interface of the RFID-based smart attendance system. 

![Attendance Closed User Interface](Images/Attendance_Closed_UI.jpeg)

### Manual Attendance Correction And Comments

![Correction and Comments](UI_Attendance_Correction_And_Comments.jpeg)

### Attendnce Analytics

![Analytics](attendance_analytics.jpeg)

### Attendnce History

![History](attendance_history.jpeg)

### System Log (for Super Admin and Teachers)

#### System log dashboard
![system log dashboard](Images/shimul/system_log_dashboard.png)

#### System log example
![system log example](Images/shimul/system_log.png)

### RFID Management (Super Admin)

#### Creat Student Profile
![Creat Student Profile](Images/ahad/studentProfile.png)

#### Assign RFID
![Assign RFID](Images/ahad/assignRFID.png)

## 5. Usage

The RFID Attendance Management System helps teachers and students complete attendance faster and more accurately.

At the start of class, the teacher creates an attendance session and sets a time limit. Students tap their university RFID cards on the classroom scanner, and the system records their attendance automatically. After a successful scan, students receive a confirmation email.

If a student cannot scan their card due to being late, forgetting the card, or facing a technical problem, they can submit a request through the comment section. The teacher can review the request and update the record if needed.

Students can check their attendance history, percentage, and notifications. Teachers can manage attendance, review requests, edit records, and generate reports. Administrators manage users, system data, old records, and overall reports.

Overall, the system reduces manual work, prevents attendance errors, and makes the attendance process more transparent.

## 6. Assets Required

### Visual Assets (Images & Icons)

1. University/System Logo
2. Student, Teacher, and Admin Icons
3. Default User Avatar
4. RFID Reader Image
5. RFID Student ID Card Image
6. RFID Card Scan Animation
7. Present, Absent, Late, and Excused Status Icons
8. Dashboard, Reports, Notifications, Settings, and Search Icons
9. Success, Warning, and Error Icons
10. User profile icon
11. Login button icon
12. Password visibility icon
13. Log table icon

### Audio Assets

1. Success beep (successful RFID scan)
2. Error beep (invalid or duplicate scan)
3. Notification sound (manual attendance correction request)