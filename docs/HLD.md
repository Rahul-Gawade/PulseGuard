**HLD (High-Level Design)** is the big picture: what the main parts are, what each does and how they talk. It leaves table columns and code to the **LLD (Low-Level Design)**.

**1. Requirements**

- **Functional (what it does):** sign up, manage organizations, add monitors, detect incidents, send alerts, show dashboards and status pages.
- **Non-functional (how well it does it):** secure, reliable, fast to respond and able to grow.

**2. Parts** (see the diagram in section 2 of your document)

| Layer | Part | Job |
| --- | --- | --- |
| Screen | Next.js | What people see |
| Logic | Express API | Handles user requests |
| Background | Worker | Checks sites, sends alerts |
| Storage | PostgreSQL | Permanent data |
| Fast support | Redis | Job queue and live events |

**3. Main data flow**

- **User:** Browser → Next.js → API → PostgreSQL
- **Checks:** Redis queue → Worker → website → PostgreSQL
- **Updates:** Worker → Redis → API → Browser

**4. Size estimate** (example target: 100 monitors, checked every minute)

- 100 × 1,440 minutes = **144,000 checks a day**, about 1.7 a second.
- At an assumed 200 bytes per check, that is about **29 MB a day**, before indexes.
- So keep raw checks for about 7 days (roughly 200 MB) and store daily summaries for longer.

**5. Design decisions** (interviewers like these)

| Decision | Reason | Trade-off |
| --- | --- | --- |
| Separate worker | Checks don't slow user requests | One more service to run |
| Queue for checks | Retries and easy scaling | Depends on Redis |
| Shared database with `org_id` | Simple and cheap | Every query must filter correctly |
| One codebase, three apps | Easy for one developer | Less independent than microservices |

**Interview answer in three lines:** "A Next.js frontend talks to an Express API. A separate worker runs health checks from a Redis queue and stores results in PostgreSQL. Status changes reach the browser through Redis and WebSockets."

Next is **LLD**, starting with the database tables and how they connect.