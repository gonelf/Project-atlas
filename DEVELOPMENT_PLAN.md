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

Atlas is structured as three primary layers, unified on the **Supabase** platform:

```
┌─────────────────────────────────────────────────────┐
│                  Omni-Sidebar (UI)                  │
│          Browser Extension / Desktop Overlay         │
├─────────────────────────────────────────────────────┤
│          Supabase Edge Functions (API Layer)         │
│          Supabase Realtime (WebSocket)               │
├──────────┬──────────┬──────────┬────────────────────┤
│ Context  │ Synth    │ Priority │  Integration       │
│ Engine   │ Engine   │ Engine   │  Adapters          │
│(Graph-RAG)│(Draft   │(RICE     │ (Jira, Slack,     │
│          │ Gen)     │ Scoring) │  Notion, Figma)    │
├──────────┴──────────┴──────────┴────────────────────┤
│            Supabase (PostgreSQL + pgvector)          │
│            Supabase Auth (RBAC + RLS)                │
│            pg-boss (Postgres-native Job Queue)       │
└─────────────────────────────────────────────────────┘
```

**Key architectural decisions:**

- **Supabase as unified backend** — Postgres (relational + vector + graph-as-tables), Auth, Realtime, Edge Functions, and Storage in one managed platform
- **Monorepo** using Turborepo — shared types and utilities across frontend, backend, and extension
- **Event-driven ingestion** — integration adapters push events to a Postgres-backed queue (pg-boss); the Context Engine processes asynchronously
- **Graph-in-Postgres** — Entity relationships modeled as adjacency tables with recursive CTEs for traversal; pgvector for semantic search. Avoids a separate Neo4j dependency for MVP. Can migrate to Neo4j later if graph complexity demands it.
- **Row Level Security (RLS)** — Supabase RLS policies enforce RBAC at the database layer, ensuring workspace and role isolation by default

---

## 2. Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend (Sidebar) | Next.js 14, React 18, TypeScript | SSR for web dashboard; React for extension popup |
| Browser Extension | Chrome Extension Manifest V3 (React) | Content script injects sidebar overlay |
| Backend Platform | **Supabase** | Unified Postgres, Auth, Realtime, Edge Functions, Storage |
| API Server | Supabase Edge Functions (Deno) + Next.js API routes | Edge Functions for webhooks & heavy processing; Next.js routes for SSR-coupled endpoints |
| Database | Supabase PostgreSQL + **pgvector** | Relational data + vector similarity + graph-as-tables in one DB |
| Graph Layer | PostgreSQL adjacency tables + recursive CTEs | Entity relationships modeled in Postgres; avoids separate Neo4j for MVP |
| Queue | **pg-boss** (Postgres-native) | Job scheduling without Redis; runs inside the same Supabase Postgres instance |
| Auth | **Supabase Auth** + Row Level Security | Built-in auth with RLS policies for workspace/role isolation |
| Realtime | **Supabase Realtime** | Postgres CDC → WebSocket for live sidebar updates |
| LLM Orchestration | LangChain.js + OpenAI API (GPT-4) | RAG pipeline, entity extraction, draft generation |
| Deployment | Supabase (managed) + Vercel (frontend) | Minimal infra management; edge frontend |
| Monorepo | Turborepo + pnpm | Shared packages, parallel builds |

---

## 3. System Architecture

### 3.1 Context Engine (Graph-RAG)

The core intelligence layer responsible for:

1. **Ingestion Pipeline** — Receives raw text from integration adapters (Slack messages, Jira tickets, Notion pages) via pg-boss queue
2. **Entity Extraction** — Uses LLM-based NER to identify Features, Stakeholders, Deadlines, Risks, Decisions
3. **Graph Construction** — Writes extracted entities and relationships to Postgres adjacency tables (`entities`, `entity_relationships`)
4. **Embedding Generation** — Generates vector embeddings (OpenAI `text-embedding-3-small`) stored in pgvector
5. **Retrieval** — On query, performs hybrid retrieval: recursive CTE graph traversal (structured relationships) + pgvector similarity search (semantic relevance)
6. **Relevance Scoring** — Computes a Context Relevance score (CR) combining graph hop distance, cosine similarity, and recency decay

