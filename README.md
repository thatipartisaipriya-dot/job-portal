# Northstar Jobs — Job Portal

A full-stack job portal demo for job seekers, employers, and administrators. It includes job search, employer posting tools, applications, and account management.

## Run locally
Requires Node.js 20 or newer. From this folder run:

1. `npm.cmd install` (PowerShell on Windows; `npm install` in other terminals)
2. `npm.cmd start`
3. Open [http://localhost:3000](http://localhost:3000)
4. Create the first account; it becomes the admin account. Later sign-ups can choose seeker or employer.

The app creates `jobs.db` and seeds sample job listings on first run. Login sessions reset when the local server stops.

## Features
- Search jobs by keyword and narrow listings by location, category, and job type.
- Seekers apply to open roles and track their application statuses.
- Employers post and manage their own listings and review candidate applications.
- Admin dashboard shows account, job, and application totals; admin can manage listings and account roles/status.
- Passwords are stored using bcrypt hashes. The demo does not collect payment or sensitive identity documents.

## API
| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/logout` | Accounts |
| GET | `/api/jobs?q=&location=&category=&type=` | Browse/filter jobs |
| POST / PUT / DELETE | `/api/jobs` and `/api/jobs/:id` | Employer/admin |
| POST | `/api/jobs/:id/applications` | Seeker |
| GET | `/api/applications` | Own applications / employer applicants / admin all |
| PATCH / DELETE | `/api/applications/:id/status`, `/api/applications/:id` | Employer/admin / owner |
| GET | `/api/dashboard` | Signed-in role dashboard |
| GET / PATCH | `/api/admin/users` and `/api/admin/users/:id` | Admin |

This is a learning demo. Before public deployment, configure a strong `SESSION_SECRET`, HTTPS, persistent production sessions, and review security, privacy, accessibility, and employment-law requirements.
