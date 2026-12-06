# CampusConnect: University Event Management and Registration System

## 👩‍💻 Team Members

HUAIDAH DINA (2328508)

RAYAN RAYEES (2418021)

MUHAMMAD NABIL ZIHNI BIN OMAR SHUKRI (2518123)

PAVITHRA A/P KUMAR (2519360)


## 1.1 Introduction

Welcome to the CampusConnect repository! CampusConnect is a web-based University Event Management and Registration System developed to provide a centralized platform for managing university events and student participation. The system aims to simplify event management and make the process of discovering and registering for university activities more convenient through an organized and user-friendly online platform.

University students often receive information about campus events through different communication channels, making it difficult to keep track of upcoming activities, event schedules and registration deadlines. CampusConnect addresses this issue by providing a single platform where students can browse available events, view event details, search and filter events based on keywords, categories, dates and organizations, and register for their preferred activities.

The system is designed for two main types of users: students and administrators. Students can explore upcoming events, register for activities, view their registrations and cancel registrations when necessary. Meanwhile, administrators can manage event information, monitor student registrations, view event statistics and record participant attendance.

In addition, CampusConnect includes supporting functionalities such as form validation, success and error notifications, and automatic registration closure when an event reaches its maximum capacity or passes its registration deadline. These features help ensure a more organized and efficient registration process.

CampusConnect will be developed using the Laravel framework with the Model-View-Controller (MVC) architecture. It will also implement CRUD (Create, Read, Update and Delete) operations to support event management and database interactions.

## 1.2 PROBLEM DESCRIPTION

## 1.2.1 Background of the Problem
University students are frequently involved in various campus activities organized by university departments, student associations and other organizations. These activities include seminars, workshops, competitions, talks and other educational programmes. Students need access to accurate event information to decide which activities they want to participate in and to complete their registrations on time.

Currently, information about university events may be shared through different communication channels, such as WhatsApp groups, social media platforms, posters and announcements. Although these channels help distribute information, students may find it difficult to locate previous announcements, identify upcoming events and keep track of different registration deadlines.

From the administrators' perspective, managing event information and student registrations manually can also become challenging, particularly when handling multiple events and large numbers of participants. Administrators may need to manage registration lists, check participant information and record attendance separately.

These processes can lead to difficulties in organizing event information, monitoring registrations and maintaining accurate records. Therefore, a centralized web-based system is proposed to improve the management of university events and provide a more convenient registration process for students.

CampusConnect will serve as an online platform accessible through web browsers. It will allow students and administrators to perform their respective activities through a single system, reducing dependence on scattered information sources and manual registration processes.

## 1.2.2 Problem Statement

The following are the main problems identified in the current university event management and registration processes:

1. Scattered Event Information: Information about university events is distributed across different communication platforms. Students may find it difficult to locate event announcements, schedules, venues and registration details in one place.

2. Inconvenient Registration Process: Students may need to follow different registration instructions or methods depending on the event organizer. This can make the registration process less convenient and difficult to manage.

3. Difficulty in Managing Event Information: Administrators may face difficulties when creating, updating and maintaining information for multiple university events, especially when using separate documents or manual methods.

4. Inefficient Registration Monitoring: Keeping track of registered participants and their details manually can be time-consuming. Administrators may also experience difficulties when checking the total number of registrations for each event.

5. Limited Registration Capacity Control: Without an organized registration management system, it may be difficult to monitor event capacity and registration deadlines consistently. This can result in registrations exceeding the available capacity or continuing after the registration period has ended.

6. Attendance Management Difficulties: Recording and checking participant attendance manually can make it difficult for administrators to maintain accurate attendance records after event registration.


## 1.3 PROJECT OBJECTIVES

The primary objectives of CampusConnect are to:

- Centralized Event Information: To provide a single platform where students can easily discover and access information about upcoming university events and activities.

- Convenient Event Registration: To allow students to browse, search, filter and register for university events online, as well as manage their existing registrations.

- Efficient Event Management: To enable administrators to create, view, update and delete event information through an organized event management system.

- Registration and Attendance Monitoring: To help administrators monitor student registrations, view participant details and record attendance during university events.

- Improved Registration Control: To prevent registrations from exceeding event capacity or continuing after the registration deadline through automatic registration closure.

- User-Friendly Experience: To provide a simple and organized web application with form validation and success or error notifications to improve the overall user experience.

