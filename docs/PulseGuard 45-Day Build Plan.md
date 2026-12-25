# PulseGuard: 45-Day Build Plan

Next.js + Express + PostgreSQL + Redis, in JavaScript · 28 December 2026 to 10 February 2027

## Plan basis

- **Time:** 4 to 5 hours a day, 6 build days a week. Day 7 is for review, catch-up and report notes.
- **Team:** you alone, using free or very cheap hosting.
- **Shape:** 6 weeks of building plus 3 buffer days.
- **Method:** one-week sprints. From week 2, each feature is built end to end (database, API, UI, test) instead of leaving all the UI to the end.

Your blueprint was sized at 6 to 8 weeks, so 6 weeks is tight. It works only if you protect the scope below.

## Scope

| Priority | Features |
| --- | --- |
| Must have | Auth with email verification, organizations and roles, HTTP and keyword monitors, worker, automatic incidents, email alerts, live dashboard, public status page, uptime %, tests, deployment |
| Should have | Password reset, webhook and Slack alerts, incident timeline, audit log, MTTR and response charts, rate limiting, Swagger, dark mode |
| Only if ahead | TCP checks, logo upload, notification preferences, maintenance windows |
| Not in these 45 days | On-call scheduling, multi-region checks, PDF reports, postmortem editor, billing, Playwright checks |

If you fall more than 2 days behind, drop items from the bottom of this table upward. Never drop tests of tenant isolation or the deployment.

## Architecture with Next.js

| Part | Choice | Job |
| --- | --- | --- |
| apps/web | Next.js (App Router), Tailwind, Recharts | Landing page, dashboard, public status page |
| apps/api | Express, Socket.IO | REST API, auth, live updates |
| apps/worker | Node, BullMQ | Scheduled checks, incidents, notifications |
| packages/db | Prisma | Schema and client shared by API and worker |
| packages/shared | Zod | Validation shared by all apps |

Keep Express and the worker separate from Next.js. Scheduled jobs and WebSockets need a long-running process, which serverless Next.js hosting does not suit.

- **Cookies:** use a Next.js rewrite so the browser calls `/api/*` on the web domain and Next.js forwards it to Express.
- **Socket login:** the socket connects straight to the API domain, so fetch a short-lived socket token through `/api` first.
- **Rendering:** server-render the landing and status pages. Use client components for the live dashboard.
- **Live events:** the worker publishes to Redis pub/sub, and the API forwards each event to the correct organization room.

## Fix these in the design week

These are gaps in the current blueprint:

- **Missing tables:** add `refresh_tokens`, `invitations` and `monitor_daily_stats`.
- **Missing monitor fields:** add `keyword`, `failure_threshold` and `last_checked_at`.
- **Duplicate incidents:** allow only one unresolved automatic incident per monitor, using a partial unique index.
- **SSRF risk:** users give you URLs to fetch. Block localhost, private and cloud metadata addresses, and check again after DNS lookup and on every redirect.
- **Data growth:** one monitor at 30 seconds makes 2,880 rows a day. Roll up daily totals, delete old raw checks, and set the minimum interval to 1 minute on the live demo.
- **Notifications:** the worker, which detects the incident, should queue the alerts.
- **Ping:** use a TCP connection check if you add it, because many hosts block ICMP ping.

## Week 1: System design (28 Dec to 3 Jan)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 1 | Mon 28 Dec | Problem statement, users, functional and non-functional requirements | SRS draft written |
| 2 | Tue 29 Dec | Use cases, user stories, role permission matrix, task board | Backlog has acceptance criteria |
| 3 | Wed 30 Dec | High-level design: components, data flow, technology decisions | Architecture diagram and decision log |
| 4 | Thu 31 Dec | ER diagram, keys, indexes, tenant isolation rules | Schema reviewed against every user story |
| 5 | Fri 1 Jan | API contract: routes, inputs, outputs, errors, roles | Every screen has the endpoints it needs |
| 6 | Sat 2 Jan | Wireframes and Next.js route map | All main screens sketched |
| 7 | Sun 3 Jan | Sequence diagrams for login, health check and incident; review | Design document frozen |

## Week 2: Foundation and auth (4 to 10 Jan)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 8 | Mon 4 Jan | pnpm monorepo, ESLint, Prettier, Docker Compose for Postgres and Redis, Git branches | All apps start locally |
| 9 | Tue 5 Jan | Prisma schema, migrations, seed data | Fresh database builds in one command |
| 10 | Wed 6 Jan | Express base: config, errors, logging, validation, Vitest | Health route and first test pass |
| 11 | Thu 7 Jan | Register, login, password hashing, access token | Auth tests pass |
| 12 | Fri 8 Jan | Refresh rotation, logout, Next.js login and register pages, protected routes | Login survives a page reload |
| 13 | Sat 9 Jan | Email verification and password reset | Both flows work from a real inbox |
| 14 | Sun 10 Jan | CI for lint and tests; deploy the empty skeleton | Live web page calls the live API |

