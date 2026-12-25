# PulseGuard — Multi-Tenant Uptime Monitoring & Incident Management Platform

*A SaaS platform in the "UptimeRobot + StatusPage.io + PagerDuty" category, scoped for a solo 8-week build. Stack: **Next.js (TypeScript) + Express (TypeScript) + PostgreSQL + Redis**.*

---

## 1. The Idea

PulseGuard is a multi-tenant SaaS platform where organizations register their websites, APIs and services as "monitors." A background worker checks these endpoints on a schedule, detects downtime, opens incidents automatically, notifies the right people (email, webhook, Slack), tracks uptime history and publishes a public status page.

**Problem it solves:** Anyone running a website or API needs to know quickly when it breaks, needs a record of what happened (for postmortems and SLAs), and needs a way to tell customers without someone posting updates by hand. PulseGuard targets small teams and indie founders who want this without paying for large commercial tools.

The core of the app is a background job system that reacts to real-world state changes and pushes live updates to clients, which goes well beyond a CRUD project.

---

## 2. Why Recruiters Will Like It

- It maps to a known product category, so interviewers understand the problem quickly.
- It involves distributed-system concerns: scheduled jobs, idempotency, retries, race conditions and eventual consistency between worker and API.
- It demonstrates multi-tenancy: data isolation per organization and role-based access.
- It has a real-time story with WebSockets.
- It can be demonstrated in 60 seconds: stop a test server, watch the monitor turn red, an incident open, an alert arrive and the status page update.
- It shows end-to-end type safety across web, API and worker.

---

## 3. Feature List

**Auth and identity**
- JWT access and refresh tokens in httpOnly cookies, with refresh rotation and CSRF protection
- Email verification (required before creating monitors)
- Forgot and reset password
- Roles per organization: Owner, Admin, Member, Viewer
- One user can belong to several organizations and switch between them

**Core monitoring**
- Monitors: HTTP/HTTPS, keyword match, TCP
- Check interval: 30s, 1min or 5min
- Worker records status, status code and response time
- Incident opens after 2 consecutive failures and resolves after 2 consecutive successes
- Manual incidents for planned maintenance
- Timeline: Investigating → Identified → Monitoring → Resolved

**Notifications**
- Email on incident open and resolve
- In-app real-time notifications
- Webhook notifications (generic and Slack format)
- Per-user preferences

**Dashboards**
- Management of monitors, team, roles and channels
- Analytics: uptime % (24h/7d/30d/90d), response time trend, incident count, MTTR
- Public status page per organization, live-updating

**Platform**
- Search, filter and pagination for monitors, incidents and audit logs
- Logo and postmortem attachment upload (Cloudinary or S3)
- Audit log of sensitive actions
- Swagger/OpenAPI docs at `/api/docs`
- Redis-backed rate limiting
- Zod validation on every route, job and environment variable
- Structured logging (Pino) with request IDs
- Central error handling with custom error classes
- Dark mode and responsive UI
- Unit, integration and end-to-end tests
- GitHub Actions CI/CD and Docker Compose

### Scope

- **Must have:** auth, organizations and roles, HTTP monitors, worker, automatic incidents, email and webhook alerts, live dashboard, public status page, uptime analytics, tests, deployment.
- **Cut first if behind:** TCP checks, logo upload, Slack formatting, notification preferences, dark mode.

---

## 4. Technical Decisions

| Area | Decision | Reason |
|---|---|---|
| Frontend | Next.js 16, App Router, TypeScript, Tailwind | Server rendering for public pages, client components for live views |
| Backend | Separate Express API in TypeScript | Worker and WebSockets need long-running processes |
| Auth | Own JWT auth in Express | One source of truth for identity |
| Cookies | Next.js rewrites `/api/*` to Express | Cookies stay first-party |
| Live updates | Socket.IO connects directly to Express with a short-lived ticket | No reliance on proxying WebSockets through Next.js |
| ORM | Drizzle | Types come from the schema; readable SQL migrations |
| Scheduling | BullMQ Job Schedulers | One schedule per monitor |

