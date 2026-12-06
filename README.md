# CampusConnect: University Event Management and Registration System

👩‍💻 Team Members

HUAIDAH DINA (2328508)

RAYAN RAYEES (2418021)

MUHAMMAD NABIL ZIHNI BIN OMAR SHUKRI (2518123)

PAVITHRA A/P KUMAR (2519360)

📌 Introduction

Welcome to the CampusConnect repository!CampusConnect is a web-based University Event Management and Registration System developed to provide a centralized platform for managing university events and student participation. The system aims to simplify the process of sharing event information and registering for university activities through an organized and user-friendly online platform.

University students often receive information about campus events through different communication channels, making it difficult to keep track of upcoming activities, event schedules and registration details. CampusConnect addresses this issue by providing one platform where students can easily browse available events, view important information and register for their preferred activities.

The system is designed for two main types of users: students and administrators. Students can explore upcoming events, access event details and manage their registrations, while administrators can create, update and manage event information as well as monitor student registrations.

CampusConnect will be developed using the Laravel framework with the Model-View-Controller (MVC) architecture. It will also implement CRUD (Create, Read, Update and Delete) operations to support efficient event and registration management.



🚀 Project Objectives

The primary objectives of CampusConnect are to:

- **Centralized Event Information:** Providing a single platform where students can easily access information about upcoming university events and activities.

- **Convenient Online Registration:** Allowing students to browse available events, view event details and register for university activities online.

- **Efficient Event Management:** Enabling administrators to create, view, update and delete event information through an organized management system.

- **Registration Monitoring:** Helping administrators view and manage student registration records to keep track of event participation.

- **User-Friendly Platform:** Developing a simple and accessible web application that improves the overall experience of managing and participating in university events.

Features & Functionalities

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

Entity Relationship Diagram (ERD)

The following diagram illustrates the database tables
and their relationships in CampusConnect.

![CampusConnect ERD](CampusConnect_ERD.drawio.png)
