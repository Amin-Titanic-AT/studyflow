 <div align="center">

# ✦ StudyFlow

### Premium Study & Productivity Workspace

**Plan Better. Focus Deeper. Achieve More.**

A modern, cloud-connected productivity platform designed to help users manage tasks, organize study schedules, write notes, and track personal progress.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Open_App-42ded0?style=for-the-badge)](https://amin-titanic-at.github.io/studyflow/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Amin-Titanic-AT/studyflow)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## 📌 Overview

StudyFlow is a modern study management and productivity application built to provide users with a personal workspace for organizing their daily activities.

It combines a responsive interface, cloud-based storage, task management, productivity analytics, and a focus timer in one application.

StudyFlow is designed with a Persian right-to-left interface and supports the Persian Jalali calendar for date entry and display.

**Live Application:**

https://amin-titanic-at.github.io/studyflow/

---

## ✨ Features

### 1. Smart Dashboard

- Personalized dashboard.
- Overview of all registered tasks.
- Completed and pending task statistics.
- Overall progress indicator.
- Weekly activity chart.
- Quick navigation to application sections.

### 2. Task Management

- Create new tasks.
- Edit existing tasks.
- Delete tasks.
- Mark tasks as completed.
- Organize tasks into categories.
- Search tasks by title and category.
- Filter by completion status and date.
- Identify overdue activities.
- Persian Jalali date input.

### 3. Persian Calendar

- Jalali date input.
- Automatic Jalali-to-Gregorian conversion.
- Persian date display throughout the application.
- Gregorian ISO date storage in the backend.
- Date validation.

### 4. Study Planner

- Organize tasks by date.
- View today's activities.
- Track upcoming tasks.
- Identify overdue tasks.
- Display a chronological activity timeline.

### 5. Personal Notes

- Create personal notes.
- Edit saved notes.
- Delete notes.
- Search note titles and content.
- Store notes in Cloudflare D1.

### 6. Focus Timer

- 25-minute focus sessions.
- 5-minute break sessions.
- Circular progress indicator.
- Pause and resume functionality.
- Reset timer.
- Record completed focus sessions in the backend.

### 7. Productivity Analytics

- Total task statistics.
- Completed and pending task statistics.
- Task completion percentage.
- Weekly activity visualization.
- Category distribution.
- Focus session statistics.
- Total focus time.

### 8. User Experience

- Modern dark interface.
- Light theme.
- Responsive desktop and mobile layouts.
- Glass-inspired visual elements.
- Smooth transitions.
- Persian right-to-left layout.
- Toast notifications.
- Loading and connection indicators.

### 9. Data Management

- Cloud-based data storage.
- JSON data export.
- Individual user data separation.
- Authenticated API requests.

---

## 🖼 Screenshots

### Dashboard

![StudyFlow Dashboard](screenshots/dashboard.png)

### Task Management

![StudyFlow Tasks](screenshots/tasks.png)

### Study Planner

![StudyFlow Planner](screenshots/planner.png)

### Personal Notes

![StudyFlow Notes](screenshots/notes.png)

### Analytics

![StudyFlow Analytics](screenshots/analytics.png)

---

## 🛠 Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | User interface and responsive design |
| JavaScript ES6+ | Application logic |
| Web Crypto API | Password and session token hashing |
| Cloudflare Workers | Backend API |
| Cloudflare D1 | Relational database |
| GitHub | Source code management |
| GitHub Pages | Frontend hosting |

---

## 🏗 Architecture

StudyFlow uses a frontend/backend architecture.

```text
                 STUDYFLOW
                     |
          +----------+----------+
          |                     |
       FRONTEND              BACKEND
          |                     |
      GitHub Pages        Cloudflare Worker
          |                     |
          |                REST API
          |                     |
          +----------+----------+
                     |
                Cloudflare D1
                     |
          +----------+----------+
          |          |          |
        Users      Tasks       Notes
                     |
                Focus Sessions
```

### Frontend

The frontend is a responsive single-page application built using HTML, CSS, and JavaScript.

### Backend

The backend is powered by Cloudflare Workers and provides authentication, task management, notes, focus sessions, and analytics endpoints.

### Database

Cloudflare D1 is used to store user accounts, sessions, tasks, notes, and focus session records.

---

## 🗄 Database Structure

StudyFlow uses the following D1 tables:

| Table | Description |
|---|---|
| `users` | User accounts and password hashes |
| `sessions` | Authenticated user sessions |
| `tasks` | User-specific tasks |
| `notes` | Personal user notes |
| `focus_sessions` | Completed focus sessions |

User-owned records are associated with their corresponding user IDs.

---

## 🌐 API Documentation

### Production API

Base URL:

```text
https://studyflow-api.amirhossein908925.workers.dev
```

### Health Check

| Method | Endpoint |
|---|---|
| GET | `/api/health` |

Example response:

```json
{
  "ok": true,
  "database": "connected",
  "app": "StudyFlow API",
  "version": "1.0.0"
}
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new account |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/auth/logout` | End the current session |
| GET | `/api/me` | Retrieve current user information |

Registration example:

```json
{
  "username": "amin_2026",
  "displayName": "Amin",
  "password": "YOUR_PASSWORD"
}
```

Login example:

```json
{
  "username": "amin_2026",
  "password": "YOUR_PASSWORD"
}
```

### Task Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Retrieve tasks |
| POST | `/api/tasks` | Create a task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

Create task example:

```json
{
  "title": "Study Mathematics",
  "category": "مطالعه",
  "dueDate": "2026-12-26"
}
```

### Notes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Retrieve notes |
| POST | `/api/notes` | Create a note |
| PATCH | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

### Focus Sessions

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/focus-sessions` | Retrieve focus sessions |
| POST | `/api/focus-sessions` | Record a completed focus session |

Example:

```json
{
  "durationMinutes": 25
}
```

### Statistics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/stats` | Retrieve productivity statistics |

Authenticated endpoints require a Bearer token:

```http
Authorization: Bearer YOUR_SESSION_TOKEN
```

All API requests use JSON where a request body is required.

---

## 🚀 Installation & Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/Amin-Titanic-AT/studyflow.git
```

### 2. Open the Project

```bash
cd studyflow
```

### 3. Run Locally

Because the frontend is a static application, it can be served using a local HTTP server.

For example, with Python:

```bash
python -m http.server 5500
```

Then open:

```text
http://localhost:5500
```

The production API currently allows the configured GitHub Pages origin and the listed localhost development origins.

### 4. Deploy with GitHub Pages

1. Open your GitHub repository.
2. Navigate to Settings.
3. Open Pages.
4. Select Deploy from a branch.
5. Select the `main` branch.
6. Select `/root`.
7. Save your settings.

Live URL:

https://amin-titanic-at.github.io/studyflow/

### 5. Backend Deployment

The backend is deployed using Cloudflare Workers.

Required configuration:

| Configuration | Value |
|---|---|
| Worker Name | `studyflow-api` |
| D1 Database | `studyflow-db` |
| D1 Binding | `DB` |

Make sure the Worker has the correct D1 binding configured before deployment.

---

## 🔐 Security

StudyFlow includes several security-related mechanisms:

- Password hashing using PBKDF2 and SHA-256.
- Randomly generated session tokens.
- SHA-256 hashing of stored session tokens.
- Authenticated API endpoints.
- User-specific database queries.
- Prepared SQL statements.
- Request validation.
- CORS origin restrictions.
- `Cache-Control: no-store` on API responses.

**Production considerations:**

- Add API rate limiting.
- Implement account recovery.
- Strengthen browser-side security policies.
- Review session expiration and revocation.
- Perform additional security testing before accepting public users.

Never publish passwords, session tokens, Cloudflare API tokens, or other private credentials.

---

## 📱 Responsive Design

StudyFlow is designed to work on:

- Desktop computers.
- Laptops.
- Tablets.
- Mobile devices.

The interface adapts to different screen sizes while maintaining its Persian RTL layout.

---

## 🗺 Roadmap

| Feature | Status |
|---|---|
| Authentication | Implemented |
| Dashboard | Implemented |
| Task Management | Implemented |
| Jalali Calendar | Implemented |
| Study Planner | Implemented |
| Personal Notes | Implemented |
| Focus Timer | Implemented |
| Productivity Analytics | Implemented |
| Dark and Light Themes | Implemented |
| JSON Export | Implemented |
| Advanced Notifications | Planned |
| Recurring Tasks | Planned |
| Progressive Web App | Planned |
| Telegram Mini App | Planned |
| Advanced Calendar | Planned |

---

## 📂 Project Structure

```text
studyflow/
│
├── index.html
├── README.md
├── LICENSE
│
└── screenshots/
    ├── dashboard.png
    ├── tasks.png
    ├── planner.png
    ├── notes.png
    └── analytics.png
```

---

## 👨‍💻 Author

<div align="center">

### Amin

Software Developer & Creative Builder

[![GitHub](https://img.shields.io/badge/GitHub-Amin--Titanic--AT-181717?style=for-the-badge&logo=github)](https://github.com/Amin-Titanic-AT)

[GitHub Profile](https://github.com/Amin-Titanic-AT)

</div>

---

## 📄 License

This project is distributed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

---

<div align="center">

### BUILD • LEARN • CREATE

**StudyFlow — Your Productivity, Your Progress.**

Built with curiosity, creativity, and a passion for software development.

⭐ If you find this project interesting, consider giving it a star!

</div>
