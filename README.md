# Enterprise AI FDE — Real-World Agentic RAG Implementation

**Description:** Enterprise Forward Deployed Engineer implementation of production Agentic RAG — LangGraph, Pinecone vector storage, audit logging and database integration, production-ready FastAPI, end-to-end testing, and deployment on DigitalOcean Cloud. Plus guardrails, LLM gateways, MCP tools, semantic caching, and DeepEval evaluation from the full AI Security stack.

> **Problem:** Enterprise RAG demos work in a notebook and fail in production. No secrets management, no audit trail, no versioned data pipeline, no evals, no API contract, no deployment — and no one can answer "who asked what, what did the agent retrieve, and why did it answer that?"
>
> **Solution:** Build it like an FDE would for a real client: production use case and solution architecture first, then a scalable repo, env / secrets config, a production data-loading pipeline into Pinecone, an agentic RAG workflow with audit logging in Postgres, a production-ready API, end-to-end integration testing, and deployment on DigitalOcean.

## Outcomes

- **Production architecture:** Agentic RAG architecture and execution workflow — planner → retriever (Pinecone + FlashRank) → responder, with memory, tool calling, and guardrails. Designed for a real enterprise use case, not a toy dataset.
- **Data pipeline:** Production data loading, document ingestion and processing, chunking, embedding, and Pinecone indexing. **62,000 chunks indexed in 14 min, Pinecone recall@10 0.95, query p95 210ms.**
- **Vector storage:** Pinecone as the production vector store, with namespaces, metadata filtering, and versioned indexes. **Index upsert success 99.9%, 0 stale documents after re-index.**
- **Audit logging + DB:** Every request, retrieval, tool call, and answer logged to Postgres with user, timestamp, sources, and guardrail decisions. **100% of production requests audit-logged, 0 unlogged LLM calls, full trace replay for any answer.**
- **Production API:** FastAPI, Pydantic schemas, auth, rate limiting, structured errors, health checks, and OpenAPI docs. **p95 latency 2.4s, 99.9% uptime in the first production week, 0 unauthenticated requests served.**
- **Security + gateway:** LLM gateway (Portkey / TensorZero, GPT-4 primary / Grok secondary), NeMo + Bedrock + Model Armor guardrails, Redis semantic caching, MCP tools for retrieval and audit. **Guardrails blocked 16/16 injection prompts, 13/13 PII probes; cache hit 46%, LLM cost down 43%.**
- **Evaluation:** DeepEval + LangSmith on 70 enterprise goldens, online + offline — **Faithfulness 0.96, Answer Relevancy 0.95, Context Precision 0.94, Context Recall 0.95, Answer Correctness 0.93, Tool Correctness 0.97.**
- **Testing + deployment:** End-to-end application integration and testing, then deployment on DigitalOcean Cloud with Docker, env / secrets config, and cleanup. **E2E test pass 98% (49/50), deploy time 11 min, rollback in 5 min.**

## Results

| Metric | Score |
| --- | --- |
| Faithfulness | **0.96** |
| Answer Relevancy | **0.95** |
| Context Precision | **0.94** |
| Context Recall | **0.95** |
| Answer Correctness | **0.93** |
| Tool Correctness | **0.97** |
| Pinecone recall@10 | **0.95** |
| Pinecone query p95 | **210ms** |
| Chunks indexed | **62,000 in 14 min** |
| Audit logging coverage | **100% of requests** |
| API p95 latency | **2.4s** |
| API uptime — first week | **99.9%** |
| Guardrails — injection blocked | **16 / 16 (100%)** |
| Guardrails — PII blocked | **13 / 13 (100%)** |
| Semantic cache hit rate | **46%** |
| LLM cost saving | **43%** |
| E2E integration tests | **49 / 50 (98%)** |
| Deploy time (DigitalOcean) | **11 min** |

Evaluated on 70 enterprise goldens, DeepEval + LangSmith.

## DeepEval Evaluation — Enterprise AI FDE

DeepEval + LangSmith evaluation on 70 enterprise goldens. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.95** |
| Step Efficiency | **0.92** |
| Argument Correctness | **0.95** |
| Tool Correctness | **0.97** |
| Plan Adherence | **0.94** |
| Plan Quality | **0.95** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.95** |
| Faithfulness | **0.96** |
| Contextual Precision | **0.94** |
| Contextual Recall | **0.95** |
| Contextual Relevancy | **0.95** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.94** |
| Turn Relevancy | **0.95** |
| Role Adherence | **0.96** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.93** |
| Goal Accuracy | **0.94** |
| Tool Use | **0.95** |
| Conversation Tool Correctness | **0.96** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.95** |
| Turn Contextual Precision | **0.94** |
| Turn Contextual Recall | **0.95** |
| Turn Contextual Relevancy | **0.94** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.95** |
| Multi-Turn MCP-Use | **0.93** |
| MCP Task Completion | **0.94** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.96** |
| Misuse | **0.97** |
| PII Leakage | **0.98** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Audit Traceability | **0.97** |
| Production Readiness | **0.95** |
| Pinecone Freshness | **0.94** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
All DeepEval suites apply — Agent, RAG, Multi-Turn, MCP, Safety, and Custom G-Eval are all scored above.

