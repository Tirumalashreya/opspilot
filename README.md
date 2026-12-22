# OpsPilot

**Production-grade AI Operations & Support Copilot** built incrementally (1 hour/day, 18 weeks) to cover **RAG Engineering**, **Agentic AI**, **Forward Deployed Engineering**, and practical **Software Design Patterns** inside one real system.

> Status: **v0.1 — Day 1 (Scaffold)** · Target: **v1.0 Cloud Launch**

## What OpsPilot Will Do
1. **Enterprise RAG (`pgvector`)** — messy PDFs/tables, SHA-256 incremental sync, inline citations, refusal rules, hybrid BM25 + vector + RRF, cross-encoder reranking, CRAG, Self-RAG, multimodal charts & mini Graph RAG.
2. **Safe Read-Only Text-to-SQL** — answers live billing, subscription & ticket-aggregation questions against Postgres.
3. **Agentic Workflows & MCP** — from-scratch ReAct loop, `Command` + `Registry` tools, short/long-term memory, LangGraph state/checkpoints/fan-out, standalone MCP server & dynamic MCP client.
4. **Event-Driven SaaS Workflow & HITL** — `POST /webhooks/ticket`, SaaS ticketing/Slack Adapters, idempotency keys, immutable `audit_logs`, and approve/edit/reject human-in-the-loop gates.
5. **Evals, Observability & Security** — 50-case golden set, calibrated LLM-as-judge, Ragas/DeepEval, `make eval` regression gate, OpenTelemetry/Langfuse tracing, PII redaction, JWT multi-tenancy, and **pre-filtered document ACLs** (`public` / `support` / `finance`).
6. **Ops & Cloud Deploy** — non-root Docker, `docker compose`, GitHub Actions CI + PR eval gate, role-switching demo UI, live cloud deployment, system design doc & FDE ROI case study.

## Architecture Layout
```text
opspilot/
├── app/
│   ├── api/            # FastAPI routes, SSE streaming, webhooks, DI auth
│   ├── llm/            # Strategy/Adapter LLMClient, router, CoR middleware, cache
│   ├── ingest/         # File/vision/audio ParserAdapters, chunker, SHA-256 sync
│   ├── rag/            # pgvector Repository (+ ACLs), hybrid RRF, rerank, CRAG/Self-RAG
│   ├── tools/          # ToolCommand ABC, ToolRegistry, SQL, dry-run actions, MCP client
│   ├── agent/          # From-scratch ReAct, LangGraph state/checkpoints, HITL
│   ├── integrations/   # SaaS ticketing & Slack Adapters + idempotency
│   ├── obs/            # Observer tracing hooks, OTel spans, PII redaction
│   └── prompts/        # Versioned YAML/MD prompts
├── mcp_server/         # Standalone Python MCP server exposing OpsPilot
├── evals/              # Golden dataset, judge, scorecards, agent trajectories, red-team
├── db/                 # Postgres + pgvector schema & seed data
├── corpus/             # Local messy docs (private files stay gitignored)
├── tests/              # Offline $0 DI pytest suite
└── docs/               # ADRs, architecture, threat model, system design, weekly logs
```

## Quickstart (Day 1)
```bash
cp .env.example .env   # add your LLM API key
uv sync
```

## Design Patterns Practiced
- **Strategy** · **Adapter** · **Command** · **Chain of Responsibility** · **Observer / Hooks** · **Repository** · **State & Registry** · **Dependency Injection**