```
Raw Text → Entity Extraction → Postgres Graph Write + Embed → Index
                                                                ↓
User Query → Recursive CTE Traversal + Vector Search → Re-rank → Response with Citations
```

> **Why Postgres instead of Neo4j for MVP:** Entity graphs in a typical PM workspace are moderate in size (thousands, not millions of nodes). Postgres recursive CTEs handle 3–5 hop traversals efficiently at this scale. This eliminates an entire infrastructure dependency. If graph complexity grows beyond MVP, Neo4j can be introduced as a read-replica with a sync pipeline from Postgres.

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

All tables live in a single **Supabase PostgreSQL** database. Row Level Security (RLS) policies on every table enforce workspace isolation.

> **Note on auth.users:** Supabase Auth manages the `auth.users` table automatically. The `profiles` table below extends it with app-specific fields.

### 4.1 Core Tables

```sql
-- Extends Supabase auth.users with app-specific data
profiles
  id              UUID PK (references auth.users.id)
  display_name    VARCHAR
  avatar_url      VARCHAR
  created_at      TIMESTAMP DEFAULT now()

workspaces
  id              UUID PK DEFAULT gen_random_uuid()
  name            VARCHAR NOT NULL
  created_at      TIMESTAMP DEFAULT now()

workspace_members
  workspace_id    UUID FK → workspaces.id
  user_id         UUID FK → profiles.id
  role            VARCHAR CHECK (role IN ('owner','admin','pm','viewer'))
  PRIMARY KEY (workspace_id, user_id)

integrations
  id              UUID PK DEFAULT gen_random_uuid()
  workspace_id    UUID FK → workspaces.id
  provider        VARCHAR CHECK (provider IN ('slack','jira','notion','figma','gong'))
  credentials     JSONB NOT NULL          -- encrypted via Supabase Vault
  status          VARCHAR DEFAULT 'active' CHECK (status IN ('active','disconnected','error'))
  last_synced_at  TIMESTAMP
  created_at      TIMESTAMP DEFAULT now()

documents
  id              UUID PK DEFAULT gen_random_uuid()
  workspace_id    UUID FK → workspaces.id
  type            VARCHAR CHECK (type IN ('prd','user_story','spec','meeting_note'))
  title           VARCHAR NOT NULL
  content         TEXT
  status          VARCHAR DEFAULT 'draft' CHECK (status IN ('draft','review','published'))
  source_refs     JSONB DEFAULT '[]'      -- array of deep-link citations
  created_by      UUID FK → profiles.id
  created_at      TIMESTAMP DEFAULT now()
  updated_at      TIMESTAMP DEFAULT now()

raw_events
  id              UUID PK DEFAULT gen_random_uuid()
  workspace_id    UUID FK → workspaces.id
  integration_id  UUID FK → integrations.id
  external_id     VARCHAR NOT NULL
  event_type      VARCHAR NOT NULL
  payload         JSONB NOT NULL
  processed       BOOLEAN DEFAULT false
  created_at      TIMESTAMP DEFAULT now()
  UNIQUE (integration_id, external_id)    -- deduplication
```

### 4.2 Graph-in-Postgres (Entity & Relationship Tables)

The knowledge graph is modeled as two tables — one for nodes (entities) and one for edges (relationships). This replaces Neo4j while retaining the same conceptual model.

