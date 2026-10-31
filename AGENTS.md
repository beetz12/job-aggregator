# AGENTS.md

> AI Development Guide for Motia Projects

This file provides context and instructions for AI coding assistants working on Motia projects.

## Project Overview

This is a **Motia** application - a framework for building event-driven, type-safe backend systems with:
- HTTP API endpoints (API Steps)
- Background event processing (Event Steps)  
- Scheduled tasks (Cron Steps)
- Real-time streaming capabilities
- Built-in state management
- Visual workflow designer (Workbench)

## Quick Start Commands

```bash
# Install dependencies
npm install

# Start development server (with hot reload)
npm run dev

# Start production server (without hot reload)
npm run start

# Generate TypeScript types from steps
npx motia generate-types
```

## 📚 Comprehensive Guides

**This project includes detailed Cursor rules in `.cursor/rules/` that contain comprehensive patterns and examples.**

These guides are written in markdown and can be read by any AI coding tool. The sections below provide quick reference, but **always consult the detailed guides in `.cursor/` for complete patterns and examples.**

### Available Guides

Read these files in `.cursor/rules/motia/` for detailed patterns:

- **`motia-config.mdc`** - Essential project setup, package.json requirements, plugin naming
- **`api-steps.mdc`** - Creating HTTP endpoints with schemas, validation, and middleware
- **`event-steps.mdc`** - Background task processing and event-driven workflows
- **`cron-steps.mdc`** - Scheduled tasks with cron expressions
- **`state-management.mdc`** - State/cache management across steps
- **`middlewares.mdc`** - Request/response middleware patterns
- **`realtime-streaming.mdc`** - WebSocket and SSE patterns
- **`virtual-steps.mdc`** - Visual flow connections in Workbench
- **`ui-steps.mdc`** - Custom visual components for Workbench

Architecture guides in `.cursor/architecture/`:

- **`architecture.mdc`** - Project structure, naming conventions, DDD patterns
- **`error-handling.mdc`** - Error handling best practices

**Read these guides before writing code.** They contain complete examples, type definitions, and best practices.

## Quick Reference

> **⚠️ Important**: The sections below are brief summaries. **Always read the full guides in `.cursor/rules/` for complete patterns, examples, and type definitions.**

### Project Structure

Motia discovers steps from both `/src` and `/steps` folders. Modern projects typically use `/src`:

**Recommended Structure (using `/src`):**
```
project/
├── .cursor/rules/   # DETAILED GUIDES - Read these first!
├── src/
│   ├── api/        # API endpoints
│   │   ├── users.step.ts
│   │   ├── orders.step.js
│   │   └── products_step.py
│   ├── events/     # Event handlers
│   │   ├── order-processing.step.ts
│   │   └── notifications_step.py
│   ├── cron/       # Scheduled tasks
│   │   └── cleanup.step.ts
│   ├── services/   # Business logic
│   ├── repositories/ # Data access
│   └── utils/      # Utilities
├── middlewares/    # Reusable middleware
│   └── auth.middleware.ts
├── motia.config.ts # Motia configuration
└── types.d.ts      # Auto-generated types
```

**Alternative Structure (using `/steps`):**
```
project/
├── steps/          # Step definitions
│   ├── api/
│   ├── events/
│   └── cron/
├── src/
│   ├── services/
│   └── utils/
└── motia.config.ts
```

### Step Naming Conventions

**TypeScript/JavaScript:** `my-step.step.ts` (kebab-case)  
**Python:** `my_step_step.py` (snake_case)

See `.cursor/architecture/architecture.mdc` for complete naming rules.

### Creating Steps - Quick Start

Every step needs two exports:

1. **`config`** - Defines type, routing, schemas, emits
2. **`handler`** - Async function with processing logic

**For complete examples and type definitions, read:**
- `.cursor/rules/motia/api-steps.mdc` - HTTP endpoints
- `.cursor/rules/motia/event-steps.mdc` - Background tasks
- `.cursor/rules/motia/cron-steps.mdc` - Scheduled tasks

## Detailed Guides by Topic

> **📖 Read the cursor rules for complete information**

### Step Types
- **API Steps** → Read `.cursor/rules/motia/api-steps.mdc`
  - HTTP endpoints, schemas, middleware, emits
  - Complete TypeScript and Python examples
  - When to use emits vs direct processing

- **Event Steps** → Read `.cursor/rules/motia/event-steps.mdc`
  - Background processing, topic subscriptions
  - Retry mechanisms, error handling
  - Chaining events for complex workflows

- **Cron Steps** → Read `.cursor/rules/motia/cron-steps.mdc`
  - Scheduled tasks with cron expressions
  - Idempotent execution patterns
  - Integration with event emits

