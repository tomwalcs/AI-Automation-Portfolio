# Agentic Sales Prospecting & Outreach Workflow

> **⚠️ Important Note:** This repository contains a **sanitized demonstration sample** of a commercial B2B prospecting system. All confidential information, proprietary data, customer details, and sensitive configurations have been removed or anonymized. This version is intended for demonstration purposes only and does not represent the full production system.

## Overview
An end-to-end, LangGraph-based agentic sales workflow that automates the core prospecting pipeline: **company discovery → ICP qualification → validation → tailored outreach drafting**.  
This sanitized demo represents a solution designed for **high-volume B2B prospecting** with strong quality controls and consistent execution.

## Business Impact
The workflow replaces a manual process (research → qualification → stack/context analysis → message drafting) that typically required **tens of minutes per lead**.  
In pilot usage, it delivered **material productivity gains**—including approximately **50–70% reduction in manual effort**—while improving consistency and scalability of outreach operations.


## Workflow Architecture

The system orchestrates four specialized AI agents using LangGraph to automate the entire sales prospecting process:

### 1. Prospector Agent
**Deterministic discovery via search API**

- Executes structured search queries using Brave Search API
- Applies intelligent filtering and domain deduplication
- Extracts structured lead metadata: domain, vertical signals, runtime/interop hints
- Exports structured prospect data for downstream processing

**Output:** Raw prospect CSV with company metadata and discovery signals

### 2. Scorer Agent
**AI-driven ICP qualification with enrichment**

- Uses OpenAI models to score prospects (0–100) against Ideal Customer Profile criteria
- Generates structured outputs with tiering: **Green** (high-fit), **Yellow** (medium-fit), **Red** (low-fit)
- Optional enrichment via **dual scraping** (HTTP + JS-rendered/Playwright) to reduce false negatives
- Provides score breakdowns and reasoning for each prospect

**Output:** Scored and tiered prospect CSV with qualification reasoning

### 3. Validator Agent
**Higher-rigor review for top-tier leads**

- Performs additional validation on high-scoring prospects (Green tier)
- Maximizes "ready-to-contact" reliability before spending credits/time on outreach
- Applies stricter criteria and cross-validation checks
- Ensures only the highest-quality leads proceed to outreach

**Output:** Validated prospect list ready for outreach

### 4. Writer Agent
**Tailored outreach message generation with RAG**

- Generates highly tailored email/LinkedIn drafts by combining:
  - Prospect metadata retrieved from web scraping
  - **Dual RAG retrieval** over product/technical documentation
  - Customer context and use case patterns
- Uses **two RAG systems** as tools:
  - Product/technical documentation RAG for solution alignment
  - Customer success patterns RAG for relevant use cases and messaging
- Includes guardrails and human approval workflow before sending
- Creates personalized messages that reference specific company signals and technical stack

**Output:** Drafted outreach messages ready for review and approval

## End-to-End Process Flow

```
┌─────────────────┐
│  Prospector     │ → Discovers companies via search API
│  Agent          │ → Filters & deduplicates
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scorer Agent   │ → Scores against ICP (0-100)
│                 │ → Enriches with dual scraping
│                 │ → Assigns tiers (Green/Yellow/Red)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validator      │ → Validates top-tier leads
│  Agent          │ → Ensures ready-to-contact quality
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Writer Agent   │ → Retrieves company metadata
│  (Dual RAG)     │ → Queries product/tech docs RAG
│                 │ → Queries customer patterns RAG
│                 │ → Generates tailored message
└────────┬────────┘
         │
         ▼
   Human Review
   & Approval
```

## Key Technical Components

### LangGraph Orchestration
- **Modular Workflow Architecture**: Each agent (Prospector, Scorer, Validator, Writer) operates as an independent, standalone LangGraph workflow
- **Note**: This version implements modular workflows without a parent orchestrator/coordinator. Agents can be run independently or chained manually via scripts
- State-based workflow management per agent
- Error handling and retry logic within each workflow
- Parallel processing where applicable

### Retrieval-Augmented Generation (RAG)
- **Product/Technical Documentation RAG**: Enables Writer Agent to reference specific product capabilities and technical details
- **Customer Success Patterns RAG**: Provides relevant use cases, messaging templates, and customer context
- Both RAGs are queried with prospect metadata to generate highly contextual outreach

### Dual Web Scraping
- **HTTP-based scraping**: Fast extraction of static content
- **JS-rendered scraping (Playwright)**: Captures dynamic content and reduces false negatives
- Used by Scorer Agent for enrichment and Writer Agent for company metadata retrieval

### Structured AI Outputs
- JSON schema validation for scoring outputs
- Tier classification with confidence levels
- Reasoning and breakdowns for transparency
- Guardrails to ensure quality and compliance

## Scalability & Performance

- **Target throughput**: 500–1,000 qualified leads/month
- **Efficiency gain**: 70–80% reduction in manual effort per lead
- **Time savings**: From 30–35 minutes/lead (manual) to automated pipeline
- **Quality**: High precision through multi-stage validation and AI scoring

## Technologies

- **LangGraph**: Multi-agent workflow orchestration
- **LangChain**: LLM integration and tooling
- **OpenAI GPT**: AI scoring, reasoning, and content generation
- **RAG Systems**: Vector databases and retrieval for documentation and customer context
- **Brave Search API**: Company discovery
- **Playwright**: JS-rendered web scraping
- **Python**: Core implementation language

## Notes

- This is a demonstration version with sanitized data
- Production configurations, customer data, and sensitive information have been removed
- Output directories and API keys are gitignored
- The system is designed for B2B sales teams requiring scalable, high-quality prospecting

### Sample Limitations

This demonstration sample includes:
- **Prospector Agent**: Full implementation
- **Scorer Agent**: Full implementation

This demonstration sample does **not** include:
- **Validator Agent**: Not included in this sample (has similar function to Scorer Agent, performing higher-rigor validation on top-tier leads)
- **Writer Agent**: Not included in this sample. The Writer Agent uses two RAG systems as tools (product/technical documentation RAG and customer success patterns RAG), but these RAGs are maintained in a separate project

## License

This is a demonstration sample. For commercial use or questions, please contact the repository owner.