```sql
entities
  id              UUID PK DEFAULT gen_random_uuid()
  workspace_id    UUID FK → workspaces.id
  type            VARCHAR NOT NULL CHECK (type IN (
                    'feature','stakeholder','decision','risk',
                    'deadline','document','external_source'))
  name            VARCHAR NOT NULL
  properties      JSONB DEFAULT '{}'      -- type-specific fields:
                                          --   feature: {description, status}
                                          --   stakeholder: {role}
                                          --   decision: {summary, rationale, source_url, decided_at}
                                          --   risk: {description, severity}
                                          --   deadline: {date, description}
                                          --   external_source: {provider, external_id, url}
  created_at      TIMESTAMP DEFAULT now()
  updated_at      TIMESTAMP DEFAULT now()

entity_relationships
  id              UUID PK DEFAULT gen_random_uuid()
  workspace_id    UUID FK → workspaces.id
  source_id       UUID FK → entities.id ON DELETE CASCADE
  target_id       UUID FK → entities.id ON DELETE CASCADE
  type            VARCHAR NOT NULL CHECK (type IN (
                    'requested','decided','affects','sourced_from',
                    'has_risk','has_deadline','documented_in',
                    'depends_on','conflicts_with'))
  properties      JSONB DEFAULT '{}'      -- edge metadata (e.g., confidence, timestamp)
  created_at      TIMESTAMP DEFAULT now()
  UNIQUE (source_id, target_id, type)     -- prevent duplicate edges

-- Indexes for efficient graph traversal
CREATE INDEX idx_entity_relationships_source ON entity_relationships(source_id);
CREATE INDEX idx_entity_relationships_target ON entity_relationships(target_id);
CREATE INDEX idx_entities_workspace_type ON entities(workspace_id, type);
```

**Example: Recursive CTE for multi-hop traversal**

```sql
-- Find all entities within 3 hops of a given feature
WITH RECURSIVE graph_walk AS (
  SELECT target_id AS entity_id, type AS rel_type, 1 AS depth
  FROM entity_relationships
  WHERE source_id = $1 AND workspace_id = $2

  UNION ALL

  SELECT er.target_id, er.type, gw.depth + 1
  FROM entity_relationships er
  JOIN graph_walk gw ON er.source_id = gw.entity_id
  WHERE gw.depth < 3 AND er.workspace_id = $2
)
SELECT DISTINCT e.*, gw.depth, gw.rel_type
FROM graph_walk gw
JOIN entities e ON e.id = gw.entity_id;
```

### 4.3 Embeddings (pgvector)

```sql
-- Enable the extension (already available in Supabase)
CREATE EXTENSION IF NOT EXISTS vector;

embeddings
  id              UUID PK DEFAULT gen_random_uuid()
  entity_id       UUID FK → entities.id ON DELETE CASCADE
  workspace_id    UUID FK → workspaces.id
  content_text    TEXT NOT NULL            -- the text that was embedded
  embedding       VECTOR(1536) NOT NULL    -- OpenAI text-embedding-3-small
  content_hash    VARCHAR NOT NULL         -- skip re-embedding unchanged content
  created_at      TIMESTAMP DEFAULT now()

-- HNSW index for fast approximate nearest neighbor search
CREATE INDEX idx_embeddings_vector ON embeddings
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);
```

### 4.4 Row Level Security (RLS) Policies

```sql
-- Example: workspace-scoped access on entities table
ALTER TABLE entities ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view entities in their workspaces" ON entities
  FOR SELECT USING (
    workspace_id IN (
      SELECT workspace_id FROM workspace_members
      WHERE user_id = auth.uid()
    )
  );

CREATE POLICY "PMs and admins can insert entities" ON entities
  FOR INSERT WITH CHECK (
    workspace_id IN (
      SELECT workspace_id FROM workspace_members
      WHERE user_id = auth.uid() AND role IN ('owner','admin','pm')
    )
  );

-- Similar policies applied to all tables
```

---

## 5. Phase Breakdown

### Phase 0 — Project Scaffolding (Week 1–2)