## 1.4 PROJECT SCOPE

The scope of CampusConnect covers the development of a web-based University Event Management and Registration System using the Laravel framework. The application will focus on event management, student registration, administrator management and attendance recording.

## 1.4.1 Scope

The proposed application will consist of the following main modules:

1. Authentication and User Management

- Students and administrators can register and log in.
- The system provides role-based access control.
- Users can log out, reset passwords and manage their profiles.
- Administrator-only routes will be restricted to authorized administrators.

2. Student Module

- Students can browse available university events.
- Students can view event details, including title, description, date, time, venue and organization.
- Students can search for events using keywords.
- Students can filter events by category, date and organization.
- Students can register for available events.
- Students can view their registered events through the My Registrations page.
- Students can cancel their event registrations.

3. Administrator Module

- Administrators can access a dashboard displaying total events, upcoming events, total registrations and registered users.
- Administrators can create new events.
- Administrators can view existing event information.
- Administrators can update event details.
- Administrators can delete events with a confirmation warning.
- Administrators can view registrations for each event.
- Administrators can view participant details.
- Administrators can mark participant attendance during events.

4. Supporting Functionalities

- Form validation to ensure users provide valid information.
- Success and error pop-up messages to provide feedback after user actions.
- Automatic registration closure when an event reaches its maximum capacity or passes its registration deadline.

5. Database Management

The system will use five main database tables:

- Users : Stores student and administrator information.
- Events : Stores university event information.
- Categories : Stores event categories.
- Registrations : Stores student event registration records.
- Attendances : Stores participant attendance records.

## 1.4.2 Targeted User

CampusConnect is designed mainly for two categories of users within the university environment.

1. Students

- University students who want to discover and participate in campus activities.
- Students who need a convenient platform to access event information and register for activities.
- Students who want to manage and keep track of their registered events.

2. Administrators

- Authorized university staff or appointed event administrators.
- Individuals responsible for organizing and managing university events.
- Administrators who need to monitor registrations, manage event information and record participant attendance.
- The system is intended for university students and authorized administrators who have access to an internet-connected device and a web browser.

## 1.4.3 Specific Platform

CampusConnect will be developed as a web-based application using the Laravel framework. The application will follow the Model-View-Controller (MVC) architecture to organize the system's structure and functionality.

The proposed development technologies and requirements are:

- Application Type : Web Application
- Programming Language : PHP
- Framework : Laravel
- Architecture : Model-View-Controller (MVC)
- Frontend : HTML, CSS and JavaScript
- Template Engine : Laravel Blade
- Database : MySQL
- Development Environment : Visual Studio Code
- Local Server : XAMPP or Laravel development server
- Web Browser : Google Chrome

Hardware Requirements:

- A computer or laptop for development and testing.
- Sufficient RAM and storage to run the development environment and database.
- An internet connection for accessing documentation, GitHub and other development resources.

## 1.5 CONSTRAINTS

Several constraints may affect the development of CampusConnect.

1. Time Limitations
- The project must be completed within the time allocated for the course. The group needs to manage time effectively to complete the proposal, system development, testing and documentation before the submission deadline.

2. Technical Knowledge
- Group members may have different levels of experience with Laravel, PHP, database management and MVC architecture. Additional learning and practice may be required to understand and implement the system correctly.

3. System Development Complexity
- Integrating authentication, event management, registration, database relationships and attendance functions may require additional effort to ensure that all components work together correctly.

4. Testing and Error Handling
- The system must be tested to identify errors involving user authentication, event registration, database operations and role-based access. Limited development time may affect the amount of testing that can be performed.

5. Group Coordination
- As the project involves four group members, proper communication and task distribution are important. Differences in schedules and individual progress may affect the integration of different system modules.

6. Infrastructure Limitations
- The development and testing process may depend on the availability of suitable computers, development software and internet access. The group will use available local development tools and GitHub to manage these limitations.

## 1.6 PROJECT STAGES

The major milestones of CampusConnect and their target dates are shown in the table and Gantt chart below.

