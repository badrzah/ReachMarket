# ReachGTM

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.2-1C3C3C?style=flat-square)](https://langchain-ai.github.io/langgraph/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-pgvector%20%2B%20RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

**AI-powered multi-agent Go-To-Market strategy platform.**  
Research → Strategy → Content. In minutes, not weeks.

---

## What is ReachGTM?

ReachGTM automates the Go-To-Market strategy pipeline that typically requires a marketing team, a sales consultant, and a copywriter working for days. You describe your company and upload your brand docs; **five AI agents** — **Orchestrator, Research, Strategy, Content, and Brand Alignment** — collaborate to produce a complete GTM strategy: market research, ICP definition, value propositions, competitive battlecards, cold email sequences, and LinkedIn posts.

Unlike one-shot prompting tools or template generators, ReachGTM uses a **stateful LangGraph multi-agent workflow** with persistent tenant memory, **pgvector RAG-based brand validation**, PostgreSQL **Row-Level Security**, and **real-time SSE streaming**.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router), TanStack Query 5, Zustand 5, Tailwind CSS 4 |
| **API** | FastAPI 0.136 (Python 3.11) |
| **Agents** | LangGraph 1.2 (`StateGraph` + conditional routing) |
| **LLM** | OpenAI `gpt-4o-mini` |
| **Embeddings** | `text-embedding-3-small` (1536 dims) |
| **Vector Store** | `pgvector` on PostgreSQL 16 (HNSW index, `m=16`) + Row-Level Security |
| **Cache / Rate Limit** | Redis 7 (sliding window, 100 req/min per tenant) |
| **MCP Tools** | Perplexity (research), Databar, Fetch, Attio (Phase 2) |
| **Observability** | LangSmith Cloud |
| **Deployment** | Cloudflare Workers / OpenNext (frontend) + Docker / Railway / VPS (backend) |

---

## System Architecture

```mermaid
flowchart LR
    FE[Cloudflare Workers / OpenNext<br/>Next.js 16 Frontend] -->|HTTPS| BE[FastAPI Backend :8000]
    BE -. SSE Stream .-> FE
    BE -->|HTTP| AG[FastAPI Agents<br/>LangGraph :8001]

    BE -->|asyncpg pool + RLS| PG[(PostgreSQL 16<br/>+ pgvector HNSW)]
    AG -->|asyncpg pool + RLS| PG
    BE <--> RD[(Redis 7<br/>Rate Limit & Cache)]
    AG <--> RD
```

---

## Multi-Agent Workflow

```mermaid
flowchart TD
    START([START]) --> ORCH[Orchestrator<br/>Routes Based on State]
    ORCH -->|No Research Yet| RES[Research Agent<br/>Perplexity MCP → ResearchReport]
    RES --> STRAT[Strategy Agent<br/>ICP, Channels, Battlecards]
    ORCH -->|Strategy Exists| CONT
    STRAT --> CONT[Content Agent<br/>Cold Emails & LinkedIn Posts]
    CONT --> BRAND[Brand Alignment Agent<br/>pgvector RAG Retrieval & Scoring]
    BRAND -->|Score < 0.7 · Max 2 Revisions| CONT
    BRAND -->|Validated Assets| DONE([END])
```

---

## Domain Model

| Table | Description |
|---|---|
| `companies` | One row per tenant (`plan` = free / pro / enterprise) |
| `users` | Multi-seat team members (`role` = owner / admin / member) |
| `sessions` | Refresh token store (30-day expiry) |
| `knowledge_documents` | Uploaded PDF / DOCX metadata |
| `document_chunks` | 512-word chunks with 1536-dim `pgvector` embeddings |
| `strategies` | Generated `GTMStrategy` JSON (one per session) |
| `content_assets` | Generated cold emails, LinkedIn posts, and assets |
| `company_memory` | Persistent key-value context across sessions |

Row-Level Security is enforced on all tenant tables via `SET LOCAL app.current_company_id = '{uuid}'`.

---

## Key Flows

