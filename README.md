# PM Agent — Ecommerce Project Intelligence

A unified dashboard for ecommerce agency project managers. Centralizes client project intelligence, automates plan generation, and surfaces actionable insights.

## Modules

| Module | Description |
|---|---|
| **PM Intelligence** | Weekly digest: overdue tasks, silent clients, site issues, upcoming renewals |
| **Client Hub** | Client profiles, health scores, tags, activity timelines, contract tracking |
| **Project Plan Generator** | One-click plans from templates, editable phases/tasks/milestones, Asana + CSV export |
| **Site Health Monitor** | Automated checks (SSL, response time, HTTP status) with green/yellow/red status |
| **Feature Log** | Per-client feature registry with owner, dependencies, status, and notes |
| **Slack Analyzer** | AI-powered thread analysis — extracts decisions, action items, blockers, owners |
| **Template Library** | Built-in and custom project plan templates |

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Set up environment variables
Edit `.env`:
```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="change-this-to-a-random-secret"
ANTHROPIC_API_KEY="sk-ant-..."        # Required for Slack Analyzer + AI Plan Review
ASANA_ACCESS_TOKEN="1/..."            # Optional: Asana export
```

### 3. Create the database
```bash
npx prisma migrate dev
```

### 4. Seed demo data (optional)
```bash
npx tsx prisma/seed-run.ts
```

### 5. Run the dev server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — the first login creates your account automatically.

## Stack

- **Framework**: Next.js 16 (App Router, full-stack)
- **Database**: SQLite via Prisma 7 + libsql adapter
- **Auth**: JWT in httpOnly cookies (single-user)
- **AI**: Claude claude-sonnet-4-5 (Slack analysis, project plan review)
- **UI**: Tailwind CSS v4, Radix UI, Lucide icons — dark mode

## API Routes

```
POST /api/auth/login               Auth
GET  /api/clients                  List clients
POST /api/clients                  Create client
GET  /api/clients/[id]             Client detail + projects/sites/features/activity
PATCH/DELETE /api/clients/[id]     Update/delete client

GET  /api/projects                 List projects
POST /api/projects                 Create project (with template)
GET/PATCH/DELETE /api/projects/[id]
POST /api/projects/[id]/tasks      Add task to project
POST /api/projects/[id]/ai-suggest AI plan review
POST /api/projects/[id]/export/asana  Export to Asana
GET  /api/projects/[id]/export/csv    Download CSV
POST /api/projects/[id]/clone         Clone / save as template

PATCH/DELETE /api/tasks/[id]       Update/delete task

GET  /api/sites                    List sites
POST /api/sites                    Add site
POST /api/sites/[id]/check         Run health check

GET  /api/features                 Feature log
POST /api/features
PATCH/DELETE /api/features/[id]

POST /api/slack/analyze            AI thread analysis

GET  /api/intelligence             Dashboard intelligence data

GET  /api/templates                Template library (built-in + custom)
POST /api/templates
DELETE /api/templates/[id]
```

## Built-in Templates

- **New Site Launch** — 5 phases: Discovery → Design → Dev → QA → Launch
- **Site Redesign** — 5 phases with audit/UX/build/migrate/launch
- **Platform Migration** — 4 phases focused on data integrity
- **Feature Rollout** — 3 phases: Scoping → Build → QA & Deploy

## Adding Integrations

The modular API design makes it straightforward to add new integrations:
1. Add credentials to `.env`
2. Create a new route under `app/api/`
3. Wire up a button in the relevant page component
