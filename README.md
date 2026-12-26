 <div align="center">

# StudyFlow

### Premium Study & Productivity Workspace

A modern, cloud-connected platform for managing tasks, study schedules, personal notes, and focused work sessions.

[![Live Demo](https://img.shields.io/badge/Live-Demo-42D9D0?style=for-the-badge)](https://amin-titanic-at.github.io/studyflow/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**Plan Better. Focus Deeper. Achieve More.**

</div>

---

## Overview

## Screenshots

### Dashboard
![StudyFlow Dashboard](screenshots/dashboard.png)

### Task Management
![StudyFlow Tasks](screenshots/tasks.png)

### Study Planner
![StudyFlow Planner](screenshots/planner.png)

### Analytics
![StudyFlow Analytics](screenshots/analytics.png)

StudyFlow is a responsive study management and productivity application designed to help users organize their daily activities, manage personal tasks, write notes, and track their progress.

The application combines a modern interface with cloud-based data storage to provide a consistent personal workspace.

## Features

### Dashboard
- Personalized productivity dashboard.
- Overview of total, completed, and pending tasks.
- Overall progress indicator.
- Weekly activity visualization.
- Quick access to important sections.

### Task Management
- Create, edit, and delete tasks.
- Mark tasks as completed.
- Organize activities by category.
- Search and filter tasks.
- Track overdue and upcoming activities.
- Persian Jalali date input and display.

### Study Planner
- Organize activities by date.
- View daily and upcoming tasks.
- Identify completed and overdue activities.

### Personal Notes
- Create and manage personal notes.
- Edit and delete saved notes.
- Search through note titles and content.

### Focus Timer
- 25-minute focus sessions.
- 5-minute break sessions.
- Session completion tracking.
- Cloud-based focus statistics.

### Analytics
- Task completion statistics.
- Weekly productivity chart.
- Category distribution.
- Focus session and time summaries.

### Personalization
- Dark and light themes.
- Responsive desktop and mobile layouts.
- Persian right-to-left interface.
- JSON data export.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic |
| Cloudflare Workers | Backend API |
| Cloudflare D1 | Database |
| GitHub Pages | Frontend hosting |
| Web Crypto API | Password hashing and session token hashing |

## Architecture

```text
                 StudyFlow
                     |
          +----------+----------+
          |                     |
     Frontend               Backend
          |                     |
     GitHub Pages         Cloudflare Worker
          |                     |
          +----------+----------+
                     |
                Cloudflare D1
                     |
       +-------------+-------------+
       |             |             |
      Users         Tasks         Notes
                     |
               Focus Sessions
```

## Live Demo

Explore the application:

**https://amin-titanic-at.github.io/studyflow/**

## Backend API

Base URL:

```text
https://studyflow-api.amirhossein908925.workers.dev
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/auth/logout` | End the current session |
| GET | `/api/me` | Get current user information |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Retrieve tasks |
| POST | `/api/tasks` | Create a task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

### Notes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Retrieve notes |
| POST | `/api/notes` | Create a note |
| PATCH | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

### Focus & Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/focus-sessions` | Retrieve focus sessions |
| POST | `/api/focus-sessions` | Record a completed session |
| GET | `/api/stats` | Retrieve productivity statistics |
| GET | `/api/health` | Check API and database connectivity |

Authenticated endpoints require a Bearer token.

## Database Structure

StudyFlow uses Cloudflare D1 with the following tables:

- `users`
- `sessions`
- `tasks`
- `notes`
- `focus_sessions`

User-owned records are associated with their respective user IDs.

## Deployment

### Frontend

The frontend is hosted using GitHub Pages.

1. Fork or clone the repository.
2. Keep the main HTML file named `index.html`.
3. Open repository settings.
4. Navigate to Pages.
5. Select deployment from the `main` branch and `/root`.
6. Save the configuration.

### Backend

The backend runs on Cloudflare Workers.

1. Create a Cloudflare Worker.
2. Connect a D1 database using the binding name `DB`.
3. Configure the Worker code.
4. Deploy the Worker.
5. Set the frontend API base URL to your Worker address.

## Project Structure

```text
studyflow/
│
├── index.html
├── README.md
└── LICENSE
```

## Security Notes

- Passwords are stored as derived hashes rather than plaintext.
- Session tokens are stored as hashes in the database.
- API requests use prepared SQL statements.
- User-specific data is scoped by authenticated user IDs.
- The frontend stores the active session token in session storage.

Additional production security measures, including rate limiting, account recovery, and stronger browser-side security policies, should be implemented before public production use.

## Future Roadmap

- [ ] Advanced calendar interface
- [ ] Recurring tasks
- [ ] Task priorities and reminders
- [ ] Improved analytics
- [ ] Account recovery
- [ ] Extended notification system
- [ ] Telegram Mini App integration
- [ ] Progressive Web App support
- [ ] Advanced personalization

## Author

**Amin — Amin-Titanic-AT**

GitHub: https://github.com/Amin-Titanic-AT

---

<div align="center">

**Built with curiosity, creativity, and a passion for software development.**

Keep Learning. Keep Building. Keep Improving.

</div>