| Task | Details |
|---|---|
| Monorepo setup | Turborepo + pnpm workspaces: `apps/web`, `apps/extension`, `packages/shared`, `packages/ui`, `supabase/` (migrations & Edge Functions) |
| Supabase project setup | Create Supabase project; enable pgvector extension; configure Auth providers (email, Google, GitHub) |
| Database schema | Run initial migration: `profiles`, `workspaces`, `workspace_members`, `integrations`, `entities`, `entity_relationships`, `embeddings`, `documents`, `raw_events` |
| RLS policies | Write and test Row Level Security policies for all tables |
| CI/CD pipeline | GitHub Actions: lint, typecheck, test, build on every PR; Supabase CLI for migration checks |
| Auth scaffold | Supabase Auth integration in Next.js (`@supabase/ssr`); RBAC via `workspace_members.role` + RLS |
| Environment config | `.env.local` for Supabase URL + anon key; secrets in Supabase Vault for OAuth tokens |
| Shared types package | `packages/shared` — TypeScript interfaces for entities, API contracts, adapter interfaces; generate types from Supabase schema (`supabase gen types`) |

**Deliverable:** Running monorepo with CI, Supabase Auth, database schema with RLS, and empty app shells.

---

### Phase 1 — Integration Adapters + Ingestion Pipeline (Week 3–5)

| Task | Details |
|---|---|
| Adapter interface | Define `IntegrationAdapter` contract in `packages/shared` |
| Slack adapter | OAuth2 install flow; Supabase Edge Function for Events API webhook; historical sync via `conversations.history` |
| Jira adapter | OAuth2 (Atlassian Connect); Edge Function for issue webhooks; bulk sync via REST v3 |
| Notion adapter | OAuth2 (Notion Integration); polling-based sync via Supabase CRON (pg_cron); page content sync |
| Ingestion queue | **pg-boss** running in a lightweight worker process; consumes `raw_events`, deduplication by `(integration_id, external_id)` unique constraint |
| OAuth credentials | Store tokens via **Supabase Vault** (encrypted secrets); refresh token rotation logic in Edge Functions |
| OAuth flow UI | Settings page in `apps/web` to connect/disconnect integrations |

**Deliverable:** Users can connect Slack, Jira, Notion. Raw events flow into Supabase Postgres via pg-boss queue.

---

### Phase 2 — Context Engine (Week 5–8)

| Task | Details |
|---|---|
| Entity extraction service | LLM-based NER pipeline: raw text → structured entities (Feature, Stakeholder, Decision, Risk, Deadline). Runs as pg-boss job handler. |
| Graph writer | Write extracted entities to `entities` table and relationships to `entity_relationships` table in Supabase Postgres |
| Embedding pipeline | Generate embeddings (OpenAI `text-embedding-3-small`) for entities and raw text chunks; store in `embeddings` table via pgvector |
| Hybrid retrieval | Query service combining: **(a)** recursive CTE graph traversal on `entity_relationships` + **(b)** pgvector cosine similarity search on `embeddings` |
| Supabase RPC functions | Create Postgres functions (`rpc`) for graph traversal and vector search, callable from the Supabase client SDK |
| Relevance scoring | Implement CR formula: weighted combination of graph hop distance, cosine similarity, and time decay |
| Citation generation | Attach deep-link source URLs (from `entities.properties` and `raw_events.payload`) to every retrieved context chunk |

**Deliverable:** Given any text query, Atlas returns ranked, cited context from connected tools — all within Supabase Postgres.

---

### Phase 3 — Synthesis Engine + Document Generation (Week 8–10)

| Task | Details |
|---|---|
| Prompt templates | Structured templates for: PRD sections, Jira acceptance criteria, user stories, technical constraints |
| Draft generation API | Supabase Edge Function that accepts a topic/query, calls Context Engine RPCs, generates structured draft with citations via LLM |
| Iterative refinement | User can provide inline feedback; Atlas regenerates specific sections |
| Jira sync | Push generated acceptance criteria / user stories back to Jira via adapter |
| Document storage | Save drafts in Supabase `documents` table with version history; Supabase Realtime broadcasts updates to open editors |

**Deliverable:** Atlas can generate PRD drafts and Jira acceptance criteria grounded in real context.

---

### Phase 4 — Omni-Sidebar (UI/UX) (Week 9–12)