`proxy.ts` in Next.js is used only for redirects. Express checks every permission.

### TypeScript rules

- `strict: true`; avoid `any` and use `unknown` for untrusted data.
- Zod schemas live in `packages/shared`; derive types with `z.infer`.
- Share job payload and socket event types between API, worker and web.
- Types disappear at runtime, so validate all external input with Zod.

```ts
import { z } from 'zod';

export const createMonitorSchema = z.object({
  name: z.string().min(1).max(100),
  url: z.string().url(),
  type: z.enum(['http', 'keyword', 'tcp']).default('http'),
  intervalSeconds: z.union([z.literal(30), z.literal(60), z.literal(300)]).default(60),
  keyword: z.string().optional(),
  port: z.number().int().min(1).max(65535).optional(),
  timeoutMs: z.number().int().min(1000).max(30000).default(10000),
});

export type CreateMonitorInput = z.infer<typeof createMonitorSchema>;
```

---

## 5. Database Schema (PostgreSQL)

**Why PostgreSQL:** the data is relational, opening an incident must be transactional, and analytics needs joins and window functions.

```sql
organizations (
  id UUID PK, name VARCHAR NOT NULL, slug VARCHAR UNIQUE NOT NULL,
  logo_url TEXT, created_at TIMESTAMPTZ DEFAULT now()
)

users (
  id UUID PK, email VARCHAR UNIQUE NOT NULL, password_hash TEXT NOT NULL,
  name VARCHAR NOT NULL, is_email_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
)

memberships (
  id UUID PK, org_id UUID FK, user_id UUID FK,
  role ENUM('owner','admin','member','viewer') NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(org_id, user_id)
)

invites (
  id UUID PK, org_id UUID FK, email VARCHAR NOT NULL,
  role ENUM('admin','member','viewer') NOT NULL,
  token_hash TEXT NOT NULL, expires_at TIMESTAMPTZ NOT NULL,
  accepted_at TIMESTAMPTZ
)

refresh_tokens (
  id UUID PK, user_id UUID FK, token_hash TEXT NOT NULL,
  family_id UUID NOT NULL, expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ
)

auth_tokens (
  id UUID PK, user_id UUID FK, token_hash TEXT NOT NULL,
  type ENUM('email_verify','password_reset') NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL, used BOOLEAN DEFAULT false
)

monitors (
  id UUID PK, org_id UUID FK, name VARCHAR NOT NULL, url TEXT NOT NULL,
  type ENUM('http','keyword','tcp') DEFAULT 'http',
  keyword TEXT, port INT, timeout_ms INT DEFAULT 10000,
  interval_seconds INT DEFAULT 60, is_active BOOLEAN DEFAULT true,
  current_status ENUM('up','down','paused','unknown') DEFAULT 'unknown',
  created_at TIMESTAMPTZ DEFAULT now()
)

monitor_checks (
  id UUID PK, monitor_id UUID FK,
  status ENUM('up','down') NOT NULL,
  response_time_ms INT, status_code INT,
  checked_at TIMESTAMPTZ DEFAULT now()
)
-- INDEX (monitor_id, checked_at); raw rows kept for a limited period

monitor_daily_stats (
  monitor_id UUID FK, day DATE,
  total_checks INT, up_checks INT, avg_response_ms INT,
  PRIMARY KEY (monitor_id, day)
)

incidents (
  id UUID PK, monitor_id UUID FK, org_id UUID FK, title VARCHAR NOT NULL,
  status ENUM('investigating','identified','monitoring','resolved') DEFAULT 'investigating',
  started_at TIMESTAMPTZ DEFAULT now(), resolved_at TIMESTAMPTZ,
  is_manual BOOLEAN DEFAULT false
)
-- UNIQUE INDEX (monitor_id) WHERE resolved_at IS NULL AND is_manual = false

incident_updates (
  id UUID PK, incident_id UUID FK, author_id UUID FK NULL,
  message TEXT NOT NULL,
  status ENUM('investigating','identified','monitoring','resolved') NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
)

notification_channels (
  id UUID PK, org_id UUID FK,
  type ENUM('email','webhook','slack') NOT NULL,
  target TEXT NOT NULL, is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now()
)

notification_preferences (
  user_id UUID FK, org_id UUID FK,
  email_enabled BOOLEAN DEFAULT true, in_app_enabled BOOLEAN DEFAULT true,
  PRIMARY KEY (user_id, org_id)
)

notifications (
  id UUID PK, user_id UUID FK, org_id UUID FK, type VARCHAR NOT NULL,
  message TEXT NOT NULL, is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
)

audit_logs (
  id UUID PK, org_id UUID FK, actor_id UUID FK, action VARCHAR NOT NULL,
  target_type VARCHAR, target_id UUID, metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT now()
)
```

