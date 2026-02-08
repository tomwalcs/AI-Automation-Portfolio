# Technical and business assistant 

> **Note:** This is a sanitized portfolio project demonstrating a Retrieval-Augmented Generation (RAG) system for complex technical ecosystems. All proprietary business logic and sensitive documentation have been replaced with generic samples.

This project is a documentation assistant that answers natural-language technical questions with concise, code-focused responses grounded strictly in local markdown documentation.  
It is designed for multi-runtime ecosystems and supports cross-language scenarios (for example: integrating components across .NET, Java, Python, Node.js, C++, and other runtimes).

---

## What this project demonstrates

- End-to-end **RAG engineering** for technical documentation
- **Hybrid retrieval** (semantic + lexical + diversity reranking)
- **Runtime-aware retrieval filtering** for cross-language questions
- Retrieval-grounded answer generation with strong hallucination control
- Practical observability (retrieval diagnostics + usage/cost tracking)
- Production-style UX via a lightweight Gradio chat interface

---

## Core Features

### 1) Hybrid Retrieval Pipeline
- Vector retrieval with embeddings in a local Qdrant index
- BM25 lexical scoring for exact-term reinforcement
- MMR re-ranking to reduce redundant chunks and improve diversity

### 2) Smart Runtime Detection
- Detects runtime signals in user queries (e.g., .NET, Java, Python, Node.js, C++, etc.)
- Applies runtime-aware retrieval filters when runtime intent is explicit
- Falls back to broader search when runtime intent is ambiguous

### 3) Retrieval-Grounded Answers
- Answers are constrained to retrieved context
- Emphasis on concise, implementation-oriented guidance
- API names and technical terms preserved from source docs

### 4) Incremental Indexing
- Supports incremental ingestion of new/changed documents
- Full rebuild option for structural documentation updates
- Reduces re-index cost and improves iteration speed

### 5) Developer-Focused UI
- Chat-style interface for technical Q&A
- Controls for initialization and full reindex
- Diagnostics panel for filters, retrieval context, and usage telemetry

---

## Repository Structure (Sanitized)

- `product_tech_rag.py`  
  Main application entry point: loading docs, metadata enrichment, chunking, indexing, retrieval orchestration, and UI.

- `knowledge_base/`  
  Sanitized sample documentation only (generic technical and business-context examples).

- `qdrant_tech_db/`  
  Local on-disk vector database generated from indexed sample docs.

- `metadata_formatter.py`  
  Utility for metadata/frontmatter normalization.

- `requirements.txt`  
  Python dependencies.

---

## How it works (High-level)

1. **Load docs** from the local markdown knowledge base  
2. **Normalize/enrich metadata** (runtime/domain/category tags)  
3. **Chunk documents** with overlap for retrieval quality  
4. **Embed + index** chunks into local Qdrant  
5. **Retrieve context** using hybrid strategy (vector + BM25 + MMR)  
6. **Generate grounded answer** from retrieved context only  
7. **Display diagnostics** (filters applied, retrieval summary, usage)

---

## Typical Usage

- Initialize index for current session
- Ask technical questions about APIs, setup, and cross-runtime integration
- Rebuild index after significant documentation structure changes
- Use diagnostics to inspect retrieval behavior and improve doc coverage

---

## Tech Stack

- Python
- LangChain
- Qdrant (local vector store)
- BM25-based lexical retrieval
- Gradio
- OpenAI API (embeddings + chat model)

---

## Public-Repo Safety Notes

- This repo contains **sample/sanitized documentation only**
- No client-specific manuals, internal policies, or proprietary playbooks
- No production credentials, internal URLs, or private identifiers
- Architecture and patterns are preserved for demonstration purposes

---

## Scope Clarification

This project showcases the **technical RAG architecture and retrieval strategies**.  
It does not include customer-specific deployment settings, proprietary prompt libraries, or private operational workflows.