| Task | Details |
|---|---|
| Chrome extension scaffold | Manifest V3, content script injection, side panel API |
| Supabase client in extension | Initialize `@supabase/supabase-js` in service worker; share auth session with web app |
| Active-page detection | Content script reads current URL and page content to determine context (Jira ticket, Notion doc, etc.) |
| Sidebar UI components | Chat interface, suggestion cards, citation links, document preview |
| Jira overlay | When on a Jira ticket page: show suggested acceptance criteria, context notes, priority score |
| Notion/Docs overlay | Contextual autocomplete suggestions when editing PRDs |
| Real-time updates | **Supabase Realtime** subscription from sidebar for live suggestion pushes (Postgres CDC on `documents` and `entities` tables) |
| Web dashboard | Full-featured Next.js app: workspace settings, integration management, document library, search — uses `@supabase/ssr` for server-side auth |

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
| Latency optimization | Target < 2s for contextual suggestions; Supabase connection pooling (PgBouncer); streaming LLM responses; edge caching |
| Error handling | Graceful degradation when integrations disconnect; pg-boss retry logic; user-facing error states |
| Onboarding flow | Guided setup wizard: connect tools → initial sync → first query |
| Analytics instrumentation | Track WAU, draft-to-publish velocity, ticket clarity score (KPIs from PRD) |
| Load testing | Simulate 100+ concurrent users; identify Supabase plan limits and bottlenecks |
| Security audit | RLS policy review; Supabase Vault credential verification; penetration testing |
| Documentation | API docs (OpenAPI for Edge Functions), user guide, admin setup guide |

**Deliverable:** Production-ready MVP.

---

## 6. API Design

Atlas uses a **hybrid API approach**:
- **Supabase Client SDK** — Direct database access for CRUD operations (protected by RLS)
- **Supabase RPC** — Postgres functions for complex queries (graph traversal, vector search)
- **Supabase Edge Functions** — Custom Deno functions for LLM calls, webhook handlers, and integration logic
- **Next.js API Routes** — OAuth callback handlers and SSR-coupled endpoints

### Supabase Client SDK (Direct Access via RLS)

```
-- These use supabase.from('table').select/insert/update/delete()
-- RLS policies enforce authorization automatically

Profiles         supabase.from('profiles')
Workspaces       supabase.from('workspaces')
Members          supabase.from('workspace_members')
Documents        supabase.from('documents')
Entities         supabase.from('entities')
Integrations     supabase.from('integrations')
```

### Supabase RPC (Postgres Functions)

```sql
-- Complex queries exposed as callable functions
rpc.context_query(query_embedding, workspace_id, limit)      — Hybrid vector + graph retrieval
rpc.graph_traverse(entity_id, workspace_id, max_depth)        — Recursive CTE traversal
rpc.priority_scores(workspace_id)                             — RICE-ranked feature list
rpc.similar_entities(embedding, workspace_id, threshold)      — Vector similarity search
```

### Supabase Edge Functions

```
POST   /functions/v1/synthesis/draft              — Generate document draft (LLM)
POST   /functions/v1/synthesis/refine             — Refine a section with feedback (LLM)
POST   /functions/v1/synthesis/acceptance-criteria — Generate AC for a Jira ticket (LLM)
POST   /functions/v1/webhooks/slack               — Slack Events API handler
POST   /functions/v1/webhooks/jira                — Jira webhook handler
POST   /functions/v1/integrations/sync            — Trigger manual sync for an integration
POST   /functions/v1/context/extract              — Run entity extraction on raw events (LLM)
```

### Next.js API Routes

```
GET/POST  /api/auth/callback/slack    — Slack OAuth callback
GET/POST  /api/auth/callback/jira     — Jira OAuth callback
GET/POST  /api/auth/callback/notion   — Notion OAuth callback
POST      /api/documents/:id/publish  — Publish & sync to external tools
```

### Supabase Realtime (WebSocket)

