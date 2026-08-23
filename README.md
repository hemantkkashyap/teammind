# TeamMind

**Multi-Tenant, RAG-Powered Engineering Knowledge Assistant**

> 🚧 **Status: In Development** — actively being built. See [Roadmap](#roadmap) for current progress.

TeamMind lets engineering teams upload their internal documentation and query it in natural language via a secure, tenant-isolated retrieval-augmented generation (RAG) pipeline. Each team's data is isolated, access-controlled by role, rate-limited, and audit-logged.

---

## Problem

Developers lose a significant share of their working time hunting for project context — outdated docs, scattered wikis, and knowledge that only lives in someone's head. New hires in particular take weeks to become productive because they can't quickly find answers to basic questions about a codebase or process.

TeamMind addresses this directly: teams upload their existing docs once, and any team member can ask natural-language questions and get accurate, source-cited answers in seconds.

## Features (planned / in progress)

- 🔐 Multi-tenant authentication — JWT access + refresh tokens, tenant-isolated data access
- 👥 Role-based access control (admin / member / viewer)
- 🚦 Per-tenant rate limiting (Redis-backed sliding window)
- 📝 Audit logging for all sensitive actions
- 📚 Document ingestion pipeline — chunking + embedding via OpenAI Embeddings API
- 🔍 Semantic search over team docs using pgvector similarity search
- 💬 `/ask` endpoint — natural-language Q&A with source-cited answers
- 🐳 Fully containerized, CI-tested, deployed on Render (free tier)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Database | PostgreSQL (Neon) + pgvector |
| Cache / Rate Limiting | Redis (Upstash) |
| AI / RAG | OpenAI Embeddings API + Chat Completions API |
| Auth | JWT, bcrypt |
| Infra | Docker, GitHub Actions CI, Render |

## Architecture

```
Client
  │
  ▼
FastAPI App ──► Auth Middleware (JWT validation, tenant + role context)
  │
  ├──► Auth Service (signup / login / refresh / invite / RBAC)
  │
  ├──► Ingestion Pipeline
  │       Document Upload → Chunking → OpenAI Embeddings → pgvector (tenant-scoped)
  │
  └──► Query Pipeline (/ask)
          Question → Embed → pgvector Similarity Search (tenant-scoped)
                   → Top-k chunks + question → OpenAI Chat API
                   → Answer + source citations
```

## Getting Started

```bash
# Clone
git clone https://github.com/hemantkkashyap/teammind.git
cd teammind

# Environment
cp .env.example .env   # fill in DATABASE_URL, REDIS_URL, OPENAI_API_KEY, JWT_SECRET

# Run locally with Docker
docker compose up --build

# Run migrations
alembic upgrade head
```

API docs available at `http://localhost:8000/docs` once running.

## Roadmap

- [ ] **Sprint 0** — Project setup, DB/Redis connections, Docker, CI
- [ ] **Sprint 1** — Multi-tenant auth (signup, login, JWT, tenant isolation)
- [ ] **Sprint 2** — RBAC, rate limiting, audit logging
- [ ] **Sprint 3** — Document ingestion & RAG pipeline
- [ ] **Sprint 4** — Testing, deployment, metrics, documentation

Full sprint/ticket breakdown tracked internally (50 tickets across 5 sprints).

## License

MIT

## Author

**Hemant Kumar Kashyap** — [github.com/hemantkkashyap](https://github.com/hemantkkashyap) · [www.hkashyap.in](https://www.hkashyap.in)