### Architecture
- **Project Structure** → Read `.cursor/architecture/architecture.mdc`
  - File organization, naming conventions
  - Domain-Driven Design patterns (services, repositories)
  - Code style guidelines for TypeScript, JavaScript, Python

- **Error Handling** → Read `.cursor/architecture/error-handling.mdc`
  - ZodError middleware patterns
  - Logging best practices
  - HTTP status codes

### Advanced Features
- **State Management** → Read `.cursor/rules/motia/state-management.mdc`
  - Caching strategies, TTL configuration
  - When to use state vs database
  - Complete API reference

- **Middlewares** → Read `.cursor/rules/motia/middlewares.mdc`
  - Authentication, validation, error handling
  - Creating reusable middleware
  - Middleware composition

- **Real-time Streaming** → Read `.cursor/rules/motia/realtime-streaming.mdc`
  - Server-Sent Events (SSE) patterns
  - WebSocket support
  - Client-side integration

- **Virtual Steps** → Read `.cursor/rules/motia/virtual-steps.mdc`
  - Visual flow connections in Workbench
  - Documenting API chains
  - Flow organization

- **UI Steps** → Read `.cursor/rules/motia/ui-steps.mdc`
  - Custom Workbench visualizations
  - Available components (EventNode, ApiNode, etc.)
  - Styling with Tailwind

## Workflow for AI Coding Assistants

When working on Motia projects, follow this pattern:

1. **Read the relevant guide** in `.cursor/rules/` for the task
   - Creating API? Read `api-steps.mdc`
   - Background task? Read `event-steps.mdc`
   - Scheduled job? Read `cron-steps.mdc`

2. **Check the architecture guide** in `.cursor/architecture/architecture.mdc`
   - Understand project structure
   - Follow naming conventions
   - Apply DDD patterns

3. **Implement following the patterns** from the guides
   - Use the examples as templates
   - Follow type definitions exactly
   - Apply best practices

4. **Generate types** after changes
   ```bash
   npx motia generate-types
   ```

5. **Test in Workbench** to verify connections
   ```bash
   npx motia dev
   ```

## Critical Rules

- **ALWAYS** ensure `package.json` has `"type": "module"` (read `motia-config.mdc` for details)
- **ALWAYS** read `.cursor/rules/` guides before writing step code
- **ALWAYS** run `npx motia generate-types` after modifying configs
- **ALWAYS** list emits in config before using them in handlers
- **ALWAYS** follow naming conventions (`*.step.ts` or `*_step.py`)
- **NEVER** use API steps for background work (use Event steps)
- **NEVER** skip middleware for ZodError handling in multi-step projects
- **NEVER** implement rate limiting/CORS in code (infrastructure handles this)

## Resources

