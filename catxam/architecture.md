# CatXam – System Architecture

## 1. Architecture Overview

CatXam uses a lightweight Python web application architecture built around FastAPI, server-rendered HTML, and SQLite.

The application separates user access by role and provides dedicated workflows for administrators, parents, and students.

## 2. Technology Components

| Layer | Component | Responsibility |
|---|---|---|
| Application | FastAPI | HTTP routes and application logic |
| Web Server | Uvicorn | ASGI application server |
| Presentation | Jinja2 / HTML | Server-rendered user interface |
| Data Access | SQLAlchemy ORM | Database operations |
| Database | SQLite | User and application data |
| Authentication | Session-based access | User authentication and role checks |
| Content | JSON question banks | Grade- and subject-based questions |

## 3. Application Components

### Authentication
- Login and logout workflows.
- Password hash verification.
- Current-user identification.
- Role-based access checks.

### Student Module
- Student dashboard.
- Subject selection.
- Grade-specific question bank loading.
- Quiz execution and answer submission.

### Parent Module
- Family dashboard.
- Linked student information.
- Quiz attempt history.
- Subject-level progress summaries.

### Administration Module
- Admin dashboard.
- Account overview.
- User account management.
- Account activation status management.

## 4. Data Architecture

The application uses SQLite with SQLAlchemy ORM.

The `User` model includes:
- User ID
- Username
- Password hash
- Role
- Display name
- Grade
- Avatar
- Family ID
- Account activation status
- Creation timestamp

Quiz attempt records are maintained separately from the user model.

Question banks are organised by academic grade and subject.

## 5. Application Workflow

1. User accesses the CatXam web application.
2. User authenticates through the login interface.
3. Application identifies the user's role.
4. User is directed to the appropriate dashboard.
5. Students access available subjects and attempt quizzes.
6. Quiz submissions are recorded for progress tracking.
7. Parents view linked student progress.
8. Administrators manage user accounts.

## 6. Security Boundaries

- Passwords are stored as hashes.
- Role checks control access to application functions.
- Family-level isolation uses `family_id` to separate parent access.
- Account activation status supports account access control.

## 7. Deployment

CatXam V2 is deployed on Ubuntu Linux as a systemd-managed application service.

The deployment uses Python, FastAPI, Uvicorn, and SQLite.

## 8. Architecture Scope

This document describes the implemented application structure and major workflows. It excludes production credentials, private user records, database contents, and internal deployment configuration.