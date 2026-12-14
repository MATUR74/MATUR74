**English** | [Русский](README_RU.md)

# Vadim Rafikov

AI Engineer & Integrator. I design and build applied AI — voice, RAG, edge — and take it to a working version under real constraints: unreachable APIs, tight resources, closed networks.

Five public repositories, 333 tests, CI on every push. Every number below can be re-run from the code.

## Projects

### [RAG + AI agent platform](https://github.com/MATUR74/rag-agent-platform) — corporate knowledge base with honest refusals

Python · FastAPI · PostgreSQL + pgvector · Redis Streams · LangGraph · Langfuse · MinIO

Multi-tenant RAG over corporate documents. Access rules and the active document version are
filtered in SQL before vector distance is computed, a new version is switched blue/green, and a
reranker score decides whether the generative model is called at all — below the threshold the
service returns a fixed refusal instead of inventing an answer. PII is masked before the LLM
call, refunds and tickets go through human approval, every answer has a Langfuse trace.
Demo stand with 12 documents and 3 roles: 25/25 acceptance questions, 0 cross-role leaks; a
160-question Golden Set checks retrieval and refusals and passes 157, with the three misses
listed in the report. 253 tests, CI on every push. MIT.

Measured numbers, the architecture on one page and the gaps that are still open: [Evidence page](https://matur74.github.io/rag-agent-platform/).

### [DevPulse](https://github.com/MATUR74/devpulse) — engineering productivity dashboard

React · Cloudflare Workers · D1 · GitHub and GitVerse webhooks · LLM + Composio

Collects events from two platforms through signed webhooks, writes summaries and shows where work
stalls. If Composio is unavailable, a fallback path takes over and the dashboard keeps working.
Public OpenAPI/Swagger spec, data behind a key; 23 unit tests, CI on every push. The API is
deployed and answering — the endpoint and the Swagger screen are in the repository.

### [Voice assistant](https://github.com/MATUR74/ai-chrome-assistant) — Chrome MV3 + FastAPI

Python · FastAPI · LangGraph · SSE · Whisper · Langfuse

Thin client, thick server: keys and orchestration stay on the backend and never reach the browser.
The request carries the open page's context, the answer streams over SSE, RU/EN switch without losing
history. Voice in and out; every request is traced in Langfuse. 28 offline tests, CI on every push.

### [NurtureAI](https://github.com/MATUR74/nurture-ai) — voice RAG assistant for parents

FastAPI · Next.js · Whisper on CPU · lexical retrieval

A structured interview where each question builds on the previous answer. The report cites its
sources and has no invented author. Whisper runs locally on CPU — audio never leaves the machine.
Prompt-injection guard, Pydantic validation, retry. 22 offline tests, CI on every push.

### [Autonomous agent infrastructure](https://github.com/MATUR74/ai-agent-infrastructure)

Cloudflare Workers · Docker · Python · D1 · Telegram

A cron agent with retry and exponential backoff, a kill-switch without redeploy, daily delivery to
Telegram. Two custom relays instead of third-party proxies: host allowlist, IP checks, end-to-end
TLS. The container is non-root with a read-only filesystem and cap-drop ALL. 7 unit tests, CI on every push.

---

## How I work

1. **SPEC** — requirements, data schema and acceptance criteria before the first line of code.
2. **Skeleton** — service, infrastructure, API contracts and database schema.
3. **Integration** — LLM pipelines and external services; provider swap through an adapter.
4. **Audit** — tests, edge cases, secret checks. I accept the result, not the agent.

Practices: SPEC-driven, contract tests, secret hygiene, LLM security, review of agent-written code.

## Stack

**AI / LLM:** LangGraph · RAG · Whisper · MCP · Langfuse · OpenAI-compatible APIs  
**Backend:** Python · FastAPI · Pydantic · REST/OpenAPI · SSE · webhooks · SQL  
**Data:** PostgreSQL + pgvector · Redis Streams · S3/MinIO · Alembic  
**Frontend:** React · Next.js · TypeScript · Tailwind · Chrome MV3  
**Infrastructure:** Cloudflare Workers · D1 · Docker · CI · Linux

---

## Contacts

matur74@inbox.ru · [github.com/MATUR74](https://github.com/MATUR74) · UTC+7 · remote
