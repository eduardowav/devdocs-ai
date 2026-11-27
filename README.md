# devdocs-ai

A Q&A assistant for the **FastAPI** and **Supabase** documentation that answers developer questions and **cites the exact section** it used.

> Built in public during a 12-week AI engineering study plan (Dec 2026 – Feb 2027). This repo grows every week.

## Why

Docs answers are only useful if you can check them. Every answer here must point to the section it came from, and the system is measured (retrieval quality, answer quality, cost and latency) instead of judged by feel.

## Stack (planned)

- **API:** Python, FastAPI
- **Data:** Supabase (Postgres + pgvector)
- **LLM:** Gemini, behind a small provider-agnostic layer (`llm.py`), with Groq as fallback
- **Frontend:** React + Vite + TypeScript

## Roadmap

- [ ] **v0 · Week 1:** call an LLM properly: structured output, retries, a `/classify` endpoint
- [ ] **v1 · Week 2:** RAG from scratch: chunking, embeddings, pgvector, answers with citations
- [ ] **v2 · Week 3:** better retrieval: hybrid search and reranking
- [ ] **v3 · Week 4:** evals: golden set and quality checks running in CI
- [ ] **v4 · Week 8:** cost and latency: caching and a before/after report
- [ ] **v5 · Week 10:** production: deploy, observability and fallback between providers

## Status

🚧 Starting on **Nov 30, 2026**.