```
-- Client subscribes to Postgres changes via Supabase Realtime
supabase.channel('sidebar')
  .on('postgres_changes', { table: 'documents', filter: 'workspace_id=eq.xxx' })  — Doc updates
  .on('postgres_changes', { table: 'entities', filter: 'workspace_id=eq.xxx' })   — New entities
  .on('broadcast', { event: 'draft-stream' })                                      — Streaming LLM tokens
  .subscribe()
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
| **Credential Storage** | OAuth tokens stored via **Supabase Vault** (encrypted secrets management). Refresh token rotation on expiry. |
| **RBAC Enforcement** | **Row Level Security (RLS)** on every table scoped by `workspace_id` and `workspace_members.role`. Enforced at database level — no bypassing from any API surface. |
| **Data Isolation** | All queries inherently scoped by RLS. pgvector similarity searches include `workspace_id` filter in the query. |
| **Auth** | Supabase Auth with JWT tokens. Extension and web app share auth session. Edge Functions validate JWT via `supabase.auth.getUser()`. |
| **Audit Log** | Postgres trigger-based audit log table; logs data access, integration syncs, and document generation events. |
| **SOC 2 Prep** | Supabase is SOC 2 Type II certified. Structured logging via Supabase Dashboard + Logflare. Encryption in transit (TLS 1.3) and at rest (AES-256) handled by Supabase. |

---

## 9. Testing Strategy

| Level | Tool | Scope |
|---|---|---|
| Unit | Vitest | Entity extraction logic, relevance scoring, RICE calculations, utility functions |
| Integration | Vitest + Supabase local (CLI) | Adapter sync flows, RLS policy validation, RPC function tests, queue processing |
| Edge Functions | Deno test + Supabase CLI | Edge Function request/response contracts, auth enforcement |
| E2E | Playwright | Extension sidebar interactions, web dashboard flows, integration OAuth flows |
| Load | k6 | Concurrent context queries, draft generation under load |
| LLM Output | Custom eval harness | Citation accuracy, entity extraction recall/precision, draft quality scoring |
| RLS | pgTAP (Postgres testing) | Verify RLS policies enforce workspace isolation and role-based access correctly |

**CI Pipeline:** Every PR runs unit + integration + RLS tests via `supabase db test`. E2E runs on merge to `main`. Load tests run weekly.

**Local dev:** `supabase start` spins up a full local Supabase stack (Postgres, Auth, Realtime, Edge Functions) for testing without touching production.

---

## 10. Deployment & Infrastructure

### Local Development

```bash
supabase start      # Local Supabase stack (Postgres, Auth, Realtime, Edge Functions)
pnpm dev            # Turborepo: starts web + extension in parallel
```

No Docker Compose needed — `supabase start` handles everything via the Supabase CLI.

### Staging / Production

| Component | Service | Notes |
|---|---|---|
| Database | **Supabase** (managed PostgreSQL) | pgvector enabled; connection pooling via PgBouncer (built-in) |
| Auth | **Supabase Auth** | JWT-based; supports email, Google, GitHub providers |
| Realtime | **Supabase Realtime** | Postgres CDC → WebSocket; handles sidebar live updates |
| Edge Functions | **Supabase Edge Functions** (Deno) | Webhook handlers, LLM calls, integration sync logic |
| Secrets | **Supabase Vault** | Encrypted storage for OAuth tokens and API keys |
| Web App | **Vercel** | Edge deployment, ISR for dashboard; connected to Supabase via `@supabase/ssr` |
| Queue Worker | **Fly.io** or **Railway** (lightweight) | Long-running Node.js process for pg-boss job processing (entity extraction, embedding generation) |
| Monitoring | **Supabase Dashboard** + **Logflare** | Built-in query performance, auth logs, Realtime metrics |
| Error Tracking | **Sentry** | Frontend + Edge Functions |
| CDN | **Vercel Edge Network** | Static assets; extension update manifest |

> **Why a separate worker?** Supabase Edge Functions are designed for short-lived request/response cycles (max 150s). The entity extraction and embedding pipeline involves long-running LLM calls best suited to a persistent worker process consuming pg-boss jobs. A lightweight deployment on Fly.io or Railway keeps costs low.

### Chrome Extension Distribution

- Chrome Web Store (public or unlisted for beta)
- Auto-update via CWS; version pinned to API compatibility

---

## 11. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| LLM hallucination in generated docs | High | High | Mandatory citations; user review before publish; confidence indicators |
| Integration API changes / deprecations | Medium | Medium | Adapter abstraction layer; integration health monitoring; versioned adapters |
| Latency > 2s for suggestions | Medium | High | Streaming responses; Supabase PgBouncer pooling; pre-compute context for active pages |
| Low adoption (< 40% WAU) | Medium | High | Onboarding wizard; Slack notifications for value moments; PM champion program |
| Data breach / credential leak | Low | Critical | Supabase Vault + RLS + SOC 2 certified infra; regular pen testing; audit logs |
| Postgres graph traversal performance at scale | Low | Medium | Index optimization on `entity_relationships`; archive stale entities; migrate to Neo4j if recursive CTEs become a bottleneck beyond MVP |
| Supabase plan limits (DB size, Edge Function invocations) | Medium | Medium | Monitor usage via Supabase Dashboard; upgrade plan proactively; offload heavy batch work to worker process |
| Notion polling misses real-time updates | Medium | Low | Reduce polling interval for active users; investigate Notion API updates |
| pg-boss queue reliability | Low | Medium | pg-boss is battle-tested on Postgres; monitor job failure rates; dead-letter queue for failed jobs |

---

## Appendix: Monorepo Structure

```
Project-atlas/
├── apps/
│   ├── web/                    # Next.js dashboard
│   │   ├── app/                # App router pages
│   │   │   ├── (auth)/         # Auth pages (login, signup)
│   │   │   ├── (dashboard)/    # Protected dashboard routes
│   │   │   └── api/            # Next.js API routes (OAuth callbacks)
│   │   ├── components/         # React components
│   │   └── lib/                # Supabase client helpers, utilities
│   ├── worker/                 # pg-boss job processor (Node.js)
│   │   ├── jobs/               # Job handlers
│   │   │   ├── entity-extraction.ts
│   │   │   ├── embedding-generation.ts
│   │   │   └── integration-sync.ts
│   │   ├── services/           # Business logic
│   │   │   ├── context/        # Context Engine
│   │   │   ├── synthesis/      # Synthesis Engine (shared with Edge Functions)
│   │   │   └── priority/       # Priority Engine
│   │   └── adapters/           # Integration adapters
│   │       ├── slack/
│   │       ├── jira/
│   │       └── notion/
│   └── extension/              # Chrome extension
│       ├── manifest.json
│       ├── content/            # Content scripts (sidebar injection)
│       ├── background/         # Service worker (Supabase client init)
│       └── popup/              # Extension popup UI
├── packages/
│   ├── shared/                 # Shared TypeScript types & utilities
│   │   ├── types/              # Entity types, API contracts (generated via supabase gen types)
│   │   ├── adapters/           # Adapter interface definitions
│   │   └── utils/              # Shared helpers
│   └── ui/                     # Shared UI component library
│       └── components/         # Design system components
├── supabase/
│   ├── config.toml             # Supabase project config
│   ├── migrations/             # SQL migrations (schema, RLS policies, indexes)
│   ├── functions/              # Supabase Edge Functions (Deno)
│   │   ├── webhooks-slack/     # Slack Events API handler
│   │   ├── webhooks-jira/      # Jira webhook handler
│   │   ├── synthesis-draft/    # Draft generation (LLM)
│   │   ├── synthesis-refine/   # Section refinement (LLM)
│   │   └── context-extract/    # Entity extraction trigger (enqueues pg-boss job)
│   ├── seed.sql                # Development seed data
│   └── tests/                  # pgTAP tests for RLS policies
├── turbo.json                  # Turborepo config
├── pnpm-workspace.yaml         # pnpm workspace config
├── package.json                # Root package.json
├── .github/
│   └── workflows/              # CI/CD pipelines
├── DEVELOPMENT_PLAN.md         # This file
└── .gitignore
```
