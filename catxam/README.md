# CatXam – Family Learning & Exam Practice Portal

CatXam is a web-based learning and examination practice portal designed to help students practise school subjects while allowing parents to monitor their children's learning progress.

The platform provides separate experiences for administrators, parents, and students through role-based access.

## Key Features

- **User Authentication** – Login and session-based access.
- **Role-Based Access** – Separate Admin, Parent, and Student experiences.
- **Student Dashboard** – Access learning subjects and available quizzes.
- **Quiz Assessment** – Attempt questions and submit answers for assessment.
- **Parent Dashboard** – Review children's quiz attempts and learning progress.
- **Admin Dashboard** – Manage user accounts and account status.
- **Family-Level Isolation** – Keep parent and student access scoped to the appropriate family.
- **Question Bank Management** – Load subject-based questions from structured JSON question banks.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Application Server | Uvicorn |
| Frontend | HTML, Jinja2 |
| Database | SQLite |
| ORM | SQLAlchemy |
| Deployment | Ubuntu Linux, systemd |

## Architecture Overview

CatXam follows a lightweight web application architecture:

1. Users access the portal through a web browser.
2. FastAPI handles application routes, authentication, and business logic.
3. Jinja2 renders the web interface.
4. SQLAlchemy manages database operations with SQLite.
5. Question bank data is loaded from structured JSON files.
6. Role-based access controls determine which features each user can access.

See [Architecture](architecture.md) for more details.

## Security Considerations

- Password hashing for stored user credentials.
- Session-based authentication and access checks.
- Role-based authorization.
- Family-level access separation.
- Account activation and status management.

## Project Scope

CatXam demonstrates the development and deployment of a practical family learning portal, covering backend application development, database integration, authentication, role-based workflows, and Linux service deployment.

The project is a portfolio demonstration. Sensitive user information, production database files, credentials, and private question-bank content are intentionally excluded.

## Screenshots

### Login Page
![CatXam Login](docs/screenshots/login.png)

### Student Dashboard
![Student Dashboard](docs/screenshots/student-dashboard.png)

### Parent Dashboard
![Parent Dashboard](docs/screenshots/parent-dashboard.png)

### Admin Dashboard
![Admin Dashboard](docs/screenshots/admin-dashboard.png)

## Engineering Focus

- Python web application development
- REST-style application routing
- Database modelling and ORM integration
- Authentication and authorization
- Role-based application workflows
- Linux deployment and service management