| Project Activities | Start Date | End Date | Duration (days) |
|--------------------|------------|----------|-----------------|
| Project Planning | 1 Dec 2026 | 3 Dec 2026 | 3 |
| Proposal Writing & Review | 2 Dec 2026 | 6 Dec 2026 | 5 |
| ERD, Sequence Diagram & Mock-up | 3 Dec 2026 | 6 Dec 2026 | 4 |
| Laravel Environment Setup | 7 Dec 2026 | 9 Dec 2026 | 3 |
| Authentication & User Management | 10 Dec 2026 | 14 Dec 2026 | 5 |
| Event Management (CRUD) | 15 Dec 2026 | 20 Dec 2026 | 6 |
| Student Registration & Event Search | 21 Dec 2026 | 26 Dec 2026 | 6 |
| Admin Dashboard & Attendance | 27 Dec 2026 | 31 Dec 2026 | 5 |
| System Integration | 1 Jan 2027 | 2 Jan 2027 | 2 |
| Testing & Bug Fixing | 2 Jan 2027 | 4 Jan 2027 | 3 |
| Final Report & README Update | 1 Jan 2027 | 7 Jan 2027 | 7 |
| Final Demonstration | 4 Jan 2027 | 8 Jan 2027 | 5 |
| Final Project Submission | 8 Jan 2027 | 8 Jan 2027 | 1 |

```mermaid
gantt
    title CampusConnect Project Gantt Chart (1 December 2026 - 8 January 2027)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 3day

    Project planning & requirements        :2026-12-01, 3d
    Proposal writing & review              :2026-12-02, 5d
    ERD, sequence diagram & mock-up        :2026-12-03, 4d
    Laravel / database environment setup   :2026-12-07, 3d
    Authentication & user management       :2026-12-10, 5d
    Event management (CRUD)                :2026-12-15, 6d
    Student registration & event search    :2026-12-21, 6d
    Admin dashboard & attendance           :2026-12-27, 5d
    System integration                     :2027-01-01, 2d
    Testing & bug fixing                   :2027-01-02, 3d
    Final report & README update           :2027-01-01, 7d
    Final demonstration window             :2027-01-04, 5d
    Final project submission               :2027-01-08, 1d
```

## 1.7 SIGNIFICANCE OF THE PROJECT

CampusConnect is expected to provide benefits to students and administrators by improving the accessibility and management of university events.

1. Benefits to Students

- Students can access information about university events through one centralized platform.
- Students can easily search and filter events according to their interests and preferences.
- Online registration makes it more convenient for students to participate in university activities.
- Students can view their registered events and manage their registrations.
- Students can reduce the possibility of missing important event information and registration deadlines.

2. Benefits to Administrators

- Administrators can manage event information through one organized system.
- Event creation, updating and deletion can be performed more efficiently.
- Administrators can monitor registration numbers and participant details.
- The dashboard provides an overview of event statistics.
- Attendance records can be managed through the application.
- Automatic registration closure helps control event capacity and registration deadlines.

3. Benefits to the University

- Provides a more organized approach to university event management.
- Improves the accessibility of event information for students.
- Supports better coordination between event organizers and participants.
- Encourages greater student awareness and participation in university activities.
- Provides a centralized system for managing event and registration information.

Overall, CampusConnect is expected to improve the university event management process by reducing dependence on scattered communication channels and manual administrative tasks.

## 1.8 SUMMARY

In conclusion, CampusConnect is proposed as a web-based University Event Management and Registration System to address challenges in managing university events and student registrations.

The proposed application will provide a centralized platform for students to discover events, access event information and register for activities online. It will also provide administrators with functions to manage events, monitor registrations, view event statistics and record participant attendance.

By implementing Laravel MVC architecture, CRUD operations and database relationships, CampusConnect aims to provide an organized, accessible and user-friendly system for both students and administrators.

The development of this application is expected to improve the efficiency of university event management, simplify the registration process and support better organization of campus activities.

##  Features & Functionalities

1. Authentication and User Management
- Registration and login for students and administrators
- Role-based access control
- Logout, password reset, profile management
- Admin only routes

2. Student Features
- Browse events
- Event details page
- Event registration
- My registration (list of registered events)
- Cancel registration
- Search by keyword and filter by category, date, organization

3. Administrator Features
- Admin dashboard (total events, upcoming events, total registrations, registered users)
- Event CRUD
  - Create: title, description, date/time, venue, category, capacity, deadline, organization
  - Read: list and detail view of all events
  - Update: edit event information
  - Delete: remove events (with warning)
- Registration Management
  - view registrations per event
  - view participant details
  - attendance marking during event

4. Supporting Features
- Form validation
- Pop-up message (success and error)
- Auto closing for event reached full capacity or pass deadline

## Entity Relationship Diagram (ERD)

