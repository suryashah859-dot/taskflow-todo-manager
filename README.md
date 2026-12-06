# TaskFlow — MERN Todo & Task Manager

An independently written MERN task manager starter inspired by the general task-management workflow of [KEX-03/taskflow](https://github.com/KEX-03/taskflow). It does not copy that repository's source code.

## Features
- Register and sign in with JWT authentication
- Create, edit, complete and delete tasks
- Priority, status, category and due date
- Search tasks and filter by status
- Dashboard counts and completion progress
- Responsive React interface
- Each user's tasks are private to their account

## Stack
React + Vite, Express, Node.js, MongoDB + Mongoose, JWT, bcryptjs, Axios and Lucide React.

## Setup
Requirements: Node.js 18+ and MongoDB local or Atlas.

```bash
npm install
npm install --prefix server
npm install --prefix client
```

Copy `server/.env.example` to `server/.env`, then configure `MONGO_URI` and `JWT_SECRET`. Start MongoDB and run from the root:

```bash
npm run dev
```
Frontend: http://localhost:5173
API health: http://localhost:5000/api/health

Register an account in the app to start. Never commit `.env` files or secrets. This is a learning starter, not production-ready; add rate limiting, automated tests, robust validation, secure token storage and deployment hardening before production.

## API
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/tasks` (supports `search`, `status`, `priority`)
- `POST /api/tasks`, `GET /api/tasks/:id`, `PATCH /api/tasks/:id`, `DELETE /api/tasks/:id`

## Portfolio improvements
Add Kanban drag-and-drop, recurring tasks, calendar view, reminders, team workspaces, comments, file attachments and automated tests.

## Reference and license
Inspired by [KEX-03/taskflow](https://github.com/KEX-03/taskflow), which is published under the MIT license. This starter is independently implemented; if you reuse any upstream code/assets, review and preserve its license notices.