1. **Register & Onboard:** `POST /auth/register` → JWT tokens → `/knowledge` → upload brand guide → indexed in `pgvector`.
2. **Generate GTM Strategy:** `POST /strategy/generate` → real-time SSE stream → 5 LangGraph agents collaborate → `ResearchReport` + `GTMStrategy` + `ContentAsset[]` persisted to PostgreSQL.
3. **Brand-Aligned Content:** `content` agent drafts assets → `brand_alignment` retrieves brand guide chunks → scores `0–1` → revises automatically if `< 0.7` (up to 2 passes) → approved.

---

## Project Structure

```text
ReachMarket/
├── shared/schemas.py          # Single source of truth — all Pydantic models
├── agents/                    # LangGraph agent service (port 8001)
│   ├── app/graph/             # StateGraph, 5 nodes, conditional routing
│   ├── app/prompts/           # System prompts per agent
│   └── app/tools/             # PgVectorRetriever, MCP client, skills
├── backend/                   # FastAPI backend (port 8000)
│   ├── app/api/               # auth, strategy, content, knowledge, chat routers
│   ├── app/middleware/        # TenantMiddleware (JWT→company_id), RateLimitMiddleware
│   ├── app/db/                # asyncpg pool, init.sql (tables + RLS + HNSW)
│   └── app/services/          # auth_service, knowledge_service, storage_service
├── frontend/                  # Next.js 16 App Router (port 3000)
│   ├── app/                   # Pages (auth, dashboard, strategy, content, knowledge)
│   ├── components/agent/      # Real-time agent progress & event feed
│   ├── hooks/                 # useAgentStream (SSE), useAuth
│   └── lib/                   # Axios API client, auth helpers
├── infra/
│   ├── docker-compose.yml     # 5 services with healthchecks
│   └── docker-compose.prod.yml# Production ECS resource limits & CloudWatch logging
├── docs/                      # Architecture, API, agents, deployment, epics
└── .github/workflows/         # CI (lint + test) and CD (ECR + ECS + OIDC)
```

---

## Local Setup

```bash
git clone https://github.com/badrzah/ReachMarket.git
cd ReachMarket
cp .env.example .env
# Required: OPENAI_API_KEY, JWT_SECRET (any 32-char random string)
docker compose -f infra/docker-compose.yml up --build
```

Verify services:

```bash
curl http://localhost:8000/health   # {"service":"backend","status":"ok"}
curl http://localhost:8001/health   # {"service":"agents","status":"ok"}
```

---

## Roles, Multi-Tenancy & MCP Tools

| Role | Register | Invite | Generate Strategy | Upload Knowledge | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| `owner` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `admin` | — | ✓ | ✓ | ✓ | — |
| `member` | — | — | ✓ | ✓ | — |

| MCP Tool | Provider | Used By | Phase |
|---|---|---|---|
| `perplexity.search` | Perplexity AI | Research agent | Phase 1 |
| `databar.enrich` | Databar | Research agent | Phase 1 |
| `fetch.url` | Fetch MCP | Research agent | Phase 1 |
| `attio.contacts` | Attio | Strategy agent | Phase 2 |

---

## Roadmap

- [x] **Phase 1 (MVP)** — LangGraph multi-agent graph, FastAPI, Next.js 16, `pgvector` + RLS, Docker, SSE streaming
- [ ] **Phase 2** — Multi-seat collaboration, CRM connectors (HubSpot, Attio)
- [ ] **Phase 3** — Analytics dashboard, A/B content variants, multi-region deployment

## Team

| Name | Role | Focus Area |
|---|---|---|
| **Yousef** | Architecture Lead | LangGraph, orchestration, infrastructure |
| **Nawaf** | Backend Engineer | FastAPI, PostgreSQL, auth |
| **Bader** | Frontend Engineer | Next.js 16, real-time SSE streaming UI |
| **Abdulrahem** | ML Engineer | RAG pipeline, `pgvector`, MCP tools |

## License

MIT © 2026 ReachGTM — see [`LICENSE`](LICENSE).
