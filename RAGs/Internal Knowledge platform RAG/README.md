# Customer Knowledge Base Assistant (RAG + Structured Data + Document Processing)

> **Sanitized Portfolio Version:** This repository is a public demonstration artifact.  
> All client-specific content, private operational workflows, credentials, identifiers, and proprietary configurations have been removed or anonymized.

## Overview

This project demonstrates a production-style **knowledge assistant** that combines:

- Retrieval-Augmented Generation (RAG) over internal-style documentation
- Structured business querying with **SQLite**
- Document ingestion and normalization (including PDF-derived content)
- Gmail-thread ingestion for continuously updated communication context
- Incremental indexing with hash-based change tracking
- A unified chat + operations interface for business users

The system is designed to produce reliable, retrieval-grounded answers and lightweight analytics across customer-related knowledge domains.

---

## What this project demonstrates

- End-to-end **Applied GenAI architecture** for enterprise knowledge workflows
- **Hybrid retrieval** (dense vector + lexical + diversity reranking)
- Fusion of **unstructured corpora** (docs/messages) with **structured SQL data**
- **Incremental vector maintenance** for scalable updates
- **Hash/state JSON tracking** for selective re-indexing
- Gmail-thread ingestion and synchronization patterns
- Operational UX for ingestion, querying, and lifecycle management
- Privacy-aware engineering with sanitized artifacts

---

## High-Level Architecture

```mermaid
flowchart TD
    A[Business Content Sources<br/>Docs, Gmail Threads, Business Records] --> B[Ingestion & Normalization Layer]
    B --> C[Knowledge Stores<br/>Markdown/YAML + SQLite + Qdrant]
    C --> D[Indexing Controller<br/>Chunking, Embeddings, Hash Tracking]
    D --> E[Retrieval Layer<br/>Vector + BM25 + MMR + Metadata Filters]
    E --> F[LLM Generation Layer<br/>Grounded Responses]
    F --> G[Gradio Web Interface<br/>Chat + Operations]
```

---

## Data Domains Covered (Sanitized)

- Customer communication history (email/thread-style data)
- Commercial document artifacts (invoice/offer-style documents)
- Company profile and support context records
- Contact/leads-style extracted entities
- Structured invoice and customer status data for analytics

---

## Functional Scope

### 1) Multi-Source Ingestion & Normalization
- Ingests text-rich business artifacts from multiple channels
- Includes Gmail-thread ingestion workflow for communication knowledge capture
- Standardizes metadata (company/domain/type/date-style attributes) for retrieval consistency
- Supports controlled updates to keep the knowledge base current

### 2) Incremental Indexing & Hash-Based Change Tracking
- Tracks document state using hash/version metadata (JSON state file pattern)
- Re-indexes only new/changed content (avoids unnecessary full rebuilds)
- Supports selective refresh/reindex operations via UI controls
- Improves indexing efficiency, update latency, and token/compute cost profile

### 3) Hybrid Retrieval Stack
- Dense semantic retrieval over embeddings stored in **Qdrant**
- Lexical retrieval reinforcement with **BM25** for exact-term sensitivity
- **MMR** reranking to improve diversity and reduce duplicate context
- Metadata-aware filtering for scoped retrieval (e.g., company/doc category views)

### 4) Grounded Q&A Pipeline
- Retrieved context is injected into the prompt context window
- Answer generation is constrained to retrieved evidence to reduce hallucination risk
- Focus on concise, implementation-oriented responses
- Lightweight telemetry for retrieval behavior and usage/cost visibility

### 5) Structured Analytics Layer
- SQL-backed queries for invoice/customer reporting scenarios
- Basic operational analytics for customer segmentation and revenue-oriented views
- Complements unstructured retrieval with deterministic record-level analysis

### 6) Unified UI / Ops Experience
- Chat workflow for question-answering
- Data management views for ingestion and content maintenance
- Operational controls for selective reindex/update behavior
- Visibility into indexing status and update outcomes

---

## End-to-End Flow

```text
Source Data (documents, Gmail threads, business records)
        ↓
Ingestion + Metadata Normalization
        ↓
Hash/Version Check (JSON state tracking)
        ↓
Chunking + Embedding + Incremental Qdrant Update
        ↓
Hybrid Retrieval (Vector + BM25 + MMR + Metadata Filters)
        ↓
Grounded LLM Response Generation
        ↓
Gradio UI (chat, review, operations, analytics)
```

---

## Representative Technology Stack

- **Python**
- **Gradio** (web interface)
- **LangChain-style orchestration patterns**
- **Qdrant** (local vector database / ANN retrieval)
- **SQLite** (structured storage and reporting)
- **OpenAI APIs** (embeddings + chat model)
- **Gmail API / OAuth2 patterns** (thread ingestion + synchronization)
- Supporting libraries for PDF parsing, text processing, and visualization

---

## Deployment & Security Posture (Demo-Safe)

- Sanitized sample data only (no real customer material)
- No production secrets in repository
- Environment-based secret/config management pattern
- Local/demo-oriented runtime for showcase purposes
- Separation of architecture demonstration from private operational setup

---

## Public Repository Safety Notes

This public version intentionally excludes:

- Production credentials, tokens, and private endpoints
- Customer-identifying data and internal communications
- Proprietary prompt assets and internal decision rules
- Organization-specific runbooks and operational procedures
- Internal schemas/thresholds not required for portfolio review

The repository is designed to showcase **engineering patterns and architecture quality**, not production internals.

---

## Why this matters for AI Engineering

This project demonstrates practical delivery of a business-facing AI system that integrates:

- RAG architecture with hybrid retrieval quality controls
- Structured + unstructured data fusion (Qdrant + SQLite)
- Incremental indexing with hash/state-driven update control
- Gmail-thread knowledge ingestion and synchronization
- Grounding, observability, and operational UX

It reflects real-world concerns of reliability, maintainability, scalability, and privacy-aware implementation in Applied GenAI systems.
