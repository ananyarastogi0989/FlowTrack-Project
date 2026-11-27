
# FlowTrack – Project Management & Team Collaboration

FlowTrack is a full-stack Kanban-based project management application designed to help teams organize projects, manage tasks, collaborate efficiently, and track work progress through an interactive dashboard.

The application provides role-based access for Organization Owners, Managers, and Members, allowing each user to access features according to their responsibilities.

## Features

- User registration and token-based authentication.
- Organization creation and workspace management.
- Role-based access control (Owner, Manager, and Member).
- Project creation, editing, and deletion.
- Organization member management.
- Task creation, editing, deletion, and assignment.
- Drag-and-drop Kanban task management.
- Task priorities, deadlines, and status tracking.
- Profile pictures and user skills.
- Project-based team assignment.
- Dashboard metrics and task progress tracking.
- Responsive interface for desktop, tablet, and mobile.

## User Roles

| Role | Responsibilities |
|---|---|
| Organization Owner | Manages organization members, projects, roles, and tasks. |
| Manager | Manages tasks and projects they have access to. |
| Member | Views assigned work and updates the status of assigned tasks. |

## Kanban Workflow

Tasks move through four stages:

1. To Do
2. In Progress
3. Review
4. Done

The drag-and-drop interface makes it easy to track task progress.

## Application Screenshots

### Landing Page

![FlowTrack Landing Page](screenshots/landing_page.png)

### Organization Creation

![Organization Creation](screenshots/organization_page.png)

![Create Organization Details](screenshots/create_organization_page.png)

### Owner Dashboard

![Owner Dashboard](screenshots/owner_dashboard.png)

### Organization Member Management

![Add Organization Member](screenshots/add_user_by_email.png)

### Project Creation

![Create Project](screenshots/create_project.png)

### Task Management

![Task Management](screenshots/task_management.png)

### Manager Dashboard

![Manager Dashboard](screenshots/manager_dashboard.png)

### Member Dashboard

![Member Dashboard](screenshots/member_dashboard.png)

## Technology Stack

### Frontend
- React 19
- JavaScript
- Vite
- React Router
- @hello-pangea/dnd
- CSS

### Backend
- Python 3.14
- Django 5.2
- Django REST Framework
- Django Token Authentication
- django-cors-headers
- Pillow

### Database
- SQLite (local development)

### Tools
- Visual Studio Code
- Git and GitHub
- npm

## Project Structure

```text
FlowTrack/
│
├── Backend/
│   └── flowtrack/
│       ├── flowtrack/
│       ├── kanbanboard/
│       ├── db.sqlite3
│       └── manage.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── api/
├── screenshots/
└── README.md
```

## Getting Started

Follow these steps to run FlowTrack locally on Windows.

### Prerequisites

Make sure you have installed:

- Python 3.14
- Node.js
- npm
- Git

### 1. Clone the Repository

```powershell
git clone https://github.com/ananyarastogi0989/FlowTrack-Project.git
cd FlowTrack-Project
```

### 2. Backend Setup

Navigate to the backend directory:

```powershell
cd Backend/flowtrack
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Apply database migrations:

```powershell
python manage.py migrate
```

Start the Django development server:

```powershell
python manage.py runserver
```

Backend URL:

http://127.0.0.1:8000/

### 3. Frontend Setup

Open a second terminal and navigate to the frontend directory:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Create the environment configuration:

```powershell
Set-Content .env "VITE_API_BASE_URL=http://localhost:8000"
```

Start the frontend development server:

```powershell
npm run dev
```

Frontend URL:

http://localhost:5173/

## API Endpoints

### Authentication

| Method | Endpoint |
|---|---|
| POST | /signup/ |
| POST | /login/ |

### Organization

| Method | Endpoint |
|---|---|
| GET | /organization/ |
| POST | /organization/ |
| GET | /organization/members/ |
| POST | /organization/members/ |
| PATCH | /organization/members/{id}/ |
| DELETE | /organization/members/{id}/ |

### Projects

| Method | Endpoint |
|---|---|
| GET | /projects/ |
| POST | /projects/ |
| GET | /projects/{id}/ |
| PUT | /projects/{id}/ |
| DELETE | /projects/{id}/ |

### Tasks

| Method | Endpoint |
|---|---|
| GET | /tasks/ |
| POST | /tasks/ |
| GET | /tasks/{id}/ |
| PUT | /tasks/{id}/ |
| DELETE | /tasks/{id}/ |

### Board and Users

| Method | Endpoint |
|---|---|
| GET | /kanban-board/ |
| GET | /user-role/ |
| GET | /users/ |

*Note: These endpoints are documented from the project codebase. Some endpoints may require authentication and role-based permissions.*

## Database Design

The application uses the following main entities:

- **User:** Stores user account information, email, username, profile picture, and skills.
- **Organization:** Stores workspace information and its owner.
- **OrganizationMembership:** Connects users to organizations with specific roles.
- **Project:** Stores project information, descriptions, and deadlines.
- **ProjectMember:** Manages project-level member assignments and roles.
- **Task:** Stores task details, priority, status, deadline, and assigned user.

## Future Enhancements

- Cloud deployment and hosting.
- Email notifications for task assignments and deadlines.
- Real-time team collaboration.
- Advanced project analytics and reporting.
- File attachments for tasks.
- Integration with external productivity tools.

## Project Attribution

This repository is based on the original FlowTrack project by **carnosys**.

Original Repository:
https://github.com/carnosys/FlowTrack

This copy is maintained for learning, exploration, and further development. Any additional customizations and contributions will be documented as they are implemented.

---

**FlowTrack – Organize Work. Track Progress. Collaborate Better.**
