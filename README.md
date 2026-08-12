# 🎓 UniTask — Student Task Management System

UniTask is a full-stack, role-based Web Application designed to streamline task assignment, course management, progress tracking, and student-teacher communication. Built using **React (TypeScript + Vite)** for a premium dark-themed user interface, and **Node.js (Express + SQLite)** for a lightweight, secure backend.

---

## 🚀 Key Features

### 🔐 Authentication & Roles
- **Dual-role support**: Separate dashboards and access controls for **Faculty** and **Students**.
- **Security**: Password hashing using `bcryptjs` and token-based session handling via `JSON Web Tokens (JWT)`.
- **Domain Constraint**: Built-in verification that restricts registration to official **SRMIST** email IDs ending with `@srmist.edu.in`.

### 👩‍🏫 Faculty Portal
- **Course Administration**: Create, view, and delete courses.
- **Assignment Distribution**: Assign tasks/assignments to individual students or push them to all students enrolled in a specific course simultaneously.
- **Performance Analytics**: View aggregated reports tracking each student's total tasks and completed task count.
- **Doubt Resolution**: Real-time listing of student-raised questions with a rich interface to reply and resolve.
- **Visual Dashboard**: View total active tasks, student count, pending reviews, and tasks due today.

### 🎓 Student Portal
- **Task Tracker**: Manage assigned faculty tasks alongside personal to-do lists.
- **Status Toggle**: Seamlessly mark tasks as completed (auto-stamps the completion date).
- **Academic Doubts**: Raise doubts and questions directly to specific faculty members.
- **In-App Notifications**: Receive real-time notification alerts whenever new assignments are posted or when a faculty member answers a doubt.
- **Visual Dashboard**: View personalized stats including assigned tasks, completed tasks, pending tasks, and tasks due today.

---

## 🛠️ Tech Stack

| Layer | Technology | Key Libraries / Modules |
| :--- | :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite | CSS Variables, Custom UI Components, HTML5 |
| **Backend** | Node.js, Express.js | `jsonwebtoken`, `bcryptjs`, `cors`, `dotenv` |
| **Database** | SQLite | `sqlite3` driver |

---

## 📊 Database Schema

The SQLite database (`database.sqlite`) uses six relational tables. Here is the structure of the database model:

```mermaid
erDiagram
    Users ||--o{ Courses : "manages (faculty)"
    Users ||--o{ Course_Students : "enrolled in (student)"
    Courses ||--o{ Course_Students : "maps"
    Users ||--o{ Tasks : "assigned_to / created_by"
    Courses ||--o{ Tasks : "contains"
    Users ||--o{ Doubts : "raises / answers"
    Users ||--o{ Notifications : "receives"

    Users {
        INTEGER id PK
        TEXT name
        TEXT email UNIQUE
        TEXT password_hash
        TEXT role "student / faculty"
    }

    Courses {
        INTEGER id PK
        TEXT name
        INTEGER faculty_id FK
    }

    Course_Students {
        INTEGER course_id PK, FK
        INTEGER student_id PK, FK
    }

    Tasks {
        INTEGER id PK
        TEXT title
        TEXT description
        INTEGER course_id FK
        INTEGER assigned_to FK
        INTEGER created_by FK
        TEXT due_date
        TEXT status "pending / completed"
        TEXT completed_date
        TEXT tags "JSON Array"
        TEXT type "personal / assignment"
    }

    Doubts {
        INTEGER id PK
        INTEGER student_id FK
        INTEGER teacher_id FK
        TEXT question
        TEXT answer
        DATETIME created_at
        DATETIME answered_at
    }

    Notifications {
        INTEGER id PK
        INTEGER user_id FK
        TEXT message
        INTEGER is_read "0 / 1"
        DATETIME created_at
    }
```

---

## 🔌 API Reference

### Auth Endpoints
* **`POST /api/auth/register`**: Registers a new user. *(Requires SRMIST email)*
* **`POST /api/auth/login`**: Authenticates user and returns JWT token + profile info.

### Task Endpoints
* **`GET /api/tasks`**: Returns tasks assigned to the student (or created by the faculty).
* **`POST /api/tasks`**: Creates a new task. Faculty can pass `assigned_to_all_course: true` to distribute to all students in a course.
* **`PUT /api/tasks/:id`**: Updates task details (title, description, tags, due date, status).
* **`DELETE /api/tasks/:id`**: Deletes a task (only if creator or assignee).

### Course Endpoints
* **`GET /api/courses`**: Lists all courses (or course owned by the faculty).
* **`POST /api/courses`**: Creates a new course *(Faculty only)*.
* **`DELETE /api/courses/:id`**: Deletes a course *(Faculty only)*.

### Doubt Endpoints
* **`GET /api/doubts`**: Retrieves doubts raised by or directed to the current user.
* **`POST /api/doubts`**: Student raises a doubt to a specific faculty member.
* **`PUT /api/doubts/:id`**: Faculty replies to an existing doubt.

### Notification & Analytic Endpoints
* **`GET /api/notifications`**: Lists the 20 most recent notifications for the logged-in user.
* **`PUT /api/notifications/read`**: Marks all notifications of the user as read.
* **`GET /api/dashboard/stats`**: Aggregates counts for the dashboard cards.
* **`GET /api/reports`**: Summarizes performance/progress of students *(Faculty only)*.
* **`POST /api/mock-seed`**: Generates pre-configured faculty, students, courses, and enrollments for evaluation.

---

## ⚙️ Installation & Setup

Follow these steps to run the application locally.

### 1. Prerequisites
- **Node.js** (v16.x or higher)
- **npm** (v8.x or higher)
- **Git**

---

### 2. Backend Setup
1. Open a terminal and navigate to the `server` directory:
   ```bash
   cd server
   ```
2. Install the backend dependencies:
   ```bash
   npm install
   ```
3. *(Optional)* Create a `.env` file in the `server` folder to configure your environmental variables. If skipped, the server will default to safe local configurations:
   ```env
   PORT=5000
   JWT_SECRET=your_custom_secret_key
   ```
4. Start the Express server:
   ```bash
   node server.js
   ```
   The backend will start running on **`http://localhost:5000`** and verify/create `database.sqlite` automatically.

---

### 3. Frontend Setup
1. Open a new terminal window and navigate to the `client` directory:
   ```bash
   cd client
   ```
2. Install the frontend dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend will run on **`http://localhost:5173`** (or another port outputted in the terminal).

---

### 4. Seeding Demo Data
To test the application without manual registration, you can use the built-in seed script to create test users:
1. Ensure the backend server is running.
2. Trigger the seed script via curl or Postman:
   ```bash
   curl -X POST http://localhost:5000/api/mock-seed
   ```
   *(Or simply run the seed request directly from your browser/testing client)*

Once seeded, you can log in using these pre-configured credentials:

| Role | Username / Email | Password |
| :--- | :--- | :--- |
| **Faculty** | `prof.sarah@srmist.edu.in` | `password123` |
| **Student 1** | `john.doe@srmist.edu.in` | `password123` |
| **Student 2** | `jane.smith@srmist.edu.in` | `password123` |

---

## 📄 License
This project is licensed under the ISC License.