---

## 6. API Endpoints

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
POST   /api/auth/socket-ticket
```

**Organizations and members**
```
POST   /api/orgs
GET    /api/orgs
GET    /api/orgs/:orgId
PATCH  /api/orgs/:orgId
POST   /api/orgs/:orgId/logo
GET    /api/orgs/:orgId/members?search=&page=&limit=
POST   /api/orgs/:orgId/members/invite
POST   /api/invites/:token/accept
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
POST   /api/orgs/:orgId/incidents
POST   /api/orgs/:orgId/incidents/:id/updates
PATCH  /api/orgs/:orgId/incidents/:id/resolve
```

**Channels, notifications, analytics, audit, public**
```
GET    /api/orgs/:orgId/channels
POST   /api/orgs/:orgId/channels
DELETE /api/orgs/:orgId/channels/:id
GET    /api/notifications?page=&limit=
PATCH  /api/notifications/:id/read
PATCH  /api/notifications/read-all
GET    /api/orgs/:orgId/analytics/overview
GET    /api/orgs/:orgId/analytics/response-time?range=
GET    /api/orgs/:orgId/audit-logs?search=&page=&limit=
GET    /api/public/status/:orgSlug
GET    /api/docs
```

---

## 7. Folder Structure

```
pulseguard/
├── apps/
│   ├── web/                       # Next.js + TypeScript + Tailwind
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── (marketing)/   # landing page
│   │   │   │   ├── (auth)/        # login, register, reset
│   │   │   │   ├── (dashboard)/   # monitors, incidents, analytics, team
│   │   │   │   └── status/[orgSlug]/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/               # API client, socket client
│   │   │   └── proxy.ts
│   │   ├── next.config.ts
│   │   └── tsconfig.json
│   ├── server/                    # Express API
│   │   ├── src/
│   │   │   ├── config/
│   │   │   ├── modules/           # auth, organizations, monitors, incidents,
│   │   │   │                      # notifications, audit-logs, analytics
│   │   │   ├── middleware/
│   │   │   ├── sockets/
│   │   │   ├── types/             # Express request augmentation
│   │   │   ├── app.ts
│   │   │   └── index.ts
│   │   └── tests/
│   └── worker/                    # BullMQ workers
│       └── src/
│           ├── jobs/              # runHealthCheck.ts, sendNotification.ts
│           ├── queues/
│           └── index.ts
├── packages/
│   ├── shared/                    # Zod schemas, types, constants
│   └── db/                        # Drizzle schema, migrations, client
├── tsconfig.base.json
├── pnpm-workspace.yaml
├── docker-compose.yml
├── .github/workflows/ci-cd.yml
└── README.md
```

---

## 8. System Design

```mermaid
flowchart LR
  A[Browser] -->|HTTPS| B[Next.js on Vercel]
  B -->|rewrite /api| C[Express API]
  A <-->|WebSocket| C
  C --> F[(PostgreSQL)]
  C --> G[(Redis)]
  G -->|jobs| E[Worker]
  E -->|events and notification jobs| G
  G -->|pub/sub| C
  E --> F
  E -->|health checks| H[Monitored targets]
  E --> I[Email provider]
  E --> K[Slack and webhooks]
  C --> J[Cloudinary or S3]
