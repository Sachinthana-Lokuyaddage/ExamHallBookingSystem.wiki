
# User Guide Exam Hall Booking System

## I. Introduction

Welcome to the Exam Hall Booking System User Guide! This comprehensive resource is crafted to help you understand and utilize the system's functionalities, ensuring a seamless and efficient experience for booking and managing exam halls. Whether you're a new user or a seasoned professional, this guide provides all the essential information you need in a clear and concise manner.

Dive in and follow the guidelines to make the most out of our Exam Hall Booking System. Enjoy the simplicity and efficiency!

## II. Home page features.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/462fae54-9a64-4173-b10d-d4877b0e4cfa)
From this home page navbar section, you can navigate directly to both **User** and **Admin** pages, and you can also view booking details within the **Calendar**.

Here is the calendar. **Green** indicates **drawing hall bookings**, and **light blue** indicates **computer department hall bookings**

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/04f6d730-c39a-427b-b40a-e0e94d405b3b)

First of all, you need to log in to your account. If you can't log in, you need to create an account.

## III. Login 

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/ec00320b-92d5-4b11-b7c7-33c466011877)

Here, you need to enter the correct email and password that you provided earlier.
If not, the system will display an alert.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/76a1e47f-c875-46de-8b4a-11e28652d8ef)

## IV.	Create Account

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/b75e54bb-cb4f-45a6-b83a-1a641bd35cac)

From here, you need to add the correct details. We’ve implemented form validations to ensure user input is accurate and correctly formatted before submission. 

Common checks include:

•	**Name is Required**: Ensures the name field is not empty.

•	**Invalid Email Address**: Verifies that the email follows a valid format.

•	**Invalid Mobile Number**: Ensures the mobile number is valid in length and format.



•	**Password Requirements:** 

Checks that the password meets the following criteria: 

	it should include at least one uppercase letter

	it should at least 8 characters long

	it should contain at least one special character


![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/c9201899-dfb3-4ecd-86fa-0419c87c0b9b)

If not, the system will reject navigation to the relevant page and display an alert.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/4ef89537-2f35-4157-9f2c-cc8703dca4b3)

## V.	User Page

Next, you need to select the type of exam hall you're going to book.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/5f0d33dc-55bc-4d98-afd5-1f2120398b5b)

If you select the **Computer Department Exam Hall**, it will display as shown below:

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/b329c297-a7fb-46d9-9411-dda3addb7a8e)

Here, the user means the lecturers. They can book the **midterm exams** and related assignments and quizzes only.
And the **administration staff** can book only **end exams**.

If you need to add bookings for mid-exam, assignment, or quiz, it will be shown as below:

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/3ec5a2aa-a5c5-40f3-8c4f-a916fca556c9)

After filling out the booking form, click "Send Request." The administrator (AR admin), after looking at the request, will send a confirmation email to the relevant lecturer who made the booking.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/49e1eb64-e000-4e8c-8c81-fff0cf48617f)

When you click the button for End Exam Booking, the **administration staf**f will need to login to their provided account, as shown below:

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/a279e02a-207d-4325-a15d-2ba3339e1f30)

Then staff can book the exam hall for End Semester exams.

![WhatsApp Image 2024-06-17 at 10 45 15](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/312dee42-d5b9-4709-b9c9-b085365d887e)

![WhatsApp Image 2024-06-17 at 10 53 49](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/81a57ea1-c8b7-428f-9c5e-99aec7a03d55)

Here, when you click the "Request" button, from the admin page, AR admins can see their request. They will then verify the availability of the day for the booking and send a confirmation email accordingly.

## Filter Section

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/81efeabe-1743-419b-8634-10b2f8552658)

When you come to any user page, you will see a side panel filter section.

From here, you can filter the entire data using each filter section. For example, you can view:

•	All booking requests

•	Accepted bookings

•	Rejected bookings


You can also categorize each request by:

•	Period (month/week)

•	Specified date

•	Specified start time

•	Exam type

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/a24f9c87-39ea-4f5b-8880-065e590a2dd4)

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/22ab0648-a3a2-4781-a46b-624059eae38d)

Here, you can also look at the calendar and return to the Hall Selection page from the navigation panel.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/c892b577-9db6-4672-852f-f50cf0e4b916)

When finishing the user booking, you can also sign out using the button on the right side of the top navbar section.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/ba67ed85-dafa-4da8-9089-f69b0ad668df)

If you click the back button, you can navigate back to this page and select another option

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/a6aa2564-1ae1-43a2-a9db-9ac4331a47b9)

So, if you select the drawing hall exam booking, the interface and all of the operations will be similar to the above user interface.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/fd950af0-62d0-4f45-81e1-d31a4afd154c)

## VI.	Admin page

To login as a admin staff you can’t provide any personal email. You’ll have to use the email given to you to use as an administration staff. The computer department exam hall is controlled under AR and the drawing hall is controlled under mechanical department administrative.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/3ad3892c-1780-43bc-a574-70c2e0e4dffc)

After the login as an AR Staff you will be able to see the following interface for Computer Department Exam hall booking.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/57eb2a97-01d2-4900-a34e-9603ce13d078)

From here, you can filter the entire data using each filter section. For example, you can view:


•	All booking requests

•	Accepted bookings

•	Rejected bookings


You can also categorize each request by:


•	Period (month/week)

•	Specified date

•	Specified start time

•	Exam type


![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/d62642e2-79b2-4b3b-bd1a-4c0eafc2a991)

You can get the accepted exams from selecting the accepted filter. We will use these filters and the bookings in calendar to avoid the conflicts between exams in two subjects.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/b9e07ad6-81e4-426c-93b1-e8732dab0c3e)

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/e7e5b49d-4ff8-46b5-825e-22c5570ba8a6)

When admin accept a request from a user, admin can do it by clicking on the edit button. After checking the details click on confirm button.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/3563103d-232a-4023-ae92-1631a6617e74)

Then a confirmation email will be sent to the user including the following structure.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/20276c5a-9c3a-4197-9808-b558cf90c202)

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/0cbfdbf6-c0d8-449c-bd4a-57e3fab5c30e)

The accepted requests will appear in following interface.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/777017c7-4df6-42de-be96-7c6efe59358e)


To reject a request, you can click on delete button and a message box will appear asking to confirm it. Then you can reject the appointment by clicking yes. 

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/9078130e-2dc4-4ed8-af2b-921b4f5cb396)


When admin adding an end exam you can do it by clicking on add booking to add a new booking. The required details for the examination should be included.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/088b60c9-4baf-47c9-a1c0-8d40403a91b5)

After the login as a Mechanical Department administration Staff you will be able to see the following interface Drawing hall. The interface and all of the operations will be similar to the above interface.

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/016b88b7-2e7c-4404-8ab1-6491f5da4632)

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/d000badd-2cdf-4924-8336-fc855b076bf8)










