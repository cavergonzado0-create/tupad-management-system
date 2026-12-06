TUPAD MANAGEMENT SYSTEM
Barangay Ambago

PROJECT OVERVIEW
The TUPAD Management System is a browser-based application prototype designed to help organize TUPAD applicant, household, participation, and attendance records for Barangay Ambago. It provides a central interface for registering applicants, reviewing online registration requests, checking household participation, recording Daily Time Records (DTR), and preparing participant reports.

MAIN FEATURES
1. Login and user roles
   - Login for administrator and staff accounts.
   - Administrator-only user account management.
   - Logout and session handling.

2. Applicant management
   - Register, view, edit, and delete applicant records.
   - Store basic details such as name, birthdate, sex, address, and contact number.
   - Associate applicants with an existing or new household.
   - Search records by applicant name, household head, or address.
   - Check for duplicate applicants using name and birthdate.

3. Household and participation monitoring
   - Group applicants by household.
   - Check whether a household already has a TUPAD participant for the current year.
   - Enforce the system rule of one recorded participant per household per year.
   - View household participation history.

4. Online registration requests
   - Allow residents to submit an application through the public online registration page.
   - Generate a reference number for submitted requests.
   - Allow staff to approve or reject pending applications.
   - Check for duplicate applicants before approval.

5. Daily Time Record (DTR)
   - Record AM and PM time-in and time-out.
   - Calculate daily hours and monthly totals.
   - Add remarks, edit entries, or delete entries.
   - Print a participant's monthly DTR.

6. Reports
   - View participant records by year.
   - Display the total number of participants.
   - Print the participant report.

TECHNOLOGIES USED
- HTML: application page structure.
- CSS: layout, styling, responsive design, and print styling.
- JavaScript: application logic, navigation, validation, and record management.
- Browser localStorage: stores application records in the current browser.
- Browser sessionStorage: keeps the currently logged-in session.
- Google Fonts (Outfit): interface typography.

HOW TO RUN THE APPLICATION
1. Save the application code as an HTML file, for example: index.html.
2. Open the file using a modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
3. The login page should appear.
4. Use one of the sample accounts below to sign in.

SAMPLE LOGIN ACCOUNTS
Administrator
   Username: admin
   Password: admin123

Staff
   Username: staff
   Password: staff123

IMPORTANT DATA STORAGE INFORMATION
- This version uses the browser's localStorage. It does not require a server or database installation to run.
- Records are saved in the browser on the computer where the application is used.
- Data is not automatically shared with other computers, browsers, or users.
- Clearing browser site data or local storage may permanently remove saved records.
- Use the same browser and computer to access the same saved data.
- The sample login accounts are included for demonstration purposes.

SECURITY AND DEPLOYMENT NOTICE
This project version is a prototype for demonstration and academic use. It stores records in browser localStorage and includes sample credentials in the client-side code. It is not suitable for storing real residents' personal information or for production deployment without security improvements.

Before actual barangay use, the system should be upgraded with a secure backend and shared database, server-side authentication and role checks, password hashing, access controls, validation, backups, and appropriate privacy safeguards. Do not use the sample passwords for real accounts.

PROJECT LIMITATIONS
- Data is stored locally in one browser and is not synchronized across devices.
- There is no central online database in this version.
- The sample authentication is not production-grade security.
- Data recovery depends on preserving the browser's local storage.

PROJECT PURPOSE
The system aims to make TUPAD record management more organized by reducing reliance on manual record handling, making applicant information easier to search, helping staff monitor household participation, supporting attendance recording, and simplifying report preparation.

PROJECT TYPE
Individual academic software project.

END OF README