```

**Flow of an incident**
1. A BullMQ Job Scheduler creates a check job every `interval_seconds`.
2. The worker takes a per-monitor lock, checks the target safely and saves the result.
3. After 2 consecutive failures it opens an incident and sets the monitor to `down` in one transaction.
4. The worker publishes an event to Redis; the API forwards it to the organization and status page rooms.
5. The worker queues notification jobs for the active channels, so alerts do not depend on the API.
6. After 2 consecutive successes the incident resolves through the same path.

---

## 9. ER Diagram

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ MEMBERSHIPS : has
  USERS ||--o{ MEMBERSHIPS : has
  ORGANIZATIONS ||--o{ INVITES : sends
  USERS ||--o{ REFRESH_TOKENS : owns
  USERS ||--o{ AUTH_TOKENS : owns
  ORGANIZATIONS ||--o{ MONITORS : owns
  MONITORS ||--o{ MONITOR_CHECKS : produces
  MONITORS ||--o{ MONITOR_DAILY_STATS : summarizes
  MONITORS ||--o{ INCIDENTS : triggers
  INCIDENTS ||--o{ INCIDENT_UPDATES : has
  USERS |o--o{ INCIDENT_UPDATES : authors
  ORGANIZATIONS ||--o{ NOTIFICATION_CHANNELS : configures
  USERS ||--o{ NOTIFICATION_PREFERENCES : sets
  USERS ||--o{ NOTIFICATIONS : receives
  ORGANIZATIONS ||--o{ AUDIT_LOGS : logs
  USERS ||--o{ AUDIT_LOGS : performs
```

---

## 10. Low-Level Design

**AuthService:** `register`, `login`, `refreshToken`, `verifyEmail`, `resetPassword`. bcrypt cost 12; refresh tokens stored hashed and rotated; reuse of an old token revokes the whole family.

**RBAC middleware:** `requireRole(...roles)` loads membership using the user ID and `orgId`, attaches `req.membership` and returns 403 if not allowed. Every query for tenant data also filters by `org_id`.

**MonitorService:** validates input, persists and upserts a job scheduler keyed by monitor ID. Pausing removes the scheduler but keeps history.

**URL safety (SSRF protection):** block localhost, private, link-local and cloud metadata addresses; check the resolved IP and every redirect; limit time and response size. Apply to monitors and webhooks.

**HealthCheckJob:** Redis lock per monitor prevents overlapping runs; failure and success counters stop flapping.

**IncidentService:** `openIncident` and `resolveIncident` run in database transactions; duration feeds MTTR.

**NotificationDispatcher:** `EmailNotifier`, `WebhookNotifier` and `SlackNotifier` implement one interface. Retries use exponential backoff and each event and channel pair has a unique job ID.

```ts
export interface Notifier {
  send(payload: NotificationPayload): Promise<void>;
}
```

**AuditLogger:** `logAction(...)`, called from the service layer.

**Error handling:**

```ts
export class AppError extends Error {
  constructor(message: string, public readonly statusCode = 500) {
    super(message);
    this.name = new.target.name;
  }
}

export class NotFoundError extends AppError {
  constructor(message = 'Resource not found') {
    super(message, 404);
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(message, 403);
  }
}
```

---

## 11. UI Pages

| Page | Route | Rendering |
|---|---|---|
| Landing | `/` | Server |
| Auth pages | `/login`, `/register`, `/verify-email`, `/forgot-password`, `/reset-password` | Client forms |
| Organizations | `/orgs`, `/orgs/new` | Client |
| Dashboard and monitors | `/[orgSlug]/monitors`, `/[orgSlug]/monitors/[id]` | Client, live |
| Incidents | `/[orgSlug]/incidents`, `/[orgSlug]/incidents/[id]` | Client, live |
| Analytics | `/[orgSlug]/analytics` | Client |
| Team, channels, audit log | `/[orgSlug]/settings/...` | Client |
| Public status page | `/status/[orgSlug]` | Server, then live |

