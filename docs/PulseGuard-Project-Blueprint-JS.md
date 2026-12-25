# PulseGuard — Multi-Tenant Uptime Monitoring & Incident Management Platform

*A production-grade SaaS clone of the "UptimeRobot + StatusPage.io + PagerDuty" category, scoped for a solo 6–8 week build. Stack: **React (JavaScript, Vite) + Express (JavaScript) + PostgreSQL + Redis**.*

---

## 1. The Idea

PulseGuard is a multi-tenant SaaS platform where organizations register their websites, APIs, and services as "monitors." A background worker fleet continuously pings these endpoints on a schedule, detects downtime, opens incidents automatically, notifies the right people (email/webhook/Slack), tracks SLA/uptime history, and publishes a public status page — just like real companies do internally to keep customers informed during outages.

**Real-world problem it solves:** Every company with a website or API needs to know immediately when something breaks, needs a paper trail of what happened (for postmortems and SLAs), and needs a way to communicate status to customers without an engineer manually tweeting "we're aware of the issue." Small teams and indie SaaS founders can't afford $50–200/mo tools like Better Stack or PagerDuty — this is that product, built by you.

This is fundamentally different from CRUD-heavy student projects because the core of the app isn't "user submits form, admin approves" — it's a background job system reacting to real-world state changes and pushing live updates to clients, which is exactly the kind of system design problem asked about in SDE internship interviews.

---

## 2. Why Recruiters Will Like It

- It maps to a real product category (StatusPage, PagerDuty, Better Uptime, Datadog Synthetics) — interviewers instantly understand the problem space, so you can go deep instead of explaining the domain.
- It forces you to reason about distributed-systems concerns most student projects never touch: scheduled background jobs, idempotency, retries, race conditions between concurrent health checks, and eventual consistency between the worker and the API.
- It demonstrates multi-tenancy — a genuinely advanced backend concept (data isolation per organization, role scoping) that's rarely seen below senior-engineer portfolios.
- It has a real-time story (WebSockets pushing live monitor status) instead of just polling a REST API.
- It's demo-able in 60 seconds: pull up the dashboard, kill a test server, watch the monitor flip red, an incident open, a notification fire, and the public status page update live. That's a killer interview/demo moment.
- It naturally justifies every "advanced" bullet point on your resume (Redis queues, WebSockets, Docker multi-service orchestration, RBAC, audit logs) because the product genuinely needs them — not because you bolted them on artificially.

---

## 3. Complete Feature List

**Auth & Identity**
- JWT access + refresh token auth, httpOnly cookies
- Email verification (required before creating monitors)
- Forgot/reset password flow
- Role-based access control scoped per organization: Owner, Admin, Member, Viewer
- Multi-tenant: one user can belong to multiple organizations, switch context

**Core Monitoring**
- Create monitors (HTTP/HTTPS, keyword match, ping/TCP)
- Configurable check interval (30s / 1min / 5min)
- Background worker performs checks, records response time + status code
- Automatic incident creation on N consecutive failures (avoids false positives)
- Automatic incident resolution when service recovers
- Manual incident creation (for planned maintenance)
- Incident timeline with status updates (Investigating → Identified → Monitoring → Resolved)

**Notifications**
- Email notifications on incident open/resolve
- In-app real-time notifications (WebSocket)
- Webhook notifications (generic + Slack-formatted)
- Per-user notification preferences

**Dashboards**
- Org Admin Dashboard: manage monitors, team members, roles, notification channels
- Analytics Dashboard: uptime % (24h/7d/30d/90d), avg response time trend chart, incident count, MTTR (mean time to resolve)
- Public Status Page (no login) per organization, live-updating via WebSocket

**Operational / Platform**
- Search, filter, and paginate monitors, incidents, and audit logs
- File upload (org logo, incident postmortem attachments) via Cloudinary/S3
- Audit log of every sensitive action (role change, monitor deleted, notification channel added)
- Swagger/OpenAPI docs at `/api/docs`
- Rate limiting (per-IP and per-user, Redis-backed)
- Centralized input validation (Zod, used at runtime — see note below) on every route
- Structured logging (Winston/Pino) with request IDs
- Centralized error handling middleware with custom error classes
- Dark mode, fully responsive UI
- Unit + integration tests (Jest/Vitest + Supertest)
- CI/CD via GitHub Actions (lint → test → build → deploy)
- Full Docker Compose setup (client, server, worker, redis, postgres)