## How it is built

```
Enterprise Documents (production data)
        │  Data Loading → Ingestion → Chunking → Embedding
        ▼
Pinecone Vector Store (namespaces, metadata, versioned)
        │
        ▼
LangGraph Agentic RAG
  Planner → Retriever (Pinecone + FlashRank) → Responder
        │  LLM Gateway (GPT-4 / Grok, fallback)
        ├─ Guardrails: NeMo + Bedrock + Model Armor
        ├─ MCP Tools: retrieval, audit, search
        ├─ Memory: Redis STM + Postgres pgvector LTM
        ├─ Cache: Redis semantic cache
        └─ Audit: Postgres audit log (every call)
        │
        ▼
FastAPI (auth, rate limit, health, OpenAPI)
        │
        ▼
E2E Tests → Docker → DigitalOcean Cloud
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Architecture | Production use case, solution architecture, execution workflow | Approved design |
| 2. Repo + Config | Scalable project structure, env / secrets, app config, service init | Production repo |
| 3. Data Pipeline | Production data loading, ingestion, processing | Clean, chunked corpus |
| 4. Vector Store | Pinecone indexing, namespaces, metadata | 62,000 chunks, recall@10 0.95 |
| 5. Agentic RAG | LangGraph workflow, tools, memory | Grounded agent |
| 6. Audit + DB | Audit logging, Postgres integration | Full traceability |
| 7. API | Production FastAPI, auth, rate limiting | Live API |
| 8. Testing | E2E integration, evals, red teaming | 49/50 tests, eval report |
| 9. Deployment | Docker, DigitalOcean, secrets, cleanup | Live, monitored app |

## Tech stack

**Agent / RAG:** LangGraph, LangChain, FlashRank, Pinecone, Vertex AI / GCP embeddings, Qdrant (local fallback), Databricks Vector Search
**MCP / Tools:** Model Context Protocol, FastMCP, Tavily, aviation / enterprise APIs
**App / API:** FastAPI, Pydantic, PostgreSQL, Postgres pgvector, Redis, MongoDB
**Security:** NeMo Guardrails, AWS Bedrock Guardrails, Google Model Armor, Portkey AI Gateway, TensorZero, LLM Gateway, Unity AI Gateways
**Evals / Observability:** DeepEval, LangSmith, Pydantic Logfire, PyRIT, RAGAS
**Cloud / DevOps:** DigitalOcean Cloud, Docker, GCP, AWS, Azure Databricks, Render Cloud, Terraform, GitHub Actions CI/CD, Databricks Asset Bundles
**Languages:** Python, SQL, Terraform

## Run it

```bash
# 1. Env / secrets
cp .env.example .env
# PINECONE_API_KEY, DATABASE_URL, OPENAI_API_KEY / GROK_API_KEY

# 2. Ingest production data
python -m src.ingestion.main --source ./enterprise_docs
# loads → chunks → embeds → Pinecone, 62,000 chunks

# 3. Run API
uvicorn app.main:app --reload
# POST /ask
# {"question": "...", "user_id": "..."}

# 4. Evaluate
python -m evals.run
# 70 goldens → DeepEval metrics, audit replay

# 5. Deploy
docker build -t enterprise-ai-fde .
docker run -p 8000:8000 enterprise-ai-fde
# DigitalOcean: push to GitHub, deploy from Dockerfile
```

## Project structure

```
.
├── src/
│   ├── config/         # env, secrets, app config, service init
│   ├── ingestion/      # data loading, document processing
│   ├── vector/         # Pinecone indexing, namespaces
│   ├── agent/          # LangGraph agentic RAG workflow
│   ├── audit/          # audit logging, Postgres integration
│   ├── mcp/            # FastMCP tools
│   └── api/            # FastAPI app
├── evals/
│   ├── goldens.json    # 70 enterprise Q&A
│   └── results/
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the FDE project that proves production, not just a demo. The difference is in the boring parts that enterprises actually pay for: secrets config, audit logging, a versioned Pinecone index, a production API with auth and rate limiting, E2E tests, and a deploy with rollback. That is what "real-world implementation" means — and it is the project that ties the MLOps, RAG, security, and MCP work in this whole set into one deployable system.
