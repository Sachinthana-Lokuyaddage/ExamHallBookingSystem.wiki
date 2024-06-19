# SYSTEM REQUIREMENTS

## FUNCTIONAL REQUIREMENTS

### [1] User Accounts:

**- Lecturer Accounts:**

Lecturers can create user accounts by providing personal information like name, email,
department affiliation, and setting a secure password.

**- Administrative Accounts:**

Authorized personnel, such as the Assistant Registrar and Mechanical Department’s HoD,
can register for admin accounts with their details and designated administrative roles.

### [2] User Authentication:

**- Lecturer Login:**

Lecturers can access the system by entering their registered email and password credentials.

**- Admin Login:**

Administrators can log in using their email and password to gain access to additional
administrative features.

### [3] User Profile Management:

** Profile Updates:**

All users, including lecturers and admins, can modify their personal information, such as
name, email, and password, as needed.

**- Role and Permission Management:**

Administrators have the ability to define and modify administrative roles, granting or
revoking specific permissions within the system.

### [4] Exam Hall Management:

**- Availability Checking:**

Lecturers can view the reservation calendar to check the availability of exam halls for
scheduling mid-term and quiz exams.

**- Booking Requests:**

Lecturers can requests to book available exam halls, providing details like date, time,
subject, batch and expected student count, while ensuring no conflicts with existing
bookings.

**- End-term Scheduling:**

Assistance registrar is responsible for managing and scheduling exam halls for end of-term
examinations based on the academic calendars. 

**- Reservation Modifications:**

Administrators have the authority to add, edit, confirm/accept requests, reject, or delete
exam hall reservations as needed.

### [5] Administrative User Management:

**- Adding Admins:**

Authorized administrators can grant administrative access by registering new admin
accounts following defined processes.

**- Admin Account Management:**

Administrators can view and manage a list of existing admin accounts, including the ability
to modify or revoke access when necessary.

### [6] Activity Logging:

**- Log Maintenance:**

The system maintains a comprehensive log of all administrative actions, such as hall
reservations, exam scheduling, and user account management.

**- Log Details:**

These activity logs should capture relevant information, including the user performing the
action, timestamps, and detailed descriptions of the activities.

### [7] Session Management:

**- User Sign-out:**

Users and administrators have the option to securely sign out of the system when they have
completed their tasks, terminating their active session.

**- Inactivity Timeout:**

As a security measure, user sessions will automatically expire after a predetermined period
of inactivity to prevent unauthorized access.

### [8] Access Control and Permissions:

**- Role-based Access:**

Different user roles (lecturers and administrators) have specific permissions within the
system, ensuring proper access control and segregation of duties.

**- Lecturer Permissions:**

Lecturers can access features related to viewing hall availability, booking exam halls, and
managing their own reservations.

**- Admin Permissions:**

Administrators have elevated privileges, granting them access to administrative functions
like managing hall reservations, exam scheduling, user accounts, and system configurations

### [9] Outlook mail notification and calendar update:

**- Lecturers:**

Get notified (approval, rejection, conflicts) with reason (if reject or conflict) via Outlook
mail. Update Outlook calendar for approved bookings

**- Admins (AR/ Mechanical HoD):**

Receive booking requests via Outlook mail for review (approve, reject with reason, inform
of conflicts).

## NON-FUNCTIONAL REQUIREMENTS

### 1. Performance:

- The system must process and respond to booking requests within a few seconds of submission.
- The Assistant Registrar (AR) is expected to confirm or reject a booking request within a
predetermined timeframe, typically within one business day.
- The system must efficiently prioritize booking requests based on their submission time to ensure
fairness and order.

### 2. Security:

- The system must ensure the confidentiality and integrity of booking request details during
transmission via email or internal memo.
- Security measures must be implemented to prevent unauthorized access to the booking request
communication channels.
- The system must authenticate and verify the identity of users submitting booking requests to
prevent unauthorized submissions.

### 3. Reliability:

- Mechanisms must be in place to ensure the reliability of email communication for booking
requests, including acknowledgment receipts.
- The system must have a contingency plan for cases where the AR's confirmation or rejection
email fails to reach the requester, such as automated follow-up notifications.
- Backup procedures must be established to ensure continuity of the booking process in case of
system downtime or communication failures.

### 4. Usability:

- The process of sending booking requests via email or internal memo must be user-friendly, with
clear and concise instructions.
- Measures must be taken to ensure the instructions for booking requests are easy to understand
and follow.
- Communication channels for booking requests must be accessible to users with varying levels
of technical proficiency, providing support as needed.

### 5. Scalability:

- The system must be able to accommodate an increasing volume of booking requests over time
without performance degradation.
- Measures must be in place to handle peak periods of booking requests, such as during exam
seasons, ensuring timely processing.
- The system must be scalable to support additional exam halls or departments if needed in the
future.

### 6. Compliance:

- The system must ensure compliance with institutional policies and procedures regarding
booking requests and communication.
- Measures must be implemented to adhere to data protection regulations when handling booking
request information.
- The system must facilitate auditing and monitoring to ensure compliance with established
procedures and regulations.

### 7. Maintainability:

- The booking process instructions provided to users must be easy to update and modify as
needed.
- Comprehensive documentation must be available to support the maintenance and
troubleshooting of the booking request system.
- There must be a mechanism to collect and incorporate user feedback to continuously improve
the booking process.
