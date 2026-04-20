1. Chosen Architectural Style
I have chosen the Layered Architecture (3-Tier Architecture) for the Online Course Management System.

2. Justification
The Layered Architecture is suitable for this system because it separates concerns into different layers, making the system easier to design, maintain, and scale.
Scalability: Each layer (presentation, business logic, data) can be scaled independently as the number of users increases.
Maintainability: Changes in one layer (e.g., UI) do not affect others, making updates easier.
Security: Sensitive operations (like authentication and grading) are handled in the business layer, improving control.
Usability: The presentation layer ensures a responsive and user-friendly interface.
Data Persistence: The data layer ensures reliable storage of courses, users, and grades.
This architecture is ideal for structured systems like course platforms where responsibilities are clearly divided.

3. High-Level Architecture Diagram

+------------------------+
|   Presentation Layer   |
| (Web / Mobile UI)      |
+-----------+------------+
            |
            v
+------------------------+
|   Application Layer    |
| (Business Logic)       |
| - Course Management    |
| - User Management      |
| - Assignment Handling  |
+-----------+------------+
            |
            v
+------------------------+
|     Data Layer         |
| (Database System)      |
| - Users               |
| - Courses             |
| - Assignments         |
| - Grades              |
+------------------------+

4. Major Components

1. Presentation Layer
Handles user interaction (students, instructors, admins)
Displays courses, assignments, grades
Communicates with the application layer via APIs
2. Application (Business Logic) Layer
Processes user requests
Handles:
Course registration
Assignment submission
Grading system
Enforces rules and logic
3. Data Access Layer
Connects application to the database
Performs CRUD operations (Create, Read, Update, Delete)
4. Database
Stores:
User data (students, instructors, admins)
Courses and materials
Assignments and grades

5. Key Architectural Design Decisions
1. Database Choice
Use a Relational Database (e.g., MySQL)
Reason: Structured data (users, courses, grades) fits well into tables
2. Authentication & Security
Use login system with encrypted passwords
Role-based access:
Students
Instructors
Admins
3. Communication Protocol
Use HTTP/HTTPS
RESTful APIs between frontend and backend
4. Scalability Strategy
Deploy layers separately
Use cloud services if needed
Add load balancing for many users
6. Design Patterns Used
1. MVC (Model-View-Controller)
Model → Data (Database)
View → UI
Controller → Handles requests
2. Singleton Pattern
Used for database connection
Ensures only one instance exists

10. High-Level Conceptual Diagram (Textual)

[ User (Student/Instructor/Admin) ]
                |
                v
        [ Frontend (Web/App UI) ]
                |
                v
        [ API Gateway / Backend Server ]
        |        |         |          |
        v        v         v          v
 [ Auth Service ] [ Course Service ] [ Payment Service ] [ Notification Service ]
        |
        v
     [ Database ]3. Factory Pattern
Used to create different user types (Student, Instructor, Admin)

11. Major Components / Layers
Frontend (Presentation Layer)
Handles user interaction (UI). Students can enroll, instructors upload content, admins manage the system.
Backend (Application Layer)
Processes requests, applies business logic, and connects frontend to services.
Authentication Service
Manages login, registration, and user roles (student, instructor, admin).
Database (Data Layer)
Stores user data, courses, enrollments, payments, and progress records.

12. Architectural Decisions
Use of Microservices Architecture
Each service (auth, course, payment) is independent → improves scalability and maintainability.
REST API Communication
Services communicate using HTTP/REST → simple, widely supported, and easy to test.
Relational Database (e.g., MySQL)
Ensures structured storage for users, courses, and transactions → supports consistency and relationships.

13. Trade-offs Analysis
Microservices Complexity
Harder to manage compared to monolithic systems.
Network Latency
Communication between services may slow performance.
Deployment Overhead
Requires more configuration and monitoring tools.

14. Mitigation Strategies
Use API Gateway to manage requests efficiently
Implement caching to reduce repeated database queries
Use containerization (Docker) for easier deployment

17. Design Pattern Identification
MVC (Model-View-Controller)
Used in frontend/backend separation
Model → Database
View → UI
Controller → Backend logic
Singleton Pattern
Used in database connection to ensure only one instance is active.

18. Pattern Justification
MVC improves code organization and scalability
Singleton prevents multiple database connections and saves resources




