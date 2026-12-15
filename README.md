# INFORM — Student Record Management System Boilerplate

A web-based student information system for schools. Supports students, teachers, and administrators managing grades, schedules, tuition fees, document requests, and notifications.

---

## Tech Stack

| Layer    | Technology |
|----------|-----------|
| Frontend | Next.js 14 (App Router), React, Bootstrap, Tailwind CSS |
| Backend  | Node.js, Express |
| Database | MySQL |
| Auth     | JWT (separate secrets for students, teachers, admins) |
| Email    | Resend |
| Storage  | Cloudinary (student profile photos) |
| AI       | Google Gemini (JOBERT assistant, optional) |

---

## Project Structure

```
RMS-Boilerplate/
├── frontend/        # Next.js app
├── backend/         # Express API server
├── QUICK_START.md   # Step-by-step first-run guide
└── README.md        # This file
```

---

## Quick Setup

### 1. Database

Create a MySQL database and run the schema:

```sql
-- In MySQL Workbench or your MySQL client:
SOURCE backend/database/schema.sql;
```

This creates all tables from scratch. Only run this once on a fresh database.

### 2. Backend

```bash
cd backend
cp .env.example .env      # then fill in your values
npm install
npm start                 # runs on port 4000 by default
```

Key `.env` values to fill in:

| Variable | Description |
|---|---|
| `DB_HOST` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` | Your MySQL connection |
| `JWT_SECRET` / `ADMIN_JWT_SECRET` / `TEACHER_JWT_SECRET` | Random secret strings |
| `RESEND_API_KEY` | From [resend.com](https://resend.com) |
| `EMAIL_FROM` | e.g. `"School Name" <noreply@yourdomain.com>` |
| `CLOUDINARY_*` | From [cloudinary.com](https://cloudinary.com) |
| `CLIENT_ORIGIN` | Your frontend URL for CORS |

### 3. Frontend

```bash
cd frontend
cp .env.local .env.local  # already filled with localhost defaults
npm install
npm run dev               # runs on port 3000
```

Open [http://localhost:3000](http://localhost:3000).

---

## Customization Checklist

Before going live, search the codebase for these placeholders and replace them:

| Placeholder | Replace with |
|---|---|
| `[School Name]` | Your school's full name |
| `[School Address]` | Your school's address |
| `[School Phone]` | Your school's phone number |
| `[School Email]` | Your school's email address |
| `[Campus Name]` | Your campus name |
| `[Campus Address]` | Your campus address |
| `--school-red` / `--school-blue` colors in `globals.css` | Your school's brand colors |
| `frontend/public/school-logo.png` | Your school's logo (replace the file) |

---

## User Roles & Access

| Role | Login ID Format | Dashboard |
|---|---|---|
| Student | 8–12 digit number (e.g. `20240001`) | `/dashboard` |
| Teacher | Starts with `T` (e.g. `T001`) | `/teacher/dashboard` |
| Super Admin | Starts with `SA` (e.g. `SA001`) | `/admin/super-admin/dashboard` |
| Principal | Starts with `PRINCIPAL` | `/admin/principal/dashboard` |
| Registrar | Starts with `REGISTRAR` | `/admin/registrar/dashboard` |
| Accounting | Starts with `ACCOUNTING` | `/accounting/dashboard` |
| Teacher Coordinator | Starts with `TC` (e.g. `TC001`) | `/teacher-coordinator-dashboard` |

All roles log in at `/login`. The system detects the role automatically from the ID format.

---

## Core Workflows

### Grade Request Flow
```
Student requests → Teacher calculates → Registrar reviews
→ Principal approves → Registrar releases → Teacher releases → Student sees grade
```

### Document Request Flow
```
Student requests → Teacher reviews → Admin approves + sets release date → Student downloads
```

### Enrollment Flow
```
Student submits form → Registrar reviews → Principal approves
→ Student account created → Credentials emailed to student
```

---

## Database

The `backend/database/schema.sql` file contains the complete table definitions for a fresh install. See it for the full schema.

If you need to apply incremental changes to an existing database, the `backend/database/migrations/` folder contains numbered migration files in order.

---

## Notes

- The JOBERT AI assistant works without a Gemini API key using built-in fallback responses. Add a `GEMINI_API_KEY` to enable full AI responses.
- Profile photos are stored on Cloudinary. If you skip Cloudinary setup, photo uploads will fail silently but the rest of the system works fine.
- Default session timeout is 30 minutes (configurable via `JWT_EXPIRES_IN`).
