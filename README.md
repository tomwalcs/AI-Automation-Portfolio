# AI Automation Portfolio — Agentic AI, RAG Platforms & Applied GenAI (Azure | Python)

> **Important confidentiality note (please read first):**  
> This public portfolio intentionally includes **UI artifacts and console/output evidence only**.  
> Source code, private datasets, credentials, customer identifiers, and proprietary operational details are excluded for confidentiality.

This repository presents sanitized, production-inspired AI engineering work across four complementary systems.  
Each project README explains architecture, technical decisions, and measurable engineering value at a high level.

---

## Portfolio Scope

This portfolio demonstrates practical delivery of Applied GenAI systems beyond notebooks, including:

- **Agentic orchestration** for business workflows
- **Advanced RAG engineering** (hybrid retrieval, filtering, reranking, incremental indexing)
- **Cloud microservices** and secure API integrations
- **Data pipelines** that combine unstructured + structured sources
- **Operational reliability patterns** (retry, batching, conflict handling, observability)

---

## Projects Included

## 1) Agentic Sales Prospecting & Outreach Workflow
**Focus:** LangGraph multi-agent automation for B2B lead discovery, qualification, validation, and tailored outreach drafting.

**Technical signals:**
- Multi-agent decomposition (Prospector / Scorer / Validator / Writer architecture)
- Structured outputs and scoring logic for downstream decisions
- Enrichment with static + dynamic web extraction patterns
- Dual-RAG usage for contextual message drafting
- Human-in-the-loop approval before outbound actions

---

## 2) Marketing Events Scheduler (Azure Functions + Microsoft Graph + low-code platform orchestration)
**Focus:** Cloud scheduling microservice that converts prepared promotion payloads into calendar execution plans.

**Technical signals:**
- Azure Functions (Python) HTTP microservice design
- Microsoft Graph calendar integration
- Workday-aware and conflict-aware scheduling logic
- Async processing, batching, and resilient retry/backoff behavior
- Secure integration via OAuth2/EasyAuth patterns

---

## 3) Customer Knowledge Base Assistant (RAG + SQLite + Document Processing)
**Focus:** Unified AI assistant over customer-style knowledge domains (communications, documents, and structured business records).

**Technical signals:**
- Multi-source ingestion patterns (including Gmail-thread knowledge ingestion)
- Hybrid retrieval over vector + lexical + reranking strategies
- Structured + unstructured fusion (SQLite + document corpus)
- Incremental indexing with **hash/state JSON tracking** for selective reindex
- Operational UI for query workflows and lifecycle management

---

## 4) Technical Documentation RAG (Multi-Runtime Integration)
**Focus:** Documentation-grounded assistant for cross-runtime technical Q&A.

**Technical signals:**
- Hybrid retrieval pipeline (semantic + lexical + diversity reranking)
- Runtime-aware retrieval filtering (e.g., .NET / Java / Python / Node.js / C++ contexts)
- Grounded-answer strategy for hallucination control
- Incremental indexing + diagnostics for maintainability and tuning
- Developer-facing chat UX for rapid technical lookup

---

## Cross-Project Engineering Capabilities

Across the portfolio, the recurring engineering strengths are:

- **Agentic system design:** decomposition into specialized components with explicit responsibilities
- **RAG quality engineering:** metadata-aware retrieval, hybrid ranking, and relevance/diversity balancing
- **Incremental data/index maintenance:** selective updates for cost and performance efficiency
- **Structured AI outputs:** schema-oriented responses for automation compatibility
- **Reliability engineering:** retries, batching, throttling, idempotent-safe patterns
- **Security-conscious integration:** OAuth2, environment-managed secrets, protected endpoints
- **Business-oriented implementation:** measurable productivity and consistency improvements

---

## Repository Layout (High Level)

```text
/
/
├── Agentic Sales Prospecting & Outreach Workflow/
├── Marketing Events Scheduler/
└── RAGs/
    ├── Customer Knowledge Base Assistant/
    └── Technical and business assistant/

```

Each subfolder contains its own sanitized README with project-specific architecture and artifact-level evidence.

---

## Sanitization & Safety

- Public artifacts are sanitized and anonymized
- No production credentials, private endpoints, or customer-identifying material
- No proprietary runbooks, internal prompt assets, or confidential configurations
- Technical patterns are preserved to show engineering competence without exposing sensitive IP

---

## Project-Level Documentation

For deeper architecture walkthroughs, sanitized diagrams and UI/output artifacts are provided per project README.
