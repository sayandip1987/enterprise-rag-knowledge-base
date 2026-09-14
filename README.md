# Internal Documentation Knowledge Base — AI-Powered Documentation Search
> ### What this repository is
>
> An engineering write-up of a production RAG system built and run internally, not
> the running code. The corpus is a company's internal product documentation and
> the deployment sits behind their SSO, so neither can be published.
>
> File paths named below (`scripts/ingest.ts`, `scripts/backup-qdrant.ts` and the
> rest) describe how that system is organised. They are not files in this
> repository — do not look for them here.
>
> The numbers — 2,441 chunks, 4.96/5.00 across a 19-test eval, 100% in-module
> precision after reranking — are measurements from that internal system. They are
> reported here as results, not as something you can reproduce from this repo.
>
> What you can take from it: the architecture, the failure modes, and the
> reasoning behind each decision, which is the part that transfers. For code you
> can actually run, see
> [spa-automation-toolkit](https://github.com/sayandip1987/spa-automation-toolkit),
> [amazon-connect-flow-tools](https://github.com/sayandip1987/amazon-connect-flow-tools)
> and [humanise-plugin](https://github.com/sayandip1987/humanise-plugin).


An enterprise-grade, RAG-powered Q&A platform that enables instant natural-language search across the client's internal product documentation. Built end-to-end from content extraction to production deployment.

> Live: [redacted].netlify.app · JWT-protected
> Build effort: ~4–6 hours, single owner, AI-assisted
> Internal-team users: ~25–30 PMs and engineers

## Project Outcome

- Transformed **757 pages** of scattered internal documentation into a conversational AI assistant
- Indexed **2,413 knowledge chunks** across **79 source documents** covering all **13 platform modules** — credit platform, microservices framework, core banking, transactions, repayments, statements, user lifecycle & auth, account, account holder, bundle, loans, instrument & tokens, PCI cardholder data, and platform infrastructure
- **PRD-to-Platform Mapping** — PMs upload a Product Requirements Document and instantly receive a structured mapping of all relevant services, APIs, events, configurations, and coverage gaps
- **Intent-aware retrieval** — LLM-based query router applies Qdrant metadata filters to scope search to relevant modules, eliminating cross-module noise
- **Two-stage ranking** — Retrieve top-15 via vector similarity, then rerank with GPT-4o-mini for 0–10 relevance scoring; final top-5 consistently from the correct module
- **Clickable source citations** — Every source badge links directly to the corresponding internal documentation page for one-click deep-dive
- **4.96/5.00 average quality score** across 19 rigorous test cases evaluating accuracy, relevance, source citation, completeness, hallucination resistance, and response time
- **92% search accuracy** across 12 sanity-check queries; **100% of top-5 from correct module** on all in-domain queries post-rerank
- **Zero hallucinations** — system reliably says "not found" for out-of-scope questions; noise queries score 0–1 on rerank vs. 7–10 for legitimate questions
- Deployed to production on Netlify with JWT authentication and serverless API routes

## Architecture

```
                       User Question / PRD Upload
                                 |
                                 v
                  +-------------------------------------------+
                  | Intent Router (GPT-4o-mini)               |  Extracts relevant module filter
                  +-------------------------------------------+
                                 |
                                 v  (parallel with embedding)
                  +-------------------------------------------+
                  | OpenAI Embeddings                         |  text-embedding-3-small (1536-dim)
                  +-------------------------------------------+
                                 |
                +---------------+----------------+
                |                                |
                v                                v
       +------------------+         +------------------------+
       | Q&A Flow         |         | PRD Analysis Flow      |
       | Embed + filter   |         | GPT-4o extracts 6-10   |
       | -> retrieve top-15|         | queries -> parallel    |
       +------------------+         | vector searches        |
                |                   +------------------------+
                v                                |
       +------------------+                      |
       | Reranker         |  GPT-4o-mini scores  |
       | (0-10 per chunk) |  each passage        |
       | -> top-5         |                      |
       +------------------+                      |
                |                                |
                +---------------+----------------+
                                |
                                v
                  +-------------------------------------------+
                  | Qdrant Cloud                              |  Filtered cosine search over 2,413 chunks
                  +-------------------------------------------+
                                |
                                v
                  +-------------------------------------------+
                  | GPT-4o                                    |  Grounded generation with clickable citations
                  +-------------------------------------------+
                                |
                                v
                  +-------------------------------------------+
                  | Next.js Chat UI                           |  Markdown + linked source badges + PRD reports
                  +-------------------------------------------+
```

## Tech Stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | Next.js 14, React 18, Tailwind CSS | Responsive chat UI with markdown rendering |
| Intent Router | GPT-4o-mini | Classifies query → returns module filter for scoped retrieval |
| Embeddings | OpenAI text-embedding-3-small | 1536-dimensional vector embeddings |
| Vector DB | Qdrant Cloud | Filtered cosine similarity search over 2,413 chunks (payload indexes on `module` and `source_file`) |
| Reranker | GPT-4o-mini | Second-stage 0–10 relevance scoring over top-15 → top-5 |
| LLM | GPT-4o | Context-grounded answer generation (1024 max tokens) |
| Auth | JWT (jsonwebtoken) | Token-based auth with 24-hour expiry |
| Hosting | Netlify | Serverless deployment, auto-deploy from GitHub |
| Ingestion | Custom TypeScript pipeline | Markdown parsing, heading-based chunking, batch embed & upsert |

## How It Was Built — Phase-by-Phase

**Phase 1 — Content Extraction.** Scraped 757 pages from the internal documentation portal using browser automation. Consolidated into structured markdown documents.

**Phase 2 — Knowledge Ingestion Pipeline.** Built `scripts/ingest.ts` that reads markdown files, chunks them by `##` and `###` headings, splits oversized chunks at paragraph boundaries with sentence-level overlap, generates embeddings via OpenAI in batches of 20, and upserts to Qdrant with rich metadata (module, section heading, parent heading). Built `scripts/ingest-incremental.ts` that preserves existing Qdrant points (no data loss during re-ingestion), detects already-ingested files by scanning Qdrant metadata, only embeds new files, handles files without paragraph breaks via single-newline fallback, includes 30K-character safety cap to stay within OpenAI's 8192-token embedding limit. Result: 2,441 chunks from 79 source documents across 13 modules.

**Phase 3 — RAG Chat Application.** Full-stack Next.js 14 application with: RAG API route (intent-classify → embed → filtered vector retrieve → rerank → generate, with module filter and embedding running in parallel and fallback to unfiltered retrieval if classifier is too restrictive); PRD Analysis API route (multi-query RAG that accepts uploaded PRDs, uses GPT-4o to extract 6–10 targeted search queries, performs parallel vector searches, generates a structured platform-mapping report with services, APIs, events, configs, entities, integration touchpoints, coverage gaps); JWT authentication with server-side token verification on every API call; chat interface with topic cards, popular searches, PRD upload CTA, recent question history sidebar, markdown rendering with clickable source badges; PRD upload UI accepting `.txt`, `.md`, `.csv`, `.json`, `.pdf`; custom zero-dependency markdown renderer supporting code blocks, tables, nested lists, blockquotes, inline formatting.

**Phase 4 — Testing & QA.** 48 test cases across functional (39), UI/UX (16), API/security (8). Executed 19 critical P0 tests — all passed. Quality evaluated across 6 dimensions (Accuracy, Relevance, Source Citation, Completeness, Hallucination Resistance, Response Time). Tested hallucination guards with out-of-scope questions (cryptocurrency, competitor comparisons, nonexistent microservices) — all correctly declined. Verified XSS safety, auth flow, session management, error handling.

**Phase 5 — Production Deployment.** Deployed to Netlify with serverless functions, all environment variables configured, auto-deploy from GitHub.

**Phase 6 — User Feedback Loop.** Added collapsible feedback form below each assistant response. User feedback combined with original Q&A context, embedded via OpenAI, upserted into Qdrant as a "User Feedback" chunk. Future queries automatically retrieve relevant feedback alongside original KB chunks.

**Phase 7 — Retrieval Quality Hardening.** After initial sanity checks revealed cross-module noise in top-5 (e.g., "loan APIs" returning unrelated account chunks), shipped three compounding improvements with zero data loss:

1. **Data Cleanup with Full Backup** — `scripts/backup-qdrant.ts` snapshots the full collection (points + 1536-dim vectors + payloads) to JSON before any destructive operation; `scripts/cleanup-noise.ts` removed 30 noisy chunks from a legacy raw-scrape source file (test-phase leftovers); created Qdrant payload indexes on `module` and `source_file` (required for server-side filtering). Result: 2,441 → 2,413 chunks; ~29 KB noise removed; backup preserved locally (gitignored, ~80 MB).
2. **Intent-Aware Retrieval (Module Filter)** — `classifyIntent()` stage using GPT-4o-mini returns up to 3 highly-relevant module names from the canonical list. Applied as Qdrant `should` filter over `module` metadata, scoping search to the correct topic area. Broad/cross-module/out-of-scope questions return `[]` (no filter), preserving full-KB recall for architecture questions. Automatic fallback to unfiltered retrieval if classifier is too restrictive (<3 results). Runs in parallel with query embedding — no added serial latency.
3. **Two-Stage Ranking (Retrieve → Rerank)** — Retrieve top-15 via cosine similarity (was top-5), then rerank with GPT-4o-mini scoring each passage 0–10 for specific-question relevance, take top-5 by rerank score. Prompt instructs the scorer to weigh direct answerability, module/topic match, concrete details. Fallback to raw vector order if rerank call fails. Noise queries score 0–1 across all candidates — emergent hallucination guard.

## Knowledge Base Coverage (post-cleanup)

| Module | Source Files | Chunks | Coverage |
|---|---|---|---|
| User Lifecycle & Auth | 10 | 514 | Full — APIs, events, configs, notifications |
| Repayments | 14 | 464 | Full — APIs, analytics, configs, notifications |
| Transactions | 15 | 353 | Full — APIs, events, configs, notifications |
| Account Holder | 1 | 263 | Full — comprehensive module doc |
| Instrument & Tokens | 8 | 156 | Full — APIs, events, configs, notifications |
| Credit Platform | 1 | 121 | Full — credit platform overview |
| Setup & Onboarding | 1 | 97 | Full — onboarding workflows |
| Statements | 4 | 88 | Full — APIs, events, configs |
| Bundle | 1 | 86 | Full — product bundling |
| Loans | 4 | 75 | Full — APIs, notifications |
| PCI Cardholder Data | 4 | 68 | Full — vault SDK, configs, webview |
| Account | 11 | 66 | Full — APIs, notifications, configs |
| Microservices Framework | 1 | 25 | Full — microservices architecture |
| Application & Provisioning | 1 | 1 | Partial — overview only |
| Rewards | 1 | 0 | Empty — module not yet documented |
| **Total (post-cleanup)** | **79** | **2,413** | **13/13 modules indexed** |

## Performance & Quality — Before vs After Retrieval Hardening

| Dimension | Pre-hardening (single-stage) | Post-hardening (classify + filter + rerank) |
|---|---|---|
| Top-5 in-module precision (in-domain queries) | 20–40% on ambiguous questions | 100% on all in-domain queries |
| Noise rejection | Vector similarity returned "plausible" chunks | Rerank scores 0–1 across candidates → principled "not found" |
| Cross-module bleed | Frequent (Loans query → Account chunks) | Eliminated by module-scoped retrieval |
| Avg latency | ~633 ms | ~5,874 ms (+2 LLM calls: classifier + reranker) |
| Qdrant chunks | 2,441 (incl. 30 legacy noise) | 2,413 (cleaned, indexed on `module` + `source_file`) |
| Data safety posture | No snapshot before edits | Full JSON backup (points + vectors + payloads) | before any destructive op |

**Trade-off:** Pipeline prioritises answer correctness over speed — acceptable for a Q&A workload where wrong answers are far costlier than an extra ~5s wait. Both LLM calls use GPT-4o-mini to keep cost negligible.

## Operational Costs

| Service | Free Tier | Estimated Monthly (Production) |
|---|---|---|
| OpenAI Embeddings | — | ~$0.50–$2 (embedding queries) |
| OpenAI GPT-4o | — | ~$5–$15 (answer generation) |
| Qdrant Cloud | 1 GB free cluster | $0 (free tier sufficient) |
| Netlify | 100 GB bandwidth, 125 K functions | $0 (free tier sufficient) |

---

