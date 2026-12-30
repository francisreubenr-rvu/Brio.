<p align="center">
  <img src="docs/images/banner.webp" alt="brio. Pass the lesson, unlock the task: a score of 70 or more makes a MySQL trigger unlock the Kanban task." width="100%">
</p>

Brio is a learning platform where your project board waits for you to learn. Each Kanban task can be tied to a lesson, and it stays locked until you score 70 or more. The rule lives in MySQL itself, as a trigger, so no part of the app can skip it.

Built for CS1211, Database Management Systems, at RV University.

![Brio's landing page](docs/images/landing.webp)

## What's inside

- **A learning home:** six subjects with lessons, quizzes, progress bars and filters.
- **A database showcase:** browse every table, run 15 prepared queries and three views, or type your own `SELECT`.
- **A system tour:** follow one request from the browser to the Express server to MySQL and back.
- **Accounts:** sign-in with hashed passwords, editable profiles, and an admin page for users.

| Database showcase | System tour |
|---|---|
| ![Schema explorer, query box and prepared queries](docs/images/showcase.webp) | ![Three tiers and an execution log](docs/images/system.webp) |

## The database

13 tables, 3 views, 3 triggers and 3 transactions.

```mermaid
erDiagram
    USERS ||--o{ ENROLLMENT : "enrolls in"
    COURSE ||--o{ ENROLLMENT : has
    COURSE ||--o{ LESSON : contains
    LESSON ||--o{ LESSON_TAG : "tagged with"
    USERS ||--o{ SUBMISSION : submits
    LESSON ||--o{ SUBMISSION : "assessed in"
    USERS ||--o{ PROJECT : owns
    BLUEPRINT ||--o{ PROJECT : specifies
    BLUEPRINT ||--o{ BLUEPRINT_TECH : recommends
    PROJECT ||--o{ KANBAN_TASK : contains
    LESSON |o--o{ KANBAN_TASK : "skill gates"
    TEAM |o--o{ PROJECT : "works on"
    TEAM ||--o{ TEAM_MEMBER : has
    USERS ||--o{ TEAM_MEMBER : joins
    TEAM ||--o{ TEAM_ROLE : assigns
    USERS ||--o{ TEAM_ROLE : holds
```

| Trigger | What it does |
|---|---|
| `trg_unlock_task_after_submission` | Unlocks a learner's gated tasks when they score 70 or more on the lesson |
| `trg_enforce_team_size` | Refuses a new member once a team is full |
| `trg_auto_ship_project` | Marks a project as shipped when every task is done |

The full diagram with columns and keys is in [docs/ER_Diagram.html](docs/ER_Diagram.html). Download it and open it in a browser.

## Run it

You need MySQL 8 and Node.js. The app connects as `root` with an empty password.

```bash
mysql -u root < sql/01_DDL.sql
mysql -u root < sql/02_DML.sql
mysql -u root < sql/03_QUERIES.sql
mysql -u root < sql/04_VIEWS_TRIGGERS_TRANSACTIONS.sql

cd website
npm install
npm start
```

Open `http://localhost:3000` and sign in with the demo account: `james.wilson@devpath.io` and `password123`.

The fourth file ends with `Check constraint 'submission_chk_1' is violated`. That's on purpose: it is the rollback demo, which tries to save a score of 110.

> [!NOTE]
> Brio is a course project for your own computer. It uses the database's root account and a default signing key, so change both before putting it anywhere public.

## Files

```text
sql/        schema, seed data, 15 queries, then views, triggers and transactions
website/    Express server and the single-page front end in public/
tools/      turns course PDFs into the subject catalogue
docs/       ER diagram, design notes and pictures
report/     final report, study notes and full-size screenshots
```

## Team

Francis Reuben R, Darshan Jain and Harshith B A.
