# Student-Centered Analysis for Academic Focus & Personal Growth

SCAS is a full-stack academic portal for students, faculty, administrators and librarians. A faculty member can import marks and attendance, identify students who need support and send an alert. Each student can see their own results, submit weekly work and track progress by subject and semester.

[Live portal](https://scas-academic-portal.onrender.com/) · [Setup](#environment-setup) · [Run in VS Code](#run-project) · [Login](#demo-login-accounts) · [CSV import](#import-marks-and-attendance) · [API](#key-endpoints) · [Troubleshooting](#troubleshooting)

## Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn, SQLAlchemy |
| Frontend | React 18, Vite, Tailwind CSS, Recharts, Lucide React |
| Database | SQLite for a fresh local setup, MySQL on the configured laptop, PostgreSQL on Aiven for the hosted site |
| Analytics and reports | scikit-learn, NumPy, pandas, ReportLab |
| Authentication | JWT sessions, bcrypt password hashing, role and course permissions |
| Deployment | Docker and Render |

## Features

| Dashboard | Main tasks |
| --- | --- |
| [Student](http://127.0.0.1:5173/student) | Select a semester, review marks, attendance, SGPA, risk and recommendations, submit weekly feedback, try what-if scenarios, calculate attendance and download a report card. |
| [Faculty](http://127.0.0.1:5173/faculty) | Import assigned subject results, publish weekly quizzes and assignments, review submissions, filter sentiment and act on student alerts. |
| [Admin](http://127.0.0.1:5173/admin) | Manage users, course permissions, student records, risk thresholds, analytics, activity logs and backups. |
| [Librarian](http://127.0.0.1:5173/librarian) | Maintain the catalogue, approve requests, verify collection, process returns and review loans, renewals and fines. |

Students can use [Weekly Quizzes](http://127.0.0.1:5173/student/quizzes) and [Assignments](http://127.0.0.1:5173/student/assignments). Smart Library lets students request available books and download a PDF e-pass after approval. Use the [book template](frontend/public/library_books_template.csv) or [sample catalogue](frontend/public/library_books_sample.csv) to try the library workflow.

- **Weekly learning** — Students answer 10 questions per weekly subject quiz. The portal uses submitted quiz scores in trends and recommendations. Faculty can set questions and options for their assigned subjects.
- **Early warnings** — Faculty can search the action queue, filter Urgent, High and Medium cases, send notifications and review action history.
- **Academic planning** — Students can compare actual SGPA with forecasts, explore changes to marks and calculate how many classes they need to attend to reach a target.
- **Smart Library** — The e-pass shows pickup and return information. Librarians can import book records, track stock and manage requests.
- **Interface** — Dark mode, a collapsible sidebar, notification controls and interactive charts are available across the portal.

The hosted demonstration was populated with **248 students** across Computer Science & Engineering and Information Technology, **1,488 subject records** for semesters 5 and 6, and **120 book titles** with 950 copies. A fresh database starts with **30 synthetic profiles**. It does not include the hosted logins or catalogue.

## Project Structure

```text
backend/
  app/
    api/          # HTTP routes and role checks
    core/         # Configuration
    db/           # Database connections and transfers
    models/       # SQLAlchemy tables
    schemas/      # Request and response models
    services/     # Analytics, recommendations, CSV imports and reports
    utils/        # Authentication and shared helpers
  data/           # Local databases, backups and private files (ignored by Git)
  tests/
  requirements.txt
  run_backend.py
  migrate_mysql.py
frontend/
  public/         # CSV templates and sample catalogue
  src/
    components/
    pages/
    services/
    styles/
    App.jsx
  tests/
  package.json
  package-lock.json
Dockerfile
render.yaml
DEPLOYMENT.md
```

## Prerequisites

- Python 3.12 or 3.13 (64-bit)
- Node.js 22 with npm
- Git for cloning, and VS Code with the Microsoft Python extension for the steps below
- Windows PowerShell for the example commands

If dependencies are already installed on the configured laptop, skip to [Run Project](#run-project). SQLite comes with Python.

## Environment Setup

### 1. Clone the Repository

This guide covers the full development workspace. A fresh clone includes only changes pushed to GitHub. If your local folder already contains newer features, open it directly. The smaller Render deployment repository omits local tools such as `run_backend.py` and the tests.

```powershell
git clone https://github.com/pawank23or27singh/Student-Centered-Analysis-for-Academic-Focus-Personal-Growth.git Student-Centered-Analysis-Project
Set-Location .\Student-Centered-Analysis-Project
code .
```

If the project is already on your computer, choose **File > Open Folder** in VS Code and open the folder containing both `backend` and `frontend`. On the configured laptop this is `C:\Users\pawan\Desktop\Student-Centered-Analysis-Project`.

Choose **Terminal > New Terminal** and check your installation from the project root.

```powershell
python --version
node --version
npm.cmd --version
Test-Path .\backend\requirements.txt
Test-Path .\frontend\package-lock.json
```

Both path checks should print `True`. If Python is installed through the Windows launcher, use `py -3.13` in place of `python` below, or `py -3.12` for Python 3.12.

### 2. Backend Setup

#### Install Python Dependencies

```powershell
python -m venv .\backend\venv
.\backend\venv\Scripts\python.exe -m pip install -r .\backend\requirements.txt
```

Press **Ctrl+Shift+P**, choose **Python: Select Interpreter** and select `backend\venv\Scripts\python.exe`. The commands below use this interpreter directly, so activation is optional.

[requirements.txt](backend/requirements.txt) pins FastAPI, Uvicorn, SQLAlchemy, PyMySQL, psycopg, scikit-learn, pandas, NumPy, python-jose, passlib, bcrypt, Jinja2 and ReportLab.

### 3. Frontend Setup

#### Install Node Dependencies

```powershell
Push-Location .\frontend
npm.cmd ci
Pop-Location
```

[package.json](frontend/package.json) lists React, React DOM, Recharts, Lucide React, Vite, Tailwind CSS, PostCSS and Autoprefixer. The frontend uses the browser's Fetch API.

## Run Project

Open two PowerShell terminals in VS Code. Start each in the project root and keep both running.

### Start Backend Server

**Terminal 1 — FastAPI and the configured project database**

```powershell
.\backend\venv\Scripts\python.exe .\backend\run_backend.py
```

Wait for `Application startup complete`. The health endpoint should return `{"status":"ok"}`. On this laptop the launcher also starts the project MySQL instance on port 3307 when needed.

- [Local API health](http://127.0.0.1:8080/api/health)
- [Swagger UI](http://127.0.0.1:8080/docs)

### Start Frontend Server

**Terminal 2 — React website**

```powershell
Set-Location .\frontend
npm.cmd run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open **[SCAS in your browser](http://127.0.0.1:5173/)**. Use an existing account and select the matching role. For the dashboard, open port 5173. Port 8080 serves the API and [interactive API documentation](http://127.0.0.1:8080/docs).

To stop the website, press **Ctrl+C** in each server terminal. MySQL runs separately and can remain running. Vite refreshes frontend edits automatically. Restart Terminal 1 after Python changes because the launcher disables automatic reload.

### Alternative: Using Bundled Runtime

If you already have a portable Python installation with the required dependencies, run `backend/run_backend.py` with that interpreter. The launcher also checks `backend/.vendor` for preinstalled packages. The repository does not bundle Python or Node.js.

## Demo Login Accounts

Select the correct role before entering your username. These examples refer to the hosted demonstration. Local accounts use the credentials configured in the local database.

| Role | Example username | Password |
| --- | --- | --- |
| [Admin](https://scas-academic-portal.onrender.com/admin) | `admin` | Current administrator password |
| [Faculty](https://scas-academic-portal.onrender.com/faculty) | `faculty` | Assigned staff password |
| [Student](https://scas-academic-portal.onrender.com/student) | `STU-001` | Individual password issued for that roll number |
| [Librarian](https://scas-academic-portal.onrender.com/librarian) | `librarian` | Assigned staff password |

### First login and accounts

Student profiles and login accounts are separate. On a new local installation, follow these steps.

1. Open [Admin](http://127.0.0.1:5173/admin) on the computer running FastAPI. If **Create the first administrator** appears, enter a full name, username and unique password of at least 8 characters. This setup is restricted to localhost and closes after the first admin is created.
2. Under **Student records**, add or import students. Import subject marks to establish course enrolments. A worked example follows below.
3. Under **User management**, create a student login linked to one student record, or use bulk login creation. Protect any exported credential CSV.
4. Create a faculty account, assign the department, semester and subjects, then enable the required tools. Create a librarian account for library operations.
5. Open another browser profile or private window to test a second role while keeping the admin signed in.

Existing databases use their existing logins. There is no universal password. For a forgotten password, an administrator can verify the user and issue a single-use reset code under **User management**. Use **Forgot password** within 15 minutes.

## Import marks and attendance

For an **empty development setup**, sign in as Admin and choose **Student records > Import subject marks > Paste CSV Data**. This example uses the first synthetic student from a fresh installation. On an existing database, use a matching student and course from that database. Previewing is safe. Confirming an import writes records.

```csv
student_id,full_name,department,academic_session,semester,subject_code,subject_name,credits,internal_marks,end_sem_marks,attendance_percent,week_start,total_classes,attended_classes
CSE2026001,Student 1,Computer Science & Engineering,2025-26,6,CS601,Machine Learning,4,25,60,85,,20,17
```

1. Select **Preview CSV** and inspect the student, course, semester and totals. Select **Confirm import** only after checking the preview.
2. Assign the course to a faculty account. Faculty can then use **Import Subject Marks CSV** to update enrolled students by file or pasted text. New enrolments need an administrator.
3. Open the linked student's Semester 6 dashboard. The example produces **85/100 marks** and **17/20 classes attended (85%)**. For a sync check in a test database, change end-semester marks to 64 and re-import the same week. Expect 89/100 with attendance still at 85%.

| Field | Input rule |
| --- | --- |
| `student_id` | Use the displayed roll number, even though the header says ID. |
| `academic_session` | Use a session such as `2025-26` or leave the value blank for the admin default. Keep the header. |
| `internal_marks`, `end_sem_marks` | Maximum 30 and 70 respectively. |
| `week_start` | Use a Monday in `YYYY-MM-DD` format. Blank selects the current week in India. Re-importing that week corrects its record. |
| `total_classes`, `attended_classes` | Supply both counts for the attendance calculator. Attended classes cannot exceed total classes. |
| Quiz scores | Students submit weekly quizzes on the website. The faculty importer ignores quiz columns. |

Download [subject marks CSV](frontend/public/subject_marks_template.csv) or [attendance-only CSV](frontend/public/attendance_template.csv). Keep one row per student, subject, semester and week. If another import finishes during preview, preview the file again.

## How the application works

```text
React + Vite (5173)  -->  FastAPI + Uvicorn (8080)  -->  SQLAlchemy  -->  active database
 Student / Faculty          JWT and role checks                          SQLite, MySQL
 Admin / Librarian          Analytics and PDF reports                    or PostgreSQL
```

- **Dashboard updates.** Successful writes signal open tabs through browser events and BroadcastChannel. Visible dashboards also check for changes, generally every 5 seconds and every 10 seconds for the library. Each session fetches its own authorized data.
- **Risk and action queue.** Configurable thresholds evaluate marks and attendance. A low quiz average or declining trend can raise the profile risk. Faculty intervention priorities use separate rules, so queue counts can differ from high-risk counts.
- **Performance prediction.** Ridge regression uses at least six consecutive weeks with marks to estimate next-week marks. It uses attendance and quiz data when sufficiently complete. The estimate is separate from the credit-weighted actual SGPA.
- **Feedback.** Keyword rules estimate positive, neutral or negative sentiment. Pending indicates missing feedback for the relevant period. Faculty see a weekly summary and follow-up alerts.
- **Access.** The API verifies JWTs and applies role and course permissions. The configured token lifetime is 30 minutes. Without a stable `SCAS_JWT_SECRET`, restarting the API can require a new login.

## Key Endpoints

Use [Swagger UI](http://127.0.0.1:8080/docs) locally. Protected routes require a bearer token and the relevant permissions. In URLs, `{student_id}` is the numeric database ID. In the marks CSV, use the roll number.

### Authentication

- `POST /api/auth/login` — Sign in with username, password and role
- `GET /api/auth/me` — Read the current account and permissions
- `POST /api/auth/password` — Change password and revoke sessions
- `POST /api/auth/reset` — Redeem a single-use reset code
- `POST /api/auth/logout` — Sign out

### Student Endpoints

- `GET /api/students/{student_id}/profile/{semester}` — Semester profile
- `GET /api/students/{student_id}/subject-marks/{semester}` — Marks by subject
- `GET /api/students/{student_id}/weekly-trend` — Weekly results and recommendations
- `POST /api/students/{student_id}/profile/{semester}/feedback` — Submit feedback
- `GET /api/students/{student_id}/quizzes/{semester}` — List weekly quizzes
- `POST /api/students/{student_id}/quizzes/{semester}/{code}` — Submit a quiz
- `GET /api/students/{student_id}/assignments` — List assigned work

### Faculty Endpoints

- `GET /api/faculty/scope` — Assigned students, subjects and action queues
- `POST /api/faculty/marks/import` — Preview CSV, then confirm with the returned revision
- `PUT /api/faculty/quizzes/editor` — Save weekly questions
- `POST /api/faculty/assignments` — Publish an assignment
- `POST /api/faculty/actions/{student_id}` — Record an intervention

### Recommendation Endpoints

- `GET /api/recommendations/student/{student_id}` — Individual recommendations for admin review
- `GET /api/recommendations/intervention-queue` — Prioritized interventions for admins
- `GET /api/recommendations/course-performance/{student_id}` — Course analysis for admins

### Admin Endpoints

- `GET /api/admin/dashboard` — Users, courses, records and settings
- `POST /api/admin/users` — Create an account
- `POST /api/admin/students/roster` — Import student records
- `POST /api/admin/student-logins` — Preview and confirm bulk login creation
- `POST /api/admin/backups` — Create a backup

### Library Endpoints

- `GET /api/library` — Catalogue and authorized loans
- `POST /api/library/books` — Add a book or import a CSV
- `POST /api/library/request/{code}` — Request a book
- `POST /api/library/loans/{lid}/{action}` — Apply a permitted loan action

### Export Endpoints

- `GET /api/students/{student_id}/profile/{semester}/report.pdf` — Download a semester report card
- `GET /api/library/pass/{lid}` — Download a library e-pass
- `GET /api/export/class` — Export class analytics as an administrator

### Service Endpoints

- `GET /api/health` — Check API availability
- `GET /api/sync` — Check for dashboard changes after authentication

## Environment Variables

| Variable | Purpose |
| --- | --- |
| `SCAS_DATABASE_URL` | SQLAlchemy connection URL for the selected database |
| `SCAS_JWT_SECRET` | Signing secret. Hosted mode requires at least 32 characters. |
| `SCAS_HOSTED` | Docker sets this to `1` to enable hosted mode and disable public admin setup. |
| `SCAS_POSTGRES_CA` | PostgreSQL CA certificate in PEM format for hosted TLS verification |
| `SCAS_MYSQL_CA` | CA certificate for hosted MySQL |
| `SCAS_INITIAL_ADMIN_PASSWORD` | Initial hosted admin password, 16–72 bytes. Changing it does not reset an existing account. |
| `PORT` | Hosted container port, default `10000` |
| `VITE_API_BASE` | Optional public frontend API base URL including `/api`. Never include credentials. |

## Database and backups

The backend selects **one** database at startup, in this order.

1. `SCAS_DATABASE_URL` in the backend process environment.
2. `backend/data/private/mysql-local/database.url` when present.
3. `backend/data/student_centered_analysis.db` using SQLite.

The launcher reads process environment variables directly. It does not automatically load a backend `.env` file. Check the selected driver from the project root without printing credentials.

```powershell
Push-Location .\backend
.\venv\Scripts\python.exe -c "from app.db.database import engine; print(engine.dialect.name, engine.url.host, engine.url.port)"
Pop-Location
```

On the configured Windows laptop, expect `mysql 127.0.0.1 3307`. In MySQL Workbench open **SCAS Project > SCHEMAS > scas > Tables**. The application account is `scas_app`. The separate Windows MySQL93 service on port 3306 has different data. To verify counts in Workbench, run this read-only query.

```sql
SELECT COUNT(*) AS students FROM scas.students;
SELECT COUNT(*) AS subject_records FROM scas.subject_marks;
```

After migration, the original SQLite file stays at its previous state. The application does not mirror changes between databases. Use **Admin > Backup & Restore** for portable SQLite snapshots. Download and protect a copy before restoring or migrating. Restoring replaces active records and invalidates sessions.

### Optional offline SQLite-to-MySQL migration

Skip this on the configured laptop. For a new migration, stop the API, back up SQLite and prepare an empty dedicated MySQL schema with `utf8mb4` and a binary collation. Store a SQLAlchemy `mysql+pymysql` URL in `backend/data/private/mysql-local/candidate.url`. Keep credentials out of source control.

```powershell
.\backend\venv\Scripts\python.exe .\backend\migrate_mysql.py --preview
```

Preview creates tables, verifies copied rows and dashboard summaries, then rolls back the copied data. After reviewing a successful preview, run the command without `--preview` to commit and activate MySQL. A manually configured server must be running. The launcher only auto-starts the project-specific Windows instance described above.

## Tests and production build

Run these from the project root in **a new terminal**. The backend test block selects an in-memory database for this shell and restores any previous override afterward.

```powershell
Push-Location .\backend
$previousDatabase = $env:SCAS_DATABASE_URL
try {
    $env:SCAS_DATABASE_URL = "sqlite://"
    .\venv\Scripts\python.exe -m unittest discover -s tests
} finally {
    $env:SCAS_DATABASE_URL = $previousDatabase
    Pop-Location
}
```

```powershell
Push-Location .\frontend
node --test tests/*.test.mjs
npm.cmd run build
Pop-Location
```

The production build goes to `frontend/dist`. During development the API client uses `http://127.0.0.1:8080/api`. Production builds use the same origin under `/api` unless `VITE_API_BASE` overrides it at build time. A static preview alone does not run FastAPI.

### Hosting

See [DEPLOYMENT.md](DEPLOYMENT.md), [Dockerfile](Dockerfile) and [render.yaml](render.yaml) for the separate Render and PostgreSQL setup. Hosted mode serves the built React app and API together. Configure `SCAS_DATABASE_URL`, `SCAS_POSTGRES_CA`, `SCAS_JWT_SECRET` and `SCAS_INITIAL_ADMIN_PASSWORD` in the hosting environment. The Docker image enables `SCAS_HOSTED=1` and disables public admin setup. Never put secrets in `VITE_*` variables, browser code, screenshots or Git. Keep `backend/data/` and private exports out of deployment packages.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Python cannot find a module | Check the selected interpreter and repeat the requirements install with `.\backend\venv\Scripts\python.exe`. |
| PowerShell blocks activation or npm scripts | Use the exact interpreter path and `npm.cmd` shown above. No execution policy change is needed. |
| npm cannot find `package.json` | Run npm inside `frontend`. The root lockfile is not the frontend package. |
| Port 5173 or 8080 is busy | Check for an existing server in another terminal. Stop only your own previous instance with Ctrl+C. The local API allows browser origins on port 5173. |
| Login says the server is unavailable | Check [API health](http://127.0.0.1:8080/api/health) and Terminal 1. Start both servers and open the app using `127.0.0.1`. |
| MySQL connection refused | Check port 3307, the MySQL 9.3 installation and `backend/data/private/mysql-local/server.err`. Check whether `SCAS_DATABASE_URL` overrides auto-start. |
| Unexpected sample students or missing data | Verify the selected driver before importing anything. A fresh SQLite database starts with different records. |
| Faculty sees no subjects | Import subject records as Admin, then grant the matching courses and tools under User management. |
| Student sees empty charts | Check the selected semester, subject and dated records. Predictions require six consecutive weeks of marks. |
| Invalid credentials | Check the selected role and username capitalization. Use the password issued for this deployment. Local and hosted accounts are separate. |
| Credentials rejected after restart | Sign in again with the correct role. Existing accounts are not reset by restarting. |

## Notes

- The forecasts use Ridge regression and trend calculations. The project does not require TensorFlow or an LSTM model.
- Keep student records, passwords, database URLs, backups and private CSV exports out of Git. Use the templates in `frontend/public/` for shared examples.
- Changes made in VS Code appear on the hosted site only after deployment.