- **Detailed Guides**: `.cursor/rules/motia/*.mdc` (in this project)
- **Architecture**: `.cursor/architecture/*.mdc` (in this project)
- **Documentation**: [motia.dev/docs](https://motia.dev/docs)
- **Examples**: [motia.dev/docs/examples](https://motia.dev/docs/examples)
- **GitHub**: [github.com/MotiaDev/motia](https://github.com/MotiaDev/motia)

---

**Remember**: This AGENTS.md is a quick reference. The `.cursor/rules/` directory contains the comprehensive, authoritative guides with complete examples and type definitions. Always consult those guides when implementing Motia patterns.

# Job Aggregator - Claude AI Guide

This is a **Turborepo monorepo** for the Backend Reloaded Hackathon - a real-time job aggregation platform.


**Goal**: Aggregate jobs from free APIs (Arbeitnow, HackerNews, Reddit) into a unified, searchable feed with real-time updates.
**Tech Stack**:
- **Monorepo**: Turborepo
- **Backend**: Motia (TypeScript + Python polyglot) in `apps/backend`
- **Frontend**: Next.js with Tailwind in `apps/web`
- **Shared**: TypeScript types in `packages/types`
- **State**: Motia built-in state management
- **Streaming**: Real-time job updates

# Root commands (run from project root)
npm run dev              # Start all apps in development mode
npm run dev:backend      # Start Motia backend only (port 4000)
npm run dev:web          # Start Next.js frontend only
npm run build            # Build all apps
npm run clean            # Clean all build outputs


# Backend-specific (run from apps/backend)
cd apps/backend
npm run dev              # Start Motia dev server (port 4000)
npm run generate-types   # Regenerate TypeScript types


# Frontend-specific (run from apps/web)
cd apps/web
npm run dev              # Start Next.js dev server
```


## Monorepo Structure

```
job-aggregator/
├── apps/
│   ├── backend/              # Motia backend
│   │   ├── src/              # Step definitions
│   │   │   ├── api/          # API endpoints
│   │   │   ├── events/       # Event handlers
│   │   │   ├── cron/         # Scheduled tasks
│   │   │   └── services/     # Business logic
│   │   ├── motia.config.ts   # Motia configuration
│   │   └── package.json
│   └── web/                  # Next.js frontend
│       ├── src/              # Next.js app
│       └── package.json
├── packages/
│   └── types/                # Shared TypeScript types
│       └── src/index.ts
├── turbo.json               # Turborepo configuration
├── package.json             # Root workspace config
└── .claude/
    └── skills/              # Claude Code skills
```


## Development Guides

**Read these before writing Motia code:**


### Step Patterns (`.cursor/rules/motia/`)
| Guide | Purpose |
|-------|---------|
| `api-steps.mdc` | HTTP endpoints with validation |
| `event-steps.mdc` | Background processing |
| `cron-steps.mdc` | Scheduled tasks |
| `state-management.mdc` | Caching and cross-step data |
| `middlewares.mdc` | Request/response middleware |
| `realtime-streaming.mdc` | WebSocket/SSE patterns |


### Architecture (`.cursor/architecture/`)
| Guide | Purpose |
|-------|---------|
| `architecture.mdc` | Project structure, naming conventions |
| `error-handling.mdc` | Error handling patterns |


## For Claude Code Users

**Use the pre-configured `motia-developer` subagent** for all Motia development:

```
/agents → select motia-developer
```

The subagent references all 11 cursor rules automatically.


## For Claude AI (Chat)

Reference guides explicitly in prompts:

```
Read .cursor/rules/motia/api-steps.mdc and create a GET /jobs
endpoint following the patterns shown.
```


## Implementation Plan

**Full plan**: `docs/plans/FEATURE_JOB_AGGREGATOR_HACKATHON.md`


### Backend Steps (`apps/backend/src/`)

**API Steps** (`api/`):
- `get-jobs.step.ts` - GET /jobs (list with filters)
- `get-sources.step.ts` - GET /sources (source status)
- `refresh-source.step.ts` - POST /sources/:name/refresh

**Event Steps** (`events/`):
- `fetch-arbeitnow.step.ts` - Fetch from Arbeitnow API
- `fetch_hackernews_step.py` - Parse HN "Who's Hiring" (Python)
- `normalize-job.step.ts` - Normalize to common schema
- `index-job.step.ts` - Store in state

**Cron Steps** (`cron/`):
- `refresh-all-sources.step.ts` - Every 30 minutes


### Frontend (`apps/web/`)
- Next.js app with dashboard, job list, source status
- TanStack Query for data fetching
- Tailwind for styling


## Naming Conventions

- **TypeScript/JS steps**: `kebab-case.step.ts`
- **Python steps**: `snake_case_step.py`
- **Event topics**: `kebab-case` (e.g., `fetch-jobs-trigger`)
- **State keys**: `groupId:key` pattern
- **Packages**: `@job-aggregator/package-name`


### API Step → Event Flow
```typescript
// API Step emits event for background processing
await emit({ topic: 'fetch-jobs-trigger', data: { source: 'all' } })
```


### Event Chain
```
API Request → emit → Event Step → emit → Event Step → State Update
```


### State Management
```typescript
// Store
await state.set('jobs', jobId, jobData)

// Retrieve
const job = await state.get<Job>('jobs', jobId)
```


- **ALWAYS** run `npm run generate-types` from root after config changes
- **ALWAYS** list emits in config before using in handler
- **NEVER** use API steps for long-running tasks (use Event steps)
- **ALWAYS** follow naming conventions for step files
- **ALWAYS** read the relevant `.cursor/rules/` guide first
- **ALWAYS** install dependencies from root with `npm install`

## Data Sources (Free APIs)

| Source | Endpoint | Auth |
|--------|----------|------|
| Arbeitnow | `api.arbeitnow.com/api/v2/jobs` | None |
| HackerNews | `hacker-news.firebaseio.com/v0/` | None |
| Reddit | PRAW library | Free app |


## Normalized Job Schema

```typescript
interface Job {
  id: string
  title: string
  company: string
  location?: string
  remote: boolean
  url: string
  description: string
  source: 'arbeitnow' | 'hackernews' | 'reddit' | 'googlejobs' | 'wellfound'
  postedAt: string
  fetchedAt: string
  tags: string[]
  healthScore: number  // 0-100 freshness score
}
```


## Slash Commands

| Command | Purpose |
|---------|---------|
| `/plan` | Create detailed implementation plan |
| `/save` | Save documentation to appropriate folder |
| `/deep-work` | Start focused implementation session |

---

**Reference**: Full hackathon plan at `docs/plans/FEATURE_JOB_AGGREGATOR_HACKATHON.md`