The following diagram illustrates the database tables
and their relationships in CampusConnect.

![CampusConnect ERD](CampusConnect_ERD.drawio.png)

## Sequence Diagram

The following sequence diagram shows the main interactions in CampusConnect: login, event registration, registration cancellation, event creation and attendance marking.

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    actor A as Administrator
    participant V as Views (Blade)
    participant C as Controllers
    participant M as Models (Eloquent)
    participant DB as Database

    Note over S,DB: 1. Login (students and administrators)
    S->>V: Enter email and password
    V->>C: Submit login form
    C->>M: Find user by email
    M->>DB: SELECT from users
    DB-->>M: User record (with role)
    M-->>C: User data
    alt Credentials valid
        C-->>V: Redirect based on role
        V-->>S: Show student pages
    else Credentials invalid
        C-->>V: Error message
        V-->>S: Show login error
    end

    Note over S,DB: 2. Student browses and registers for an event
    S->>V: Search or filter events
    V->>C: Request event list
    C->>M: Get events with category
    M->>DB: SELECT from events and categories
    DB-->>M: Event records
    M-->>C: Events
    C-->>V: Event list
    V-->>S: Display events

    S->>V: Click Register on an event
    V->>C: Submit registration
    C->>M: Check event status, deadline and capacity
    M->>DB: SELECT event and COUNT registrations
    DB-->>M: Event data and registration count
    M-->>C: Result
    alt Open, before deadline and not full
        C->>M: Create registration
        M->>DB: INSERT into registrations (user_id, event_id, status, registered_at)
        DB-->>M: Saved
        C-->>V: Success message
        V-->>S: Show My Registrations
    else Full, closed, deadline passed or already registered
        C-->>V: Error message
        V-->>S: Show error pop-up
    end

    Note over S,DB: 3. Student cancels registration
    S->>V: Click Cancel on a registration
    V->>C: Submit cancellation
    C->>M: Update registration status
    M->>DB: UPDATE registrations
    DB-->>M: Updated
    C-->>V: Success message
    V-->>S: Registration cancelled

    Note over A,DB: 4. Administrator creates an event
    A->>V: Open create event form
    V->>C: Request form
    C->>M: Get categories
    M->>DB: SELECT from categories
    DB-->>M: Category list
    C-->>V: Form with categories
    A->>V: Fill in and submit event details
    V->>C: Submit event form
    C->>C: Validate input
    alt Input valid
        C->>M: Create event (created_by = admin)
        M->>DB: INSERT into events
        DB-->>M: Saved
        C-->>V: Success message
        V-->>A: Show event list
    else Input invalid
        C-->>V: Validation errors
        V-->>A: Show form errors
    end

    Note over A,DB: 5. Administrator marks attendance
    A->>V: Open registrations of an event
    V->>C: Request registrations
    C->>M: Get registrations with users
    M->>DB: SELECT from registrations and users
    DB-->>M: Participant list
    C-->>V: Participant list
    V-->>A: Display participants
    A->>V: Mark participant as present
    V->>C: Submit attendance
    C->>M: Save attendance
    M->>DB: INSERT into attendances (registration_id, status, marked_by, marked_at)
    DB-->>M: Saved
    C-->>V: Success message
    V-->>A: Attendance updated
```
## Refferences

## 📚 References

1. Laravel. (n.d.). *Laravel documentation*. https://laravel.com/docs

2. Laravel. (n.d.). *Authentication*. https://laravel.com/docs/12.x/authentication

3. Laravel. (n.d.). *Eloquent: Relationships*. https://laravel.com/docs/12.x/eloquent-relationships

4. Laravel. (n.d.). *Validation*. https://laravel.com/docs/12.x/validation

5. Mermaid. (n.d.). *Sequence diagrams*. https://mermaid.js.org/syntax/sequenceDiagram.html

6. GitHub. (n.d.). *Basic writing and formatting syntax*. https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
7. Laravel. (n.d.). Routing. https://laravel.com/docs/12.x/routing
8. Laravel. (n.d.). Controllers. https://laravel.com/docs/12.x/controllers
9. Laravel. (n.d.). Blade templates. https://laravel.com/docs/12.x/blade
10. Laravel. (n.d.). Database: Migrations. https://laravel.com/docs/12.x/migrations
11. Mermaid. (n.d.). Gantt diagrams. https://mermaid.js.org/syntax/gantt.html