## Week 3: Organizations and monitors (11 to 17 Jan)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 15 | Mon 11 Jan | Organization and membership APIs | Creator becomes owner |
| 16 | Tue 12 Jan | Role middleware, audit log helper, isolation tests | Org A cannot read Org B data |
| 17 | Wed 13 Jan | Dashboard layout, org switcher, invites, member management | Invited user joins with the right role |
| 18 | Thu 14 Jan | Monitor CRUD, Zod rules, URL safety checks | Unsafe URLs are rejected |
| 19 | Fri 15 Jan | Monitor list, form, search and pagination | Full CRUD works in the browser |
| 20 | Sat 16 Jan | BullMQ job schedulers for create, edit, pause, delete | Jobs follow the monitor’s state |
| 21 | Sun 17 Jan | Review and catch-up | No open blocker |

## Week 4: Checks, incidents and alerts (18 to 24 Jan)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 22 | Mon 18 Jan | HTTP and keyword checks, timeouts, per-monitor Redis lock, result storage | Checks are saved on schedule without overlap |
| 23 | Tue 19 Jan | Failure threshold, open and resolve incidents in transactions | A killed test server creates exactly one incident |
| 24 | Wed 20 Jan | Incident APIs, manual incidents, timeline updates | Status changes are recorded |
| 25 | Thu 21 Jan | Incident list and detail pages | Timeline reads correctly |
| 26 | Fri 22 Jan | Notification channels and email alerts | Email arrives on down and on recovery |
| 27 | Sat 23 Jan | Webhook and Slack alerts, retries, in-app notification records | A failed webhook retries without blocking checks |
| 28 | Sun 24 Jan | Deploy and record a rough demo | **Milestone: working MVP online** |

## Week 5: Real time and analytics (25 to 31 Jan)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 29 | Mon 25 Jan | Socket.IO auth and organization rooms | Users receive only their own events |
| 30 | Tue 26 Jan | Redis pub/sub, live dashboard, refetch on reconnect | Status changes without refresh |
| 31 | Wed 27 Jan | Public status page | Works logged out and shows no private data |
| 32 | Thu 28 Jan | Uptime %, MTTR, response time queries, daily rollup | Results match hand-calculated test data |
| 33 | Fri 29 Jan | Monitor detail: charts and check history | 24h, 7d and 30d ranges work |
| 34 | Sat 30 Jan | Analytics page, notification bell, audit log viewer | All three use real data |
| 35 | Sun 31 Jan | Review and catch-up | **Feature freeze** |

## Week 6: Harden and ship (1 to 7 Feb)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 36 | Mon 1 Feb | Rate limits, security headers, CORS, secrets and validation review | Security checklist passed |
| 37 | Tue 2 Feb | Unit and integration tests for auth, roles, incidents | Critical paths covered in CI |
| 38 | Wed 3 Feb | One end-to-end test, manual test cases, bug fixes | Main demo flow passes |
| 39 | Thu 4 Feb | Responsive layout, dark mode, loading, empty and error states | Usable on a phone |
| 40 | Fri 5 Feb | Swagger, full Docker Compose, deploy pipeline | New machine can run it from the README |
| 41 | Sat 6 Feb | Production release, migrations, logs, database backup | Full flow works on the live site |
| 42 | Sun 7 Feb | README, screenshots, 2 to 3 minute demo video | **Project can be shown to recruiters** |

## Buffer and submission (8 to 10 Feb)

| Day | Date | Work | Done when |
| --- | --- | --- | --- |
| 43 | Mon 8 Feb | Fix remaining bugs | No known demo-breaking bug |
| 44 | Tue 9 Feb | Final year report and slides | Draft ready for your guide |
| 45 | Wed 10 Feb | Resume bullets, viva and interview practice | You can explain every design decision |

## Lifecycle outputs for your report

| Phase | What to keep |
| --- | --- |
| Requirements | SRS, use cases, scope table |
| Design | Architecture, ER and sequence diagrams, API contract, wireframes |
| Implementation | Git history, pull requests, decision log |
| Testing | Test cases, results, bug list |
| Deployment | Deployment diagram, pipeline, live link |
| Maintenance | Logs, backup steps, known limits, future work |

Check your college’s report format in week 1, so you collect the right material from the start.

## Hosting

- **Web:** Vercel.
- **Database:** Neon free Postgres. Render’s free Postgres expires after 30 days.
- **API and worker:** Render has no free background worker. For a free demo, start both inside one free web service using an environment switch, while keeping the code separate. A free service sleeps after 15 minutes without traffic, which stops checks, so ping it regularly or pay for an always-on host.
- **Redis:** BullMQ sends commands even when idle, so check the command and memory limits of any free plan before choosing it.
- **Email:** confirm your provider can send to other people’s addresses without your own domain.

## Daily routine

1. Spend 15 minutes choosing the day’s task and reading what it needs.
2. Build for 3 to 4 hours.
3. Test what you built.
4. Commit, push, and write 3 lines in the decision log: done, problem, next.

If you use AI to write code, make sure you can explain each part yourself. Interviewers will ask.