Also: notification panel, 404 and 403 pages, and dark mode.

---

## 12. Roadmap (28 December 2026 to 21 February 2027)

Six working days a week, one buffer day.

| Week | Focus | Milestone |
|---|---|---|
| 1 | Requirements, HLD, database, API, LLD, wireframes | Design frozen |
| 2 | Monorepo, strict TypeScript, Docker, Drizzle, Express, Next.js, CI | Green pipeline |
| 3 | Auth, organizations, roles, invites | Secure login |
| 4 | Monitor CRUD, safe checker, BullMQ, worker | Monitoring works |
| 5 | Incidents and notifications | Full incident cycle |
| 6 | WebSockets, status page, analytics, UI completion | Feature complete |
| 7 | Tests, security, load and failure testing | Release candidate |
| 8 | Deployment, README, demo, report | Submitted |

---

## 13. Git Workflow

Use Conventional Commits with `main`, `dev` and feature branches. Merge to `main` at the end of each week.

```
chore: set up pnpm monorepo with strict TypeScript
feat(auth): add registration with email verification
feat(auth): add refresh token rotation
feat(orgs): add membership model and role middleware
test(auth): verify tenant isolation
```

---

## 14. Deployment

**Local**
```bash
docker compose up -d      # postgres, redis, mailpit
pnpm --filter server dev
pnpm --filter worker dev
pnpm --filter web dev
```

**Production**
- Web: Vercel, with `API_URL` for the rewrite and `NEXT_PUBLIC_SOCKET_URL` for the socket.
- API and worker: a small virtual server with Docker Compose, or paid always-on services. Sleeping free services stop monitoring.
- PostgreSQL: managed (for example Neon or Supabase).
- Redis: watch command limits on free plans, because BullMQ uses Redis even when idle.
- Server environment: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `WEB_ORIGIN`, `SMTP_*`, `CLOUDINARY_*`.
- Run migrations before deploying new code. Never commit secrets; provide `.env.example`.

**CI/CD (GitHub Actions)**
```
lint → type check → test (with postgres and redis) → build → deploy (main only)
```

---

## 15. Resume Bullet Points

*Use only the bullets that match what you actually built.*

- Built PulseGuard, a multi-tenant uptime monitoring platform with Next.js, TypeScript, Express, PostgreSQL, Redis and Docker.
- Designed a BullMQ health-check pipeline with per-monitor locks and threshold-based incident detection and recovery.
- Delivered live monitor and incident updates to dashboards and public status pages using WebSockets.
- Implemented role-based access control and audit logging scoped per organization.
- Shared Zod schemas and inferred types across web, API and worker.
- Secured user-supplied URLs against SSRF and added Redis-backed rate limiting.
- Shipped a CI/CD pipeline with linting, type checking, automated tests and deployment.

---

## 16. Interview Questions

**System design**
- How do you stop two workers from checking the same monitor together?
- How would you scale to 100,000 monitors?
- Why a job queue instead of `setInterval`?
- What happens if the API goes down during an incident?

**Backend and database**
- Why PostgreSQL over MongoDB?
- What are the transaction boundaries when an incident opens?
- How do you compute 90-day uptime efficiently?
- How do you guarantee Org A cannot read Org B's data?

**Security**
- How are refresh tokens stored and rotated?
- How do you prevent SSRF through monitor URLs?
- What is the threat model of the public status page?

**Frontend and real time**
- Why did you choose server or client components for each page?
- How do you avoid stale state after a socket reconnects?

**TypeScript**
- Why do you need Zod if you already have TypeScript?
- What does `z.infer` solve?
- What is the difference between `unknown` and `any`?

---

## 17. Advanced Features (after the core is complete)

- Monthly SLA PDF reports
- On-call rotation and escalation
- Maintenance windows that suppress alerts
- Multi-region checks
- Incident postmortem editor
- API keys for programmatic access
- Plan limits (for example 5 free monitors, 50 paid)
- Playwright browser checks

Keep an "engineering decisions" log in the README so you can explain why you made each choice.