> **Note on JavaScript + Zod:** since the project no longer uses TypeScript, Zod schemas become your *only* source of validation and structure — they replace both the compile-time types and the runtime checks. Define each Zod schema once in `packages/shared`, and infer no static types from it (there's nothing to infer them into); instead treat the schema itself as the contract client, server, and worker all import and call `.parse()`/`.safeParse()` against. JSDoc `@typedef` comments (see below) are optional but recommended for editor autocomplete.

---

## 4. Database Schema — PostgreSQL

*(Unchanged by the JS/React switch — the schema lives in Postgres regardless of what language queries it.)*

**Why Postgres over MongoDB:** this domain is inherently relational — organizations have many users through a join table with roles, monitors belong to one org, incidents belong to one monitor and have many status updates, audit logs reference users and orgs. You need transactional integrity (e.g., "create incident + notification" must not partially fail) and relational queries (uptime % over time ranges, joins across monitors/incidents/orgs for analytics). Postgres's native support for enums, foreign keys, and window functions (for uptime % calculations) is a much better fit than a document store here.

```sql
-- Organizations (tenants)
organizations (
  id UUID PK,
  name VARCHAR NOT NULL,
  slug VARCHAR UNIQUE NOT NULL, -- used in public status page URL
  logo_url TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Users
users (
  id UUID PK,
  email VARCHAR UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name VARCHAR NOT NULL,
  is_email_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Membership (many-to-many, org <-> user, with role)
memberships (
  id UUID PK,
  org_id UUID FK -> organizations.id,
  user_id UUID FK -> users.id,
  role ENUM('owner','admin','member','viewer') NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(org_id, user_id)
)

-- Monitors
monitors (
  id UUID PK,
  org_id UUID FK -> organizations.id,
  name VARCHAR NOT NULL,
  url TEXT NOT NULL,
  type ENUM('http','keyword','ping') DEFAULT 'http',
  interval_seconds INT DEFAULT 60,
  is_active BOOLEAN DEFAULT true,
  current_status ENUM('up','down','paused','unknown') DEFAULT 'unknown',
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Every single check result (append-only, used for uptime % + charts)
monitor_checks (
  id UUID PK,
  monitor_id UUID FK -> monitors.id,
  status ENUM('up','down') NOT NULL,
  response_time_ms INT,
  status_code INT,
  checked_at TIMESTAMPTZ DEFAULT now()
)
-- Indexed on (monitor_id, checked_at) for fast range queries

-- Incidents
incidents (
  id UUID PK,
  monitor_id UUID FK -> monitors.id,
  org_id UUID FK -> organizations.id,
  title VARCHAR NOT NULL,
  status ENUM('investigating','identified','monitoring','resolved') DEFAULT 'investigating',
  started_at TIMESTAMPTZ DEFAULT now(),
  resolved_at TIMESTAMPTZ,
  is_manual BOOLEAN DEFAULT false
)

-- Incident timeline updates
incident_updates (
  id UUID PK,
  incident_id UUID FK -> incidents.id,
  author_id UUID FK -> users.id NULLABLE, -- null if system-generated
  message TEXT NOT NULL,
  status ENUM('investigating','identified','monitoring','resolved') NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Notification channels per org
notification_channels (
  id UUID PK,
  org_id UUID FK -> organizations.id,
  type ENUM('email','webhook','slack') NOT NULL,
  target TEXT NOT NULL, -- email address or webhook URL
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- In-app notifications (per user)
notifications (
  id UUID PK,
  user_id UUID FK -> users.id,
  org_id UUID FK -> organizations.id,
  type VARCHAR NOT NULL,
  message TEXT NOT NULL,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Audit logs
audit_logs (
  id UUID PK,
  org_id UUID FK -> organizations.id,
  actor_id UUID FK -> users.id,
  action VARCHAR NOT NULL, -- e.g. "monitor.deleted", "member.role_changed"
  target_type VARCHAR,
  target_id UUID,
  metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT now()
)

-- Password reset / email verification tokens
auth_tokens (
  id UUID PK,
  user_id UUID FK -> users.id,
  token_hash TEXT NOT NULL,
  type ENUM('email_verify','password_reset') NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  used BOOLEAN DEFAULT false
)
```

*Use Prisma or Drizzle as the ORM/query builder — both work fine in plain JS. Prisma's generated client is untyped-but-still-autocompletable in JS via JSDoc; Drizzle works nearly identically in JS as in TS, just without the compile-time inference.*

---

## 5. API Endpoints (REST)

*(Identical to the original — the API surface doesn't change with the language.)*

**Auth**
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout
GET    /api/auth/verify-email/:token
POST   /api/auth/forgot-password
POST   /api/auth/reset-password/:token
GET    /api/auth/me
```

**Organizations**
```
POST   /api/orgs                       (create org, creator becomes owner)
GET    /api/orgs                       (orgs the user belongs to)
GET    /api/orgs/:orgId
PATCH  /api/orgs/:orgId                (owner/admin only)
POST   /api/orgs/:orgId/logo           (file upload)
```

**Members**
```
GET    /api/orgs/:orgId/members?search=&page=&limit=
POST   /api/orgs/:orgId/members/invite
PATCH  /api/orgs/:orgId/members/:userId/role
DELETE /api/orgs/:orgId/members/:userId
```

**Monitors**
```
POST   /api/orgs/:orgId/monitors
GET    /api/orgs/:orgId/monitors?status=&search=&page=&limit=
GET    /api/orgs/:orgId/monitors/:id
PATCH  /api/orgs/:orgId/monitors/:id
DELETE /api/orgs/:orgId/monitors/:id
GET    /api/orgs/:orgId/monitors/:id/checks?range=24h|7d|30d
GET    /api/orgs/:orgId/monitors/:id/uptime?range=24h|7d|30d|90d
```

**Incidents**
```
GET    /api/orgs/:orgId/incidents?status=&page=&limit=
GET    /api/orgs/:orgId/incidents/:id
POST   /api/orgs/:orgId/incidents               (manual incident)
POST   /api/orgs/:orgId/incidents/:id/updates
PATCH  /api/orgs/:orgId/incidents/:id/resolve
```

**Notification Channels**
```
GET    /api/orgs/:orgId/channels
POST   /api/orgs/:orgId/channels
DELETE /api/orgs/:orgId/channels/:id
```

**In-app Notifications**
```
GET    /api/notifications?page=&limit=
PATCH  /api/notifications/:id/read
PATCH  /api/notifications/read-all
```

**Analytics**
```
GET    /api/orgs/:orgId/analytics/overview
GET    /api/orgs/:orgId/analytics/response-time?range=
```

**Audit Logs**
```
GET    /api/orgs/:orgId/audit-logs?search=&page=&limit=
```

**Public (no auth)**
```
GET    /api/public/status/:orgSlug
```

**Docs**
```
GET    /api/docs   (Swagger UI)
```

---

## 6. Folder Structure (Monorepo, JavaScript)

```
pulseguard/
├── apps/
│   ├── client/                    # React + JavaScript + Vite + Tailwind
│   │   ├── src/
│   │   │   ├── api/               # axios client + API call wrappers
│   │   │   ├── components/        # .jsx files
│   │   │   ├── features/          # auth, monitors, incidents, analytics, orgs
│   │   │   ├── hooks/
│   │   │   ├── layouts/
│   │   │   ├── context/           # AuthContext, OrgContext, SocketContext
│   │   │   ├── pages/
│   │   │   ├── routes/
│   │   │   └── types/             # JSDoc @typedef files (.js) — optional, editor-only
│   │   ├── jsconfig.json          # enables JS intellisense/path aliases in VS Code
│   │   └── vite.config.js
│   │
│   ├── server/                    # Express + JavaScript API
│   │   ├── src/
│   │   │   ├── config/            # env, db, redis, swagger
│   │   │   ├── modules/
│   │   │   │   ├── auth/          # controller, service, routes, validation
│   │   │   │   ├── organizations/
│   │   │   │   ├── monitors/
│   │   │   │   ├── incidents/
│   │   │   │   ├── notifications/
│   │   │   │   └── audit-logs/
│   │   │   ├── middleware/        # auth, rbac, rateLimit, errorHandler, validate
│   │   │   ├── sockets/           # websocket gateway
│   │   │   ├── utils/
│   │   │   └── app.js
│   │   └── tests/
│   │
│   └── worker/                    # Background job runner (BullMQ), JavaScript
│       ├── src/
│       │   ├── jobs/              # runHealthCheck.js, sendNotification.js
│       │   ├── queues/
│       │   └── index.js
│
├── packages/
│   └── shared/                    # shared Zod schemas + constants (plain JS,
│                                   # no shared "types" package needed since
│                                   # there's nothing to compile — schemas ARE the contract)
│
├── docker-compose.yml
├── .github/workflows/ci-cd.yml
└── README.md
```

**What actually changes vs. the TypeScript version:**
- No `tsconfig.json`, no `tsc` build step, no `.ts`/`.tsx` — everything is `.js`/`.jsx`.
- No `packages/shared/types` — Zod schemas in `packages/shared/schemas` are the single source of truth for shape *and* validation, imported directly by client, server, and worker.
- Add a `jsconfig.json` in the client (and optionally server) so VS Code still gives you path-alias resolution and autocomplete without a type checker.
- Where you'd have written an `interface` or `type`, use a JSDoc `@typedef` comment instead if you want hover-documentation — purely optional, zero build impact:
  ```js
  /**
   * @typedef {Object} Monitor
   * @property {string} id
   * @property {string} name
   * @property {'http'|'keyword'|'ping'} type
   * @property {number} intervalSeconds
   */
  ```
- Babel or plain esbuild/Vite handles JSX transform — no TS compiler in the pipeline at all.

---

## 7. System Design Diagram

```
flowchart LR
subgraph Client
  A[React SPA - JavaScript/Vite]
end
subgraph Edge
  B[Vercel CDN]
end
subgraph Backend[Render/Railway]
  C[Express API - JavaScript]
  D[WebSocket Gateway]
  E[Worker Service - BullMQ]
end
subgraph Data
  F[(PostgreSQL)]
  G[(Redis - Queue + Cache + Rate Limit)]
end
subgraph External
  H[Target Websites/APIs being monitored]
  I[Email Provider - SMTP/Resend]
  J[Cloudinary/S3]
  K[Slack/Webhook endpoints]
end

A -->|HTTPS| B --> C
A <-->|WebSocket| D
C -->|reads/writes| F
C -->|cache, rate-limit counters| G
C -->|enqueue check jobs| G
E -->|dequeue jobs| G
E -->|periodic HTTP checks| H
E -->|write check results / open incidents| F
E -->|publish event| D
D -->|push live status| A
C -->|send email| I
C -->|upload logo/attachments| J
C -->|fire webhook| K
```

**Flow of a single incident (the core of the system):**
1. Worker's scheduler enqueues a "check monitor X" job in Redis (BullMQ) every `interval_seconds`.
2. A worker process picks up the job, pings the target URL, records a row in `monitor_checks`.
3. If N consecutive failures are detected, the worker opens an incident, updates `monitor.current_status = down`.
4. Worker publishes an event to Redis pub/sub → WebSocket gateway on the API broadcasts to all connected dashboard clients in that org room, and to the public status page room.
5. API enqueues notification jobs (email/webhook) for the org's active channels.
6. When the monitor recovers, the same pipeline runs in reverse and auto-resolves the incident.

---

## 8. ER Diagram

```
erDiagram
ORGANIZATIONS ||--o{ MEMBERSHIPS : has
USERS ||--o{ MEMBERSHIPS : has
ORGANIZATIONS ||--o{ MONITORS : owns
MONITORS ||--o{ MONITOR_CHECKS : produces
MONITORS ||--o{ INCIDENTS : triggers
INCIDENTS ||--o{ INCIDENT_UPDATES : has
USERS ||--o{ INCIDENT_UPDATES : authors
ORGANIZATIONS ||--o{ NOTIFICATION_CHANNELS : configures
USERS ||--o{ NOTIFICATIONS : receives
ORGANIZATIONS ||--o{ AUDIT_LOGS : logs
USERS ||--o{ AUDIT_LOGS : performs
USERS ||--o{ AUTH_TOKENS : owns
```

---

## 9. Low-Level Design (key modules)

**AuthService** — `register()`, `login()`, `refreshToken()`, `verifyEmail()`, `resetPassword()`. Passwords hashed with bcrypt (cost 12); refresh tokens stored hashed, rotated on use.

**RBAC Middleware** — `requireRole(orgId, [...allowedRoles])` — resolves membership from `req.user.id` + `req.params.orgId`, attaches `req.membership`, 403s if role not permitted. Every org-scoped route runs this before the controller. In JS, document the shape you attach to `req` with a JSDoc comment above the middleware so editors autocomplete `req.membership.role`.

**MonitorService** — `createMonitor()` validates URL reachability format (via a Zod schema), persists, schedules recurring job in BullMQ using monitor ID as repeatable-job key. `pauseMonitor()` removes the repeatable job without deleting history.

**HealthCheckJob (worker)** — Idempotent: uses a Redis lock per monitor ID during execution to prevent overlapping runs if a check takes longer than the interval. On failure: increments a `consecutive_failures` counter in Redis; only opens an incident once a threshold (e.g., 2) is crossed, to avoid flapping/false positives from a single transient network blip.

**IncidentService** — `openIncident()` — transactional: insert incident + first incident_update + update monitor status in a single DB transaction. `resolveIncident()` — same transactional pattern, plus computes duration for MTTR analytics.

**NotificationDispatcher** — Strategy pattern implemented as plain JS classes/factory functions: `EmailNotifier`, `WebhookNotifier`, `SlackNotifier` all implement a common `send(payload)` method, dispatched per active channel type. Failures are retried with exponential backoff (BullMQ built-in retry) and logged, never block the main incident flow.

**AuditLogger** — A single `logAction(actorId, orgId, action, target, metadata)` helper called from service-layer mutations (not controllers), so every meaningful state change is logged in exactly one place per action.

**Error Handling** — Custom error classes (`NotFoundError`, `ForbiddenError`, `ValidationError`, `ConflictError`) extending a base `AppError` (with a `statusCode` property) using plain JS `class ... extends`. One centralized Express error-handling middleware maps these to consistent JSON error responses and logs with request ID via Pino.

```js
// Example: plain-JS error class hierarchy (no TS needed for this pattern)
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.name = this.constructor.name;
  }
}

class NotFoundError extends AppError {
  constructor(message = 'Resource not found') {
    super(message, 404);
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(message, 403);
  }
}
```

---

## 10. UI Pages

- Landing / marketing page
- Login / Register / Verify email / Forgot / Reset password
- Org switcher + Create organization
- Dashboard (overview: monitor grid with live status dots)
- Monitor detail (response time chart, uptime %, check history table with pagination)
- Create/Edit monitor form
- Incidents list (filter by status, search)
- Incident detail (timeline view)
- Analytics dashboard (uptime trends, MTTR, incident frequency charts)
- Team management (invite, change role, remove — admin/owner only)
- Notification channels settings
- Audit log viewer (search + pagination)
- In-app notifications panel (bell dropdown, WebSocket-driven)
- Public status page (no auth, org's branded page)
- 404 / 403 pages
- Dark mode toggle available globally

All pages are plain `.jsx` function components using hooks (`useState`, `useEffect`, `useContext`); prop validation via `prop-types` if you want runtime prop checking without TypeScript.

---

## 11. Step-by-Step Roadmap (6–8 Weeks)

**Week 1 — Foundations**
Repo setup (monorepo, ESLint/Prettier configured for JS + JSX, no `@typescript-eslint`), Postgres schema + migrations (Prisma or Drizzle), Docker Compose skeleton (postgres, redis), Express app scaffold with error handling + logging middleware.

**Week 2 — Auth & Multi-tenancy**
Register/login/JWT (access + refresh), email verification, password reset, organizations + memberships + RBAC middleware, Swagger setup started alongside each route (Swagger/OpenAPI JSDoc comments work great in plain JS via `swagger-jsdoc`).

**Week 3 — Monitors + Worker**
Monitor CRUD, BullMQ integration, worker service performing scheduled HTTP checks, `monitor_checks` writes, Redis lock for idempotency.

**Week 4 — Incidents + Notifications**
Auto incident creation/resolution logic, incident timeline updates, email notifications (Resend/Nodemailer), webhook/Slack notifier, in-app notifications.

**Week 5 — Real-time + Analytics**
WebSocket gateway (Socket.IO), live dashboard updates, public status page, analytics endpoints (uptime %, MTTR, response time trend queries using SQL window functions).

**Week 6 — Frontend Polish**
Full React (JSX) UI for all pages above, Tailwind + dark mode, charts (Recharts), search/filter/pagination on all list views, file upload (Cloudinary) for org logo.

**Week 7 — Hardening**
Rate limiting (Redis-backed), input validation everywhere (Zod), audit logging wired into every mutation, unit + integration tests for core services (Jest/Vitest + Supertest, run against plain JS — no `ts-jest` needed), security pass (helmet, CORS, secrets review).

**Week 8 — Ship**
CI/CD pipeline (GitHub Actions: lint → test → build → deploy — no `tsc` compile step, just Vite build for the client), deploy client to Vercel, server + worker + redis to Railway/Render, final README + demo video + polish.

---

## 12. Git Commit Plan

Use Conventional Commits on a `main` + `dev` + feature-branch flow (`feat/monitor-crud`, `feat/websocket-gateway`, etc.), merged via PRs into `dev`, then `dev` → `main` at the end of each week.

Example commit sequence for Week 2:
```
feat(auth): add user registration with email verification
feat(auth): add login + JWT access/refresh token issuance
feat(auth): add password reset flow
feat(orgs): add organization creation and membership model
feat(rbac): add role-based access middleware
docs(swagger): document auth and org endpoints
test(auth): add unit tests for AuthService
```

Keep commits scoped to one logical change; this history itself becomes something you can walk an interviewer through.

---

## 13. Deployment Guide

**Local development**
```bash
docker compose up -d          # postgres + redis
pnpm --filter server dev
pnpm --filter worker dev
pnpm --filter client dev
```

**Production**
- Client (React + JavaScript, built with Vite) → Vercel, environment variable `VITE_API_URL` pointing to the deployed API.
- API (Express, JavaScript) → Railway or Render web service; env vars for `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `SMTP_*`, `CLOUDINARY_*`.
- Worker → separate Railway/Render worker service (not web-facing) running the same codebase's worker entrypoint, sharing the same `REDIS_URL` and `DATABASE_URL`.
- Postgres → Railway/Render managed Postgres, or Neon/Supabase free tier.
- Redis → Railway/Render managed Redis, or Upstash free tier.
- Run DB migrations as a release step in CI before deploying the API.
- Use separate `.env` per environment; never commit secrets — provide a `.env.example`.

**CI/CD (GitHub Actions)**
```yaml
on: push to main/dev
jobs:
  - lint            # ESLint only — no type-check step
  - test            # spins up postgres+redis service containers, runs integration tests
  - build           # client (vite build) + server/worker (just install, no compile)
  - deploy          # trigger Vercel + Railway/Render deploy hooks on main only
```

---

## 14. Resume Bullet Points

- Designed and built PulseGuard, a multi-tenant SaaS uptime-monitoring and incident-management platform (React, JavaScript, Node.js, PostgreSQL, Redis, Docker) supporting role-based access across organizations.
- Architected a background job pipeline using BullMQ + Redis to run scheduled health checks, with idempotency locks and automatic incident detection/resolution based on consecutive failure thresholds.
- Implemented real-time status propagation via WebSockets, pushing live monitor and incident state to authenticated dashboards and public status pages.
- Built a role-based access control system (Owner/Admin/Member/Viewer) scoped per tenant, backed by an audit log capturing every sensitive state change.
- Designed a relational schema and analytics queries (SQL window functions) to compute uptime percentage, MTTR, and response-time trends across configurable time ranges.
- Hardened the API with Redis-backed rate limiting, centralized Zod validation, structured logging, and a custom error-handling layer; documented all endpoints with Swagger/OpenAPI.
- Containerized the full stack (API, worker, client, Postgres, Redis) with Docker Compose and shipped a GitHub Actions CI/CD pipeline deploying to Vercel and Railway/Render.

---

## 15. Interview Questions Based on This Project

**System Design**
- How do you prevent two worker instances from double-checking the same monitor at the same time?
- How would you scale this to 100,000 monitors? What changes at the database and queue layer?
- Why did you choose a message queue (BullMQ/Redis) instead of a simple `setInterval` loop for scheduling checks?
- How does your system stay consistent if the WebSocket gateway goes down mid-incident?

**Backend / Database**
- Why Postgres over MongoDB for this domain? Where would a document store have actually hurt you?
- Walk me through the transaction boundaries when an incident opens — what could go wrong if it weren't atomic?
- How do you compute uptime percentage efficiently over 90 days without scanning every row?
- How is multi-tenancy enforced — could a user from Org A ever see Org B's data? Show me the exact code path that prevents it.

**Security**
- Where do you store refresh tokens, and how do you handle token theft/rotation?
- How does your rate limiter distinguish between a legitimate burst and abuse?
- What's your threat model for the public status page endpoint, since it's unauthenticated?

**Frontend / Real-time**
- How do you avoid stale UI state when a WebSocket reconnects after a dropped connection?
- Why did you choose Socket.IO/WebSockets over polling here, and what's the tradeoff?

**JavaScript-specific (since there's no TypeScript safety net)**
- Without compile-time types, how do you catch a shape mismatch between what the API returns and what the frontend expects before it hits production?
- Where do you rely on Zod at runtime to do the job a type system would normally do at compile time — and where are the gaps?
- How do you keep a large JS codebase navigable for a second engineer without types — naming conventions, JSDoc, folder structure?

**Product / Prioritization**
- If you had one more week, what would you build next and why?
- What's the hardest bug you hit building the health-check worker, and how did you debug it?

---

## 16. Advanced Features to Stand Out From 99% of Student Projects

- **SLA reporting:** auto-generate a monthly uptime/SLA PDF report per org (ties in your PDF/file-generation skills).
- **On-call scheduling:** rotate which team member gets notified first, escalate to the next person if unacknowledged within N minutes.
- **Maintenance windows:** schedule planned downtime that suppresses incident creation/notifications.
- **Multi-region checks:** run health checks from more than one worker/region and flag "down for some regions" vs. fully down.
- **Incident postmortem editor:** rich-text postmortem doc attached to resolved incidents, exportable as PDF.
- **API keys for programmatic monitor creation:** lets power users manage monitors via your own public API — a nice "developer platform" angle.
- **Subscription/plan gating (even if fake billing):** free tier = 5 monitors, paid tier = 50 — demonstrates you can reason about SaaS business logic, not just CRUD.
- **Synthetic browser checks (stretch):** use Playwright in the worker to check that a page actually renders correctly, not just returns 200.

Build this incrementally, commit often, and keep a running "engineering decisions" log in your README — recruiters and interviewers respond strongly to candidates who can explain why, not just what.

---

## Appendix: What Changed From the Original TypeScript/React Blueprint

The original document already used React (with Vite) rather than Next.js on the client — that part carries over unchanged. The real conversion here is **TypeScript → JavaScript**:

| Area | Original | This version |
|---|---|---|
| Client | React + TS + Tailwind, `.tsx` files | React + JS + Tailwind, `.jsx` files |
| Server | Express + TS | Express + JS |
| Worker | TS | JS |
| Shared package | `packages/shared` — shared TS types + Zod schemas | `packages/shared` — Zod schemas only (schemas *are* the contract) |
| Type checking | `tsc` compile step in CI | None — ESLint only, no type-check job |
| Editor support | Native TS inference | Optional JSDoc `@typedef` comments + `jsconfig.json` |
| Error classes | TS classes extending typed `AppError` | Plain JS classes extending `AppError`, same behavior |
| Testing | Jest/Vitest + `ts-jest` | Jest/Vitest running directly against JS, no transpile step |
| Resume bullets / interview questions | Mentioned TypeScript | Mention JavaScript; added a short JS-specific interview section on how you compensate for the lack of static types |
