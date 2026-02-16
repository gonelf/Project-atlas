# Project Atlas — Development Plan

**Version:** 1.0 (MVP)
**Date:** 2026-02-16
**Status:** Draft

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack](#2-tech-stack)
3. [System Architecture](#3-system-architecture)
4. [Data Models](#4-data-models)
5. [Phase Breakdown](#5-phase-breakdown)
6. [API Design](#6-api-design)
7. [Integration Strategy](#7-integration-strategy)
8. [Security & Data Policy](#8-security--data-policy)
9. [Testing Strategy](#9-testing-strategy)
10. [Deployment & Infrastructure](#10-deployment--infrastructure)
11. [Risk Register](#11-risk-register)

---

## 1. Architecture Overview

Atlas is structured as three primary layers:

```
┌─────────────────────────────────────────────────────┐
│                  Omni-Sidebar (UI)                  │
│          Browser Extension / Desktop Overlay         │
├─────────────────────────────────────────────────────┤
│                  API Gateway (REST + WebSocket)      │
├──────────┬──────────┬──────────┬────────────────────┤
│ Context  │ Synth    │ Priority │  Integration       │
│ Engine   │ Engine   │ Engine   │  Adapters          │
│(Graph-RAG)│(Draft   │(RICE     │ (Jira, Slack,     │
│          │ Gen)     │ Scoring) │  Notion, Figma)    │
├──────────┴──────────┴──────────┴────────────────────┤
│              Data Layer (PostgreSQL + Neo4j)         │
│              Message Queue (Redis / BullMQ)          │
│              Vector Store (pgvector)                 │
└─────────────────────────────────────────────────────┘
```

**Key architectural decisions:**

- **Monorepo** using Turborepo — shared types and utilities across frontend, backend, and extension
- **Event-driven ingestion** — integration adapters push events to a queue; the Context Engine processes asynchronously
- **Graph-RAG** — Neo4j stores entity relationships (features, stakeholders, decisions); pgvector stores embeddings for semantic search
- **Stateless API servers** — horizontally scalable behind a load balancer

---

## 2. Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend (Sidebar) | Next.js 14, React 18, TypeScript | SSR for web dashboard; React for extension popup |
| Browser Extension | Chrome Extension Manifest V3 (React) | Content script injects sidebar overlay |
| API Server | Node.js, Express, TypeScript | Shared language with frontend; strong async I/O |
| Graph Database | Neo4j | Native graph traversal for entity relationships |
| Relational DB | PostgreSQL + pgvector | Structured data + vector similarity search |
| Queue | Redis + BullMQ | Job scheduling for async ingestion & processing |
| LLM Orchestration | LangChain.js + OpenAI API (GPT-4) | RAG pipeline, entity extraction, draft generation |
| Auth | Clerk or Auth0 | RBAC, OAuth for third-party integrations |
| Deployment | Docker, AWS (ECS/Fargate), Vercel (frontend) | Scalable containerized backend; edge frontend |
| Monorepo | Turborepo + pnpm | Shared packages, parallel builds |

---

## 3. System Architecture

### 3.1 Context Engine (Graph-RAG)

The core intelligence layer responsible for:

1. **Ingestion Pipeline** — Receives raw text from integration adapters (Slack messages, Jira tickets, Notion pages)
2. **Entity Extraction** — Uses LLM-based NER to identify Features, Stakeholders, Deadlines, Risks, Decisions
3. **Graph Construction** — Writes extracted entities and relationships to Neo4j
4. **Embedding Generation** — Generates vector embeddings (OpenAI `text-embedding-3-small`) stored in pgvector
5. **Retrieval** — On query, performs hybrid retrieval: graph traversal (structured relationships) + vector similarity (semantic relevance)
6. **Relevance Scoring** — Computes a Context Relevance score (CR) combining graph distance, semantic similarity, and recency decay

```
Raw Text → Entity Extraction → Graph Write + Embed → Index
                                                       ↓
User Query → Graph Traversal + Vector Search → Re-rank → Response with Citations
```

### 3.2 Synthesis Engine

Responsible for generating structured output (PRD drafts, acceptance criteria, user stories):

- Takes retrieved context from the Context Engine
- Uses templated LLM prompts per output type (PRD section, Jira AC, etc.)
- Attaches deep-link citations to every generated statement
- Supports iterative refinement via user feedback loop

### 3.3 Priority Engine

Computes the RICE-based Priority Score (P):

- **Reach (R):** Pulls from connected analytics (Amplitude/SQL) or manual input
- **Impact (I):** Inferred from stakeholder sentiment + frequency of mentions across sources
- **Confidence (C):** Based on data completeness — how many sources corroborate the feature
- **Effort (E):** Historical story-point averages from Jira for similar epics (cosine similarity on descriptions)

Formula: `P = (R × I × C) / E`

### 3.4 Integration Adapters

Each adapter follows a common interface:

```typescript
interface IntegrationAdapter {
  id: string;
  connect(credentials: OAuthToken): Promise<void>;
  sync(since: Date): AsyncGenerator<RawEvent>;
  push(entity: AtlasEntity): Promise<ExternalRef>;
  webhookHandler(payload: unknown): RawEvent;
}
```

**MVP Adapters:** Slack, Jira, Notion
**Post-MVP:** Figma, Gong, Amplitude

---

## 4. Data Models

### 4.1 PostgreSQL (Relational)

```
users
  id              UUID PK
  email           VARCHAR UNIQUE
  name            VARCHAR
  role            ENUM('admin','pm','viewer')
  created_at      TIMESTAMP

workspaces
  id              UUID PK
  name            VARCHAR
  created_at      TIMESTAMP

workspace_members
  workspace_id    UUID FK → workspaces.id
  user_id         UUID FK → users.id
  role            ENUM('owner','member')

integrations
  id              UUID PK
  workspace_id    UUID FK → workspaces.id
  provider        ENUM('slack','jira','notion','figma','gong')
  credentials     JSONB (encrypted)
  status          ENUM('active','disconnected','error')
  last_synced_at  TIMESTAMP

documents
  id              UUID PK
  workspace_id    UUID FK → workspaces.id
  type            ENUM('prd','user_story','spec','meeting_note')
  title           VARCHAR
  content         TEXT
  status          ENUM('draft','review','published')
  source_refs     JSONB (array of deep-link citations)
  created_by      UUID FK → users.id
  created_at      TIMESTAMP
  updated_at      TIMESTAMP

raw_events
  id              UUID PK
  workspace_id    UUID FK → workspaces.id
  integration_id  UUID FK → integrations.id
  external_id     VARCHAR
  event_type      VARCHAR
  payload         JSONB
  processed       BOOLEAN DEFAULT false
  created_at      TIMESTAMP

embeddings (pgvector)
  id              UUID PK
  entity_id       VARCHAR (references Neo4j node ID)
  workspace_id    UUID FK → workspaces.id
  embedding       VECTOR(1536)
  content_hash    VARCHAR
  created_at      TIMESTAMP
```

### 4.2 Neo4j (Graph)

```
Node Labels:
  (:Feature {id, name, description, status, workspace_id})
  (:Stakeholder {id, name, role, workspace_id})
  (:Decision {id, summary, rationale, source_url, timestamp, workspace_id})
  (:Risk {id, description, severity, workspace_id})
  (:Deadline {id, date, description, workspace_id})
  (:Document {id, type, title, workspace_id})
  (:ExternalSource {id, provider, external_id, url, workspace_id})

Relationships:
  (:Stakeholder)-[:REQUESTED]->(:Feature)
  (:Stakeholder)-[:DECIDED]->(:Decision)
  (:Decision)-[:AFFECTS]->(:Feature)
  (:Decision)-[:SOURCED_FROM]->(:ExternalSource)
  (:Feature)-[:HAS_RISK]->(:Risk)
  (:Feature)-[:HAS_DEADLINE]->(:Deadline)
  (:Feature)-[:DOCUMENTED_IN]->(:Document)
  (:Feature)-[:DEPENDS_ON]->(:Feature)
  (:Feature)-[:CONFLICTS_WITH]->(:Feature)
```

---

## 5. Phase Breakdown

### Phase 0 — Project Scaffolding (Week 1–2)

| Task | Details |
|---|---|
| Monorepo setup | Turborepo + pnpm workspaces: `apps/web`, `apps/api`, `apps/extension`, `packages/shared`, `packages/ui` |
| CI/CD pipeline | GitHub Actions: lint, typecheck, test, build on every PR |
| Database provisioning | PostgreSQL (with pgvector extension), Neo4j, Redis — Docker Compose for local dev |
| Auth scaffold | Clerk/Auth0 integration with RBAC roles (admin, pm, viewer) |
| Environment config | `.env` management, secrets in AWS Secrets Manager / Doppler |
| Shared types package | `packages/shared` — TypeScript interfaces for entities, API contracts, adapter interfaces |

**Deliverable:** Running monorepo with CI, auth, and empty app shells.

---

### Phase 1 — Integration Adapters + Ingestion Pipeline (Week 3–5)

| Task | Details |
|---|---|
| Adapter interface | Define `IntegrationAdapter` contract in `packages/shared` |
| Slack adapter | OAuth2 install flow, webhook listener for messages/threads, historical sync via `conversations.history` |
| Jira adapter | OAuth2, webhook for issue create/update/transition, bulk sync via REST API |
| Notion adapter | OAuth2, webhook (polling — Notion lacks real webhooks), page content sync |
| Ingestion queue | BullMQ workers consuming `raw_events`, deduplication by `external_id` |
| OAuth flow UI | Settings page in `apps/web` to connect/disconnect integrations |

**Deliverable:** Users can connect Slack, Jira, Notion. Raw events flow into the database via queue.

---

### Phase 2 — Context Engine (Week 5–8)

| Task | Details |
|---|---|
| Entity extraction service | LLM-based NER pipeline: raw text → structured entities (Feature, Stakeholder, Decision, Risk, Deadline) |
| Graph writer | Service that writes extracted entities + relationships to Neo4j |
| Embedding pipeline | Generate embeddings for entities and raw text chunks; store in pgvector |
| Hybrid retrieval | Query service: Cypher graph traversal + pgvector similarity search |
| Relevance scoring | Implement CR formula: weighted combination of graph distance, cosine similarity, and time decay |
| Citation generation | Attach deep-link source URLs to every retrieved context chunk |

**Deliverable:** Given any text query, Atlas returns ranked, cited context from connected tools.

---

### Phase 3 — Synthesis Engine + Document Generation (Week 8–10)

| Task | Details |
|---|---|
| Prompt templates | Structured templates for: PRD sections, Jira acceptance criteria, user stories, technical constraints |
| Draft generation API | Endpoint that accepts a topic/query, retrieves context, generates structured draft with citations |
| Iterative refinement | User can provide inline feedback; Atlas regenerates specific sections |
| Jira sync | Push generated acceptance criteria / user stories back to Jira tickets |
| Document storage | Save drafts in PostgreSQL `documents` table with version history |

**Deliverable:** Atlas can generate PRD drafts and Jira acceptance criteria grounded in real context.

---

### Phase 4 — Omni-Sidebar (UI/UX) (Week 9–12)

| Task | Details |
|---|---|
| Chrome extension scaffold | Manifest V3, content script injection, side panel API |
| Active-page detection | Content script reads current URL and page content to determine context (Jira ticket, Notion doc, etc.) |
| Sidebar UI components | Chat interface, suggestion cards, citation links, document preview |
| Jira overlay | When on a Jira ticket page: show suggested acceptance criteria, context notes, priority score |
| Notion/Docs overlay | Contextual autocomplete suggestions when editing PRDs |
| Real-time updates | WebSocket connection from sidebar to API for live suggestions |
| Web dashboard | Full-featured Next.js app: workspace settings, integration management, document library, search |

**Deliverable:** Working browser extension with contextual sidebar on Jira and Notion pages.

---

### Phase 5 — Priority Engine (Week 11–13)

| Task | Details |
|---|---|
| RICE data pipeline | Pull Reach data from connected analytics (or manual input), compute Effort from Jira story-point history |
| Similarity matching | Cosine similarity on embeddings to find historically similar epics for Effort estimation |
| Impact scoring | Sentiment analysis + mention frequency across sources |
| Confidence scoring | Data completeness metric — number of corroborating sources |
| Priority API | Endpoint returning ranked features with RICE breakdown |
| Priority UI | Dashboard view showing prioritized feature list with score explanations |

**Deliverable:** PMs can view a data-backed prioritized feature list.

---

### Phase 6 — Polish, Performance & Launch Prep (Week 13–15)

| Task | Details |
|---|---|
| Latency optimization | Target < 2s for contextual suggestions; caching, streaming responses, edge deployment |
| Error handling | Graceful degradation when integrations disconnect; retry logic; user-facing error states |
| Onboarding flow | Guided setup wizard: connect tools → initial sync → first query |
| Analytics instrumentation | Track WAU, draft-to-publish velocity, ticket clarity score (KPIs from PRD) |
| Load testing | Simulate 100+ concurrent users; identify bottlenecks |
| Security audit | RBAC enforcement review, credential encryption verification, penetration testing |
| Documentation | API docs (OpenAPI), user guide, admin setup guide |

**Deliverable:** Production-ready MVP.

---

## 6. API Design

### Core Endpoints

```
Auth & Users
  POST   /api/auth/login
  POST   /api/auth/logout
  GET    /api/users/me
  PATCH  /api/users/me

Workspaces
  POST   /api/workspaces
  GET    /api/workspaces/:id
  PATCH  /api/workspaces/:id
  GET    /api/workspaces/:id/members

Integrations
  GET    /api/workspaces/:id/integrations
  POST   /api/workspaces/:id/integrations/:provider/connect
  DELETE /api/workspaces/:id/integrations/:integrationId
  POST   /api/workspaces/:id/integrations/:integrationId/sync

Context Engine
  POST   /api/context/query          — Hybrid retrieval with citations
  GET    /api/context/entities        — List extracted entities
  GET    /api/context/graph           — Subgraph for a given entity

Synthesis
  POST   /api/synthesis/draft         — Generate document draft
  POST   /api/synthesis/refine        — Refine a section with feedback
  POST   /api/synthesis/acceptance-criteria  — Generate AC for a Jira ticket

Documents
  GET    /api/documents               — List documents
  POST   /api/documents               — Create/save document
  GET    /api/documents/:id           — Get document with version history
  PATCH  /api/documents/:id           — Update document
  POST   /api/documents/:id/publish   — Publish & sync to external tools

Priority
  GET    /api/priority/scores         — Get ranked feature list
  GET    /api/priority/features/:id   — Get RICE breakdown for a feature

Webhooks (inbound)
  POST   /api/webhooks/slack
  POST   /api/webhooks/jira
  POST   /api/webhooks/notion
```

### WebSocket Events

```
sidebar:context-update    — Push new context when active page changes
sidebar:suggestion        — Push real-time suggestion cards
sidebar:draft-stream      — Stream draft generation tokens
```

---

## 7. Integration Strategy

### 7.1 Slack

- **Auth:** OAuth2 (Bot + User tokens)
- **Ingest:** `message` events via Events API webhook; historical backfill via `conversations.history`
- **Scope:** Channels the bot is invited to (respects RBAC — user must have channel access)
- **Rate Limits:** Tier 3 (50 req/min) — queue with backoff

### 7.2 Jira

- **Auth:** OAuth2 (Atlassian Connect)
- **Ingest:** Webhooks for issue CRUD and transitions; bulk sync via REST v3
- **Push:** Create/update issues, add comments with Atlas context notes
- **Rate Limits:** Standard (rate-limit headers) — adaptive throttling

### 7.3 Notion

- **Auth:** OAuth2 (Notion Integration)
- **Ingest:** Polling-based sync (Notion has no push webhooks); `search` API + `blocks.children`
- **Push:** Create/update pages and blocks
- **Polling Interval:** Every 5 minutes for active workspaces

### 7.4 Figma (Post-MVP)

- **Auth:** OAuth2
- **Ingest:** File version webhooks, comments API
- **Push:** Post comments with requirement annotations on specific frames

---

## 8. Security & Data Policy

| Concern | Approach |
|---|---|
| **PII Protection** | No customer PII sent to LLM for training. Use API-only LLM access (no data retention by provider). Redact PII before embedding where possible. |
| **Credential Storage** | OAuth tokens encrypted at rest (AES-256) in PostgreSQL `JSONB`. Rotation on expiry. |
| **RBAC Enforcement** | Every API call checks workspace membership + role. Context Engine filters results by user's integration access. |
| **Data Isolation** | All queries scoped by `workspace_id`. Neo4j and pgvector queries include workspace filter. |
| **Audit Log** | Log all data access, integration syncs, and document generation events. |
| **SOC 2 Prep** | Structured logging, access controls, encryption in transit (TLS 1.3) and at rest. |

---

## 9. Testing Strategy

| Level | Tool | Scope |
|---|---|---|
| Unit | Vitest | Entity extraction logic, relevance scoring, RICE calculations, utility functions |
| Integration | Vitest + Testcontainers | Adapter sync flows, database queries, queue processing |
| API | Supertest | Endpoint contracts, auth enforcement, error handling |
| E2E | Playwright | Extension sidebar interactions, web dashboard flows, integration OAuth flows |
| Load | k6 | Concurrent context queries, draft generation under load |
| LLM Output | Custom eval harness | Citation accuracy, entity extraction recall/precision, draft quality scoring |

**CI Pipeline:** Every PR runs unit + integration + API tests. E2E runs on merge to `main`. Load tests run weekly.

---

## 10. Deployment & Infrastructure

### Local Development

```
docker-compose up   # PostgreSQL, Neo4j, Redis
pnpm dev            # Turborepo: starts web, api, extension in parallel
```

### Staging / Production

| Component | Service | Notes |
|---|---|---|
| API Server | AWS ECS Fargate | Auto-scaling, 2 min health check |
| Web App | Vercel | Edge deployment, ISR for dashboard |
| PostgreSQL | AWS RDS (Aurora) | pgvector extension enabled |
| Neo4j | Neo4j Aura (managed) | Or self-hosted on EC2 |
| Redis | AWS ElastiCache | For BullMQ job queue |
| Secrets | AWS Secrets Manager | OAuth tokens, API keys |
| CDN | CloudFront | Static assets, extension updates |
| Monitoring | Datadog / Grafana | APM, logs, custom KPI dashboards |
| Error Tracking | Sentry | Frontend + backend |

### Chrome Extension Distribution

- Chrome Web Store (public or unlisted for beta)
- Auto-update via CWS; version pinned to API compatibility

---

## 11. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| LLM hallucination in generated docs | High | High | Mandatory citations; user review before publish; confidence indicators |
| Integration API changes / deprecations | Medium | Medium | Adapter abstraction layer; integration health monitoring; versioned adapters |
| Latency > 2s for suggestions | Medium | High | Streaming responses; aggressive caching; pre-compute context for active pages |
| Low adoption (< 40% WAU) | Medium | High | Onboarding wizard; Slack notifications for value moments; PM champion program |
| Data breach / credential leak | Low | Critical | Encryption at rest + transit; SOC 2 controls; regular pen testing; audit logs |
| Neo4j scaling at high entity counts | Low | Medium | Shard by workspace; archive stale entities; monitor query performance |
| Notion polling misses real-time updates | Medium | Low | Reduce polling interval for active users; investigate Notion API updates |

---

## Appendix: Monorepo Structure

```
Project-atlas/
├── apps/
│   ├── web/                    # Next.js dashboard
│   │   ├── app/                # App router pages
│   │   ├── components/         # React components
│   │   └── lib/                # Client-side utilities
│   ├── api/                    # Express API server
│   │   ├── routes/             # Route handlers
│   │   ├── services/           # Business logic
│   │   │   ├── context/        # Context Engine
│   │   │   ├── synthesis/      # Synthesis Engine
│   │   │   └── priority/       # Priority Engine
│   │   ├── adapters/           # Integration adapters
│   │   │   ├── slack/
│   │   │   ├── jira/
│   │   │   └── notion/
│   │   ├── queue/              # BullMQ workers
│   │   └── middleware/         # Auth, RBAC, error handling
│   └── extension/              # Chrome extension
│       ├── manifest.json
│       ├── content/            # Content scripts (sidebar injection)
│       ├── background/         # Service worker
│       └── popup/              # Extension popup UI
├── packages/
│   ├── shared/                 # Shared TypeScript types & utilities
│   │   ├── types/              # Entity types, API contracts
│   │   ├── adapters/           # Adapter interface definitions
│   │   └── utils/              # Shared helpers
│   ├── ui/                     # Shared UI component library
│   │   └── components/         # Design system components
│   └── database/               # Prisma schema + migrations + Neo4j queries
│       ├── prisma/
│       └── neo4j/
├── docker-compose.yml          # Local dev: Postgres, Neo4j, Redis
├── turbo.json                  # Turborepo config
├── pnpm-workspace.yaml         # pnpm workspace config
├── package.json                # Root package.json
├── .github/
│   └── workflows/              # CI/CD pipelines
├── DEVELOPMENT_PLAN.md         # This file
└── .gitignore
```
