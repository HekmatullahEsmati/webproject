# Workbench – Job Portal

A job portal built with **Express**, **PostgreSQL** and plain HTML/CSS/JavaScript.

## Features
- Light and Black themes (switch in the header, remembered in the browser)
- Search and filter jobs (title, company, category, type, location)
- Job detail view, apply form and “Saved” list
- Post a new job
- Every job has an application deadline; after it passes the job shows as closed and applications are refused
- REST API with validation and parameterized SQL queries

## Setup
1. Install Node.js 18+ and PostgreSQL.
2. Create a database:
   ```
   createdb workbench
   ```
3. Install dependencies and configure the app:
   ```
   npm install
   cp .env.example .env     # then edit DATABASE_URL and SESSION_SECRET
   ```
   Create a `SESSION_SECRET` with:
   ```
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
4. Create the tables and load the sample jobs (12 jobs in Afghan cities):
   ```
   npm run db:init
   ```
   To wipe everything and reload the sample jobs later (this deletes all jobs and applications):
   ```
   npm run db:reset
   ```
5. Create your admin account (asks for a username and password):
   ```
   npm run admin:create
   ```
6. Start the server and open http://localhost:3000:
   ```
   npm start
   ```

## Admin area
Open `/admin.html` (also linked in the header, next to the theme switch) and log in. Admins can see every application by job, search applicants, and view or download uploaded CVs. Run `npm run admin:create` again with the same username to reset a password.

Accept or reject each application; the **Accepted list** and **Rejected list** buttons open separate pages. Opening the home page logs the admin out. After updating an older copy, run `npm run db:init` once to add the status and deadline columns (existing jobs get a deadline 30 days from that day).

Applicants upload their CV as PDF, DOC or DOCX (max 5 MB). Files are saved in `uploads/`, which is not a public folder: only logged-in admins can open them.

## API
| Method | Path | Description |
|---|---|---|
| GET | `/api/jobs?q=&category=&type=&location=` | List jobs, newest first |
| GET | `/api/jobs/:id` | One job |
| POST | `/api/jobs` | Create a job |
| POST | `/api/jobs/:id/applications` | Apply with a CV file (multipart form; one application per email per job) |
| POST | `/api/admin/login`, `/api/admin/logout` | Admin session |
| GET | `/api/admin/jobs`, `/api/admin/applications` | Admin only: applicants per job |
| GET | `/api/admin/applications/:id/cv` | Admin only: view or download a CV |

## Project structure
```
server.js          Express app
routes/jobs.js     Jobs and applications endpoints
routes/admin.js    Admin login, applicants list, CV download
lib/upload.js      CV upload rules (PDF/Word, 5 MB, file-signature check)
db/pool.js         PostgreSQL connection pool
db/schema.sql      Tables
db/seed.sql        Sample data
db/init.js         Runs schema + seed
public/            index.html, admin.html, style.css, app.js, admin.js
uploads/           uploaded CVs (created automatically, not public)
```

## Notes
Categories and locations in the filters come from the jobs stored in the database, so any new value you post shows up automatically.

For production: use HTTPS, set `NODE_ENV=production` (and `TRUST_PROXY=1` behind a proxy), and back up the `uploads/` folder together with the database, because CVs contain personal data.

Saved jobs and “applied” markers are stored in the browser (localStorage) because there are no user accounts yet. Adding login (for example with sessions and bcrypt) is the natural next step.
