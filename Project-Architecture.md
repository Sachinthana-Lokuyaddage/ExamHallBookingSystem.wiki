# Project Architecture

We used Four layered Architecture to build our Exam Hall Booking System Project.
Those layers are , 

1.	Presentation layer
2.	Data Access Layer
3.	Services Layer
4.	Testing Layer

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/292e21d7-be9d-4053-b0bd-194542f50456)

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/14a90331-a26b-43dd-a24c-3a6f1269b5cc)

Lets move to one by one 

### 1 . ExamHallBooking.DataAccess

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/6fcf315f-7113-4482-9632-19a2b4d6a146)

**Description:**

 The DataAccess layer is responsible for interacting with the database. It contains the repositories and data context classes necessary for data persistence and retrieval. This layer abstracts the underlying database interactions and provides a clean API for data operations, ensuring that the rest of the application does not need to directly deal with database specifics.

**Key Responsibilities:**

•	Define the data context (e.g., using Entity Framework).
•	Implement repository patterns to manage data operations (CRUD operations).
•	Handle database migrations and schema changes.

### 2. ExamHallBooking.Presentation

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/e5bf2e9c-87d9-4175-9ebd-d3bf7e6ea7a7)

**Description:** 

The Presentation layer is responsible for the user interface (UI) of the application. This layer could be implemented using ASP.NET MVC, Razor Pages, Blazor, or any other UI framework. It handles user input and presents data to the user, often calling upon services in the Service layer to retrieve or manipulate data.

**Key Responsibilities:**

•	Define controllers, views, and view models.
•	Handle user input and interactions.
•	Render data and present it to the user.
•	Communicate with the Service layer to perform actions and fetch data.

### 3. ExamHallBooking.Service

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/5faa1e29-b0a0-42d3-85af-7a70be7057b6)

**Description:**

 The Service layer contains the business logic of the application. It orchestrates data operations by calling the DataAccess layer and applies business rules before returning data to the Presentation layer. This separation ensures that business logic is not mixed with presentation or data access code, promoting a cleaner and more maintainable architecture.

**Key Responsibilities:**

•	Implement business logic and rules.
•	Coordinate data retrieval and manipulation through repositories in the DataAccess layer.
•	Provide services to the Presentation layer for use cases like booking exams, managing users, etc.

### 4 . ExamHallBooking.Test.xUnit

![image](https://github.com/CydexCode/ExamHallBookingSystem/assets/112784979/e6813746-7ff0-4801-9751-ef7e31e3094f)


**Description:**

 The Test.xUnit layer is dedicated to automated testing of the application using the xUnit framework. This project contains unit tests and integration tests to ensure the quality and correctness of the codebase. It helps in verifying that individual components work as expected and that the overall application behaves correctly when different parts are integrated.

**Key Responsibilities:**

•	Write and maintain unit tests for individual components (e.g., services, controllers).
•	Implement integration tests to verify the interaction between different layers.
•	Use mock objects and dependency injection to isolate components for testing.

### Overall Architecture

This layered architecture promotes separation of concerns, making the application easier to develop, test, and maintain. Each layer has a distinct responsibility:

•	DataAccess: Manages database operations and abstracts the database layer.
•	Presentation: Handles UI/UX and user interactions.
•	Service: Contains business logic and coordinates between Presentation and DataAccess layers.
•	Test.xUnit: Ensures the application is reliable and maintains code quality through automated testing.

