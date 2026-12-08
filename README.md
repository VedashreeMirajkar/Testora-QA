# Testora – Intelligent Software Quality Assurance & Test Automation Platform

> Quality Is Not an Accident. It’s Engineered.

Testora is a full-stack QA management web application. Teams can organise testing projects, write and execute test cases, run automated and API tests, track defects, and monitor quality through a live analytics dashboard. It was built as a portfolio project for QA Intern, Software Testing Intern, Automation Testing Intern and Junior SDET roles.

---

## Table of Contents
1. [Tech Stack](#tech-stack)
2. [Quick Start](#quick-start)
3. [Project Structure](#project-structure)
4. [Features by Module](#features-by-module)
5. [Roles and Permissions](#roles-and-permissions)
6. [Database Design](#database-design)
7. [REST API Reference](#rest-api-reference)
8. [Validation Rules](#validation-rules)
9. [Security](#security)
10. [Automated Tests](#automated-tests)
11. [Configuration](#configuration)
12. [Design System](#design-system)
13. [Known Limitations](#known-limitations)
14. [Roadmap](#roadmap)
15. [Deploying and Pushing to GitHub](#deploying-and-pushing-to-github)
16. [Interview Talking Points](#interview-talking-points)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js (18+), Express 4 |
| Database | SQLite via `better-sqlite3` (file `testora.db`, created on first run) |
| Authentication | JSON Web Tokens (`jsonwebtoken`), password hashing with `bcryptjs` |
| Frontend | Single-page app in vanilla JavaScript, HTML and CSS (no build step) |
| Icons | Lucide (CDN) |
| Charts | Hand-written inline SVG (line, donut, bar, progress) |
| Testing | Node’s built-in test runner (`node:test`) |

---

## Quick Start

**Requirements:** Node.js 18 or newer and npm.

```bash
npm install
npm start          # http://localhost:3000
npm run dev        # auto-restart on file changes
npm test           # run the backend test suite
```

**Demo accounts** (created automatically on first run; password for all is `Demo@123`):

| Email | Role |
|---|---|
| demo@testora.io | Admin |
| riya@testora.io | QA Engineer |
| arjun@testora.io | Tester |

Seed data (2 projects, 14 test cases, 40 executions, 5 defects) is inserted only when the database is empty. Set `SEED=false` to start with an empty database; the first account you register then becomes the Admin.

---

## Project Structure

```
testora/
├── server/
│   └── index.js        # Express app: schema, validation, auth, REST API, seed data
├── public/
│   └── index.html      # Complete frontend (UI, routing, charts, API client)
├── tests/
│   └── api.test.js     # Backend API test suite (7 tests)
├── package.json
├── .env.example        # Environment variable template
├── .gitignore
└── README.md
```

---

## Features by Module

### Landing page
Hero section with the tagline, animated gradient background, product dashboard preview, feature cards, and login/register buttons.

### Authentication
- Registration and login with server-side validation and clear error messages.
- Passwords are hashed with bcrypt and never stored in plain text.
- JWT sessions that last 24 hours and persist across page reloads.
- Protected API routes and protected frontend routes (unauthenticated users are redirected to login).
- Profile management: users can change their display name.

### Dashboard – “Quality Command Center”
All values are calculated from database data fetched from the backend.
- **Six KPI cards:** Total Test Cases, Tests Executed, Passed Tests, Failed Tests, Open Defects, Automation Coverage, each with an icon, value, trend label and hover effect.
- **Test Execution Trend:** line chart of passed vs failed executions over the last 7 days with tooltips.
- **Test Result Distribution:** donut chart (Passed, Failed, Skipped, Blocked).
- **Defect Severity Analysis:** bar chart (Critical, High, Medium, Low).
- **Test Coverage:** progress bar showing automated vs manual executions.
- **Project Quality Overview:** per-project case count, success rate and open defects.
- **Testing Activity Timeline:** latest executions with status, type, tester and timestamp.
- **Recent Defects** list.
- **Quick actions:** Create Test Case, Execute Test Suite, Add Defect, Create Project, Generate Report.

### Projects
Create, edit and delete projects; set status (Planning, Active, Testing, Completed, Archived), start and end dates, description and team members; search, status filter and pagination. Each card shows pass progress, case count, defect count and execution count. “Details” opens that project’s test cases.

### Test Case Management
- Fields: auto-generated ID (`TC-001`…), title, project, module, preconditions, steps, expected result, actual result, priority, type, status, assigned tester, created date.
- Types: Functional, Regression, Smoke, Integration, UI, Negative, Boundary Value.
- Statuses: Not Run, Passed, Failed, Blocked, Skipped.
- Create, edit, view details, duplicate, delete.
- Search, filter by status, priority and project, pagination.
- Bulk status update using row checkboxes.

### Test Execution
- Choose a project and execute each case manually as Passed, Failed, Blocked or Skipped. Every execution is logged in the history; failing a case can optionally file a defect automatically.
- **Run Automated Suite** executes every case in the selected project, logs the results as automation runs, and auto-files a defect for each failure (see [Known Limitations](#known-limitations)).

### Automation and API Testing
- **API tests are real:** the server sends HTTP requests to its own endpoints and compares actual vs expected status codes (health check, missing token → 401, bad login → 401, invalid registration → 400, valid token → 200, empty case → 400).
- Lists the most recent automation runs.

### Defect Management
Create, edit and delete defects with severity (Critical, High, Medium, Low) and status (Open, In Progress, Resolved, Closed); search and filters; defects can be auto-filed from failed executions.

### Reports and Analytics
Pass rate, execution count, defect count, execution history table, **CSV download**, and a print-friendly view (browser print / Save as PDF).

### Team and Settings
User directory, role management (Admin only), and profile editing.

### Interface
Collapsible sidebar, top bar with global search (searches test cases) and a notification bell showing open defects, staggered card entrance animations, skeleton loading placeholders on page changes, an SVG empty-state illustration, responsive layout, and automatic light theme for devices that prefer it.

---

## Roles and Permissions

| Action | Admin | QA Engineer | Tester |
|---|:---:|:---:|:---:|
| View dashboard, projects, cases, defects, reports | ✅ | ✅ | ✅ |
| Create / edit projects, cases, defects | ✅ | ✅ | ✅ |
| Execute tests, run suites, run API tests | ✅ | ✅ | ✅ |
| Delete test cases and defects | ✅ | ✅ | ❌ |
| Delete projects | ✅ | ❌ | ❌ |
| Change user roles | ✅ | ❌ | ❌ |

Rules enforced by the server: the first registered user becomes Admin; later self-registrations can only choose QA Engineer or Tester (Admin cannot be self-assigned); the last remaining Admin cannot be demoted.

---

## Database Design

SQLite with foreign keys enabled. Deleting a project cascades to its cases, defects and runs.

| Table | Columns |
|---|---|
| `users` | id, name, email (unique), pw (bcrypt hash), role |
| `projects` | id, name, desc, status, start, end, team (JSON array of user ids) |
| `cases` | id (`TC-###`), title, project → projects, module, pre, steps, exp, act, pri, type, status, by → user, created |
| `bugs` | id (`BUG-###`), title, project → projects, sev, status, by → user, created |
| `runs` | id, case, project → projects, status, type (Manual / Automation), by → user, date |

---

## REST API Reference

Base path `/api`. Everything except `GET /api/health` and `/api/auth/register|login` requires the header `Authorization: Bearer <token>`. Errors return JSON `{ "error": "message" }` with an appropriate status code (400, 401, 403, 404, 409).

| Method | Endpoint | Description | Roles |
|---|---|---|---|
| GET | `/health` | Service health check | public |
| POST | `/auth/register` | Create account, returns token and user | public |
| POST | `/auth/login` | Sign in, returns token and user | public |
| GET | `/auth/me` | Current user | any |
| PUT | `/auth/me` | Update display name | any |
| GET | `/data` | All users, projects, cases, defects and runs (dashboard source) | any |
| POST | `/projects` | Create project | any |
| PUT | `/projects/:id` | Update project | any |
| DELETE | `/projects/:id` | Delete project (cascades) | Admin |
| POST | `/cases` | Create test case | any |
| PUT | `/cases/:id` | Update test case | any |
| DELETE | `/cases/:id` | Delete test case | Admin, QA Engineer |
| POST | `/cases/:id/duplicate` | Duplicate a test case | any |
| POST | `/cases/bulk` | Bulk status update `{ ids, status }` | any |
| POST | `/bugs` | Create defect | any |
| PUT | `/bugs/:id` | Update defect | any |
| DELETE | `/bugs/:id` | Delete defect | Admin, QA Engineer |
| POST | `/execute` | Record a manual execution `{ id, status, fileBug }` | any |
| POST | `/run-suite` | Run automated suite `{ project }` | any |
| POST | `/api-tests` | Run the built-in API test checks | any |
| GET | `/reports/csv` | Download execution history as CSV | any |
| PUT | `/users/:id/role` | Change a user’s role | Admin |

**Example**
```bash
TOKEN=$(curl -s -X POST localhost:3000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@testora.io","password":"Demo@123"}' | node -pe 'JSON.parse(require("fs").readFileSync(0)).token')

curl -X POST localhost:3000/api/cases \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"title":"Verify login","project":1,"pri":"High","type":"Smoke"}'
```

---

## Validation Rules

- Email must match a valid format and be unique; password must be at least 6 characters; name is required.
- Project `name` and case/defect `title` are required and limited to 200 characters; other text fields are trimmed and capped at 5000 characters.
- Priority, severity, type and status values must come from the allowed lists.
- A case or defect must belong to an existing project.
- A project’s end date cannot be before its start date.
- Invalid JSON bodies return 400 instead of crashing the server.
- The frontend repeats the key checks and shows server error messages inside forms.

---

## Security

Implemented: bcrypt password hashing, signed JWTs with 1-day expiry, authentication middleware on all data routes, server-side role checks, parameterised SQL queries (protection against SQL injection), column whitelisting on writes, HTML-escaping of user content in the UI (protection against XSS), request body size limit.

Before any real deployment you should also: set a long random `JWT_SECRET`, serve over HTTPS, add rate limiting on login (for example `express-rate-limit`), add security headers (`helmet`), and consider storing the token in an HTTP-only cookie instead of `localStorage`.

---

## Automated Tests

`npm test` starts the app against an in-memory database and checks:

1. Health endpoint responds.
2. Protected routes reject requests without a token.
3. Login rejects a wrong password and accepts the demo admin.
4. Registration validation, duplicate-email conflict, and no self-assigned Admin role.
5. Test case lifecycle: validation, create, update, invalid status, manual execution with defect filing, bulk update, duplicate, role-based delete (403 for Tester).
6. Project and defect lifecycle, date validation, and Admin-only project deletion.
7. Automation suite totals, built-in API tests all passing, dashboard data present, and CSV report format.

---

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `JWT_SECRET` | `dev-secret-change-me` | Signing key for tokens (**change in production**) |
| `DB_FILE` | `./testora.db` | SQLite file path (`:memory:` for tests) |
| `SEED` | enabled | Set to `false` to skip demo data |

---

## Design System

Dark-first premium dashboard. Background `#080B14`, sidebar `#0D1220`, cards `#121A2B`, primary violet `#8067F7`, secondary cyan `#35C6D9`, success `#21C98B`, warning `#F4B860`, danger `#F16B78`, text `#F5F7FF`, muted `#929CB3`. Font: Inter with system fallbacks. Colours are CSS variables, so themes are easy to change.

---

## Known Limitations

Being upfront about these is better than being surprised in an interview:

- **The automated suite runner is simulated.** `/api/run-suite` assigns random pass/fail results (about 75% pass). It demonstrates the workflow (logging runs, auto-filing defects, coverage metrics) but does not drive a real browser. Replacing it with Playwright or Selenium is the natural next step.
- Only the API tests are executed for real.
- “Project details” opens the project’s filtered test case list rather than a separate detail page.
- Global search covers test cases only.
- Charts are lightweight SVG rather than a charting library; there is no live (WebSocket) updating.
- Animations use CSS rather than Framer Motion (the app has no React build step).
- No pagination on the execution history table beyond showing the latest 25 rows; no email notifications; no file attachments on defects.
- Single-server SQLite is suitable for demos and small teams, not for high concurrency.

---

## Roadmap

- Real Playwright test runner with screenshots and traces saved per failed run.
- Custom API test builder (method, URL, headers, body, assertions) with saved collections.
- Defect comments, attachments and assignment.
- Test suites and test cycles; requirements traceability.
- Separate project detail page and richer global search.
- CI pipeline (GitHub Actions) running `npm test` on every push.
- Docker image and PostgreSQL option.

---

## Deploying and Pushing to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Testora QA platform"
git branch -M main
git remote add origin https://github.com/<your-username>/testora.git
git push -u origin main
```

To deploy on a Node host such as Render or Railway: build command `npm install`, start command `npm start`, and set `JWT_SECRET` as an environment variable. SQLite needs a persistent disk, otherwise data resets on each deploy.

---

## Interview Talking Points

- **Test design:** the test cases cover functional, regression, smoke, integration, UI, negative and boundary value types, mirroring real QA practice.
- **API testing:** I validate status codes for positive and negative scenarios (401, 400, 200) and wrote an automated suite with Node’s test runner.
- **Defect lifecycle:** failures can create defects with severity and status that move through Open → In Progress → Resolved → Closed.
- **Metrics:** pass rate, defect severity distribution and automation coverage are derived from stored execution history.
- **Security thinking:** hashed passwords, role-based access enforced on the server, parameterised queries, and input validation on both client and server.
- **Honest scope:** I can explain which parts are real (API, auth, CRUD, analytics) and which part is simulated (browser automation runner) and how I would replace it.

---

*Built with Node.js, Express, SQLite and vanilla JavaScript.*
