# Internal Documentation Knowledge Base

> ### What this repository is
>
> An engineering write-up of a production RAG system built and run internally, not
> the running code. The corpus is a company's internal product documentation and
> the deployment sits behind their SSO, so neither can be published.
>
> File paths named below (`scripts/ingest.ts`, `scripts/backup-qdrant.ts` and the
> rest) describe how that system is organised. They are not files in this
> repository. Do not look for them here.
>
> The numbers (2,413 chunks after cleanup, from 2,441 at first ingest; 4.96/5.00
> across a 19-test eval; 100% in-module precision after reranking) are
> measurements from that internal system. They are reported here as results, not
> as something you can reproduce from this repo.
>
> What you can take from it: the architecture, the failure modes, and the
> reasoning behind each decision, which is the part that transfers. For code you
> can actually run, see
> [spa-automation-toolkit](https://github.com/sayandip1987/spa-automation-toolkit),
> [amazon-connect-flow-tools](https://github.com/sayandip1987/amazon-connect-flow-tools)
> and [humanise-plugin](https://github.com/sayandip1987/humanise-plugin).

A RAG question-answering platform over a company's internal product
documentation, built end to end from content extraction to production
deployment. PMs and engineers ask it questions in natural language, and upload a
PRD to get back a structured map of the services, APIs, events and configs it
touches.

> Live: [redacted].netlify.app · JWT-protected
> Build effort: about 4 to 6 hours, single owner, AI-assisted
> Internal-team users: about 25 to 30 PMs and engineers

## What it does

- Turns 757 pages of scattered internal documentation into a searchable assistant
- Indexes 2,413 chunks across 79 source documents covering all 13 platform modules: credit platform, microservices framework, core banking, transactions, repayments, statements, user lifecycle and auth, account, account holder, bundle, loans, instrument and tokens, PCI cardholder data, and platform infrastructure
- PRD-to-platform mapping. A PM uploads a Product Requirements Document and gets back a structured map of the relevant services, APIs, events, configurations and coverage gaps
- Intent-aware retrieval. An LLM query router applies Qdrant metadata filters to scope the search to relevant modules, which removes cross-module noise
- Two-stage ranking. Retrieve top-15 by vector similarity, then rerank with GPT-4o-mini on a 0 to 10 relevance scale. The final top-5 comes from the correct module
- Clickable source citations. Every source badge links to the corresponding internal documentation page
- 4.96/5.00 average quality score across 19 test cases covering accuracy, relevance, source citation, completeness, hallucination resistance and response time
- 92% search accuracy across 12 sanity-check queries, and 100% of top-5 from the correct module on all in-domain queries after rerank
- Declines out-of-scope questions rather than answering them. Noise queries score 0 to 1 on rerank against 7 to 10 for legitimate questions
- Deployed on Netlify with JWT authentication and serverless API routes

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

## Tech stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | Next.js 14, React 18, Tailwind CSS | Responsive chat UI with markdown rendering |
| Intent Router | GPT-4o-mini | Classifies query, returns module filter for scoped retrieval |
| Embeddings | OpenAI text-embedding-3-small | 1536-dimensional vector embeddings |
| Vector DB | Qdrant Cloud | Filtered cosine similarity search over 2,413 chunks (payload indexes on `module` and `source_file`) |
| Reranker | GPT-4o-mini | Second-stage 0 to 10 relevance scoring over top-15, down to top-5 |
| LLM | GPT-4o | Context-grounded answer generation (1024 max tokens) |
| Auth | JWT (jsonwebtoken) | Token-based auth with 24-hour expiry |
| Hosting | Netlify | Serverless deployment, auto-deploy from GitHub |
| Ingestion | Custom TypeScript pipeline | Markdown parsing, heading-based chunking, batch embed and upsert |

## How it was built, phase by phase

**Phase 1, content extraction.** Scraped 757 pages from the internal documentation portal using browser automation. Consolidated into structured markdown documents.

**Phase 2, knowledge ingestion pipeline.** Built `scripts/ingest.ts` that reads markdown files, chunks them by `##` and `###` headings, splits oversized chunks at paragraph boundaries with sentence-level overlap, generates embeddings via OpenAI in batches of 20, and upserts to Qdrant with rich metadata (module, section heading, parent heading). Built `scripts/ingest-incremental.ts` that preserves existing Qdrant points so re-ingestion loses no data, detects already-ingested files by scanning Qdrant metadata, only embeds new files, handles files without paragraph breaks via single-newline fallback, and includes a 30K-character safety cap to stay within OpenAI's 8192-token embedding limit. Result: 2,441 chunks from 79 source documents across 13 modules.

**Phase 3, RAG chat application.** Full-stack Next.js 14 application with: a RAG API route (intent-classify, embed, filtered vector retrieve, rerank, generate, with module filter and embedding running in parallel and fallback to unfiltered retrieval if the classifier is too restrictive); a PRD Analysis API route (multi-query RAG that accepts uploaded PRDs, uses GPT-4o to extract 6 to 10 targeted search queries, performs parallel vector searches, generates a structured platform-mapping report with services, APIs, events, configs, entities, integration touchpoints and coverage gaps); JWT authentication with server-side token verification on every API call; a chat interface with topic cards, popular searches, PRD upload CTA, recent question history sidebar, markdown rendering with clickable source badges; a PRD upload UI accepting `.txt`, `.md`, `.csv`, `.json`, `.pdf`; and a custom zero-dependency markdown renderer supporting code blocks, tables, nested lists, blockquotes and inline formatting.

**Phase 4, testing and QA.** 48 test cases across functional (39), UI/UX (16), API/security (8). Executed 19 critical P0 tests, all passed. Quality evaluated across 6 dimensions: accuracy, relevance, source citation, completeness, hallucination resistance, response time. Tested the refusal guards with out-of-scope questions (cryptocurrency, competitor comparisons, nonexistent microservices), all correctly declined. Verified XSS safety, auth flow, session management and error handling.

**Phase 5, production deployment.** Deployed to Netlify with serverless functions, all environment variables configured, auto-deploy from GitHub.

**Phase 6, user feedback loop.** Added a collapsible feedback form below each assistant response. User feedback is combined with the original Q&A context, embedded via OpenAI, and upserted into Qdrant as a "User Feedback" chunk. Future queries retrieve relevant feedback alongside the original KB chunks.

**Phase 7, retrieval quality hardening.** Initial sanity checks showed cross-module noise in the top-5, for example "loan APIs" returning unrelated account chunks. Three compounding improvements shipped with no data loss:

1. **Data cleanup with full backup.** `scripts/backup-qdrant.ts` snapshots the full collection (points, 1536-dim vectors, payloads) to JSON before any destructive operation. `scripts/cleanup-noise.ts` removed 30 noisy chunks from a legacy raw-scrape source file, which were test-phase leftovers. Created Qdrant payload indexes on `module` and `source_file`, which server-side filtering requires. Result: 2,441 down to 2,413 chunks, about 29 KB of noise removed, backup preserved locally (gitignored, about 80 MB).
2. **Intent-aware retrieval (module filter).** A `classifyIntent()` stage using GPT-4o-mini returns up to 3 relevant module names from the canonical list, applied as a Qdrant `should` filter over `module` metadata. Broad, cross-module and out-of-scope questions return `[]` and no filter, which preserves full-KB recall for architecture questions. Falls back to unfiltered retrieval if the classifier is too restrictive (fewer than 3 results). Runs in parallel with query embedding, so it adds no serial latency.
3. **Two-stage ranking (retrieve then rerank).** Retrieve top-15 by cosine similarity, up from top-5, then rerank with GPT-4o-mini scoring each passage 0 to 10 for relevance to the specific question, and take the top-5 by rerank score. The prompt instructs the scorer to weigh direct answerability, module and topic match, and concrete detail. Falls back to raw vector order if the rerank call fails. Noise queries score 0 to 1 across all candidates, which doubles as a refusal signal.

## Knowledge base coverage (post-cleanup)

| Module | Source Files | Chunks | Coverage |
|---|---|---|---|
| User Lifecycle & Auth | 10 | 514 | Full: APIs, events, configs, notifications |
| Repayments | 14 | 464 | Full: APIs, analytics, configs, notifications |
| Transactions | 15 | 353 | Full: APIs, events, configs, notifications |
| Account Holder | 1 | 263 | Full: comprehensive module doc |
| Instrument & Tokens | 8 | 156 | Full: APIs, events, configs, notifications |
| Credit Platform | 1 | 121 | Full: credit platform overview |
| Setup & Onboarding | 1 | 97 | Full: onboarding workflows |
| Statements | 4 | 88 | Full: APIs, events, configs |
| Bundle | 1 | 86 | Full: product bundling |
| Loans | 4 | 75 | Full: APIs, notifications |
| PCI Cardholder Data | 4 | 68 | Full: vault SDK, configs, webview |
| Account | 11 | 66 | Full: APIs, notifications, configs |
| Microservices Framework | 1 | 25 | Full: microservices architecture |
| Application & Provisioning | 1 | 1 | Partial: overview only |
| Rewards | 1 | 0 | Empty: module not yet documented |
| **Total (post-cleanup)** | **79** | **2,413** | **13/13 modules indexed** |

## Performance and quality, before and after retrieval hardening

| Dimension | Pre-hardening (single-stage) | Post-hardening (classify + filter + rerank) |
|---|---|---|
| Top-5 in-module precision (in-domain queries) | 20–40% on ambiguous questions | 100% on all in-domain queries |
| Noise rejection | Vector similarity returned "plausible" chunks | Rerank scores 0–1 across candidates, so "not found" is principled |
| Cross-module bleed | Frequent (Loans query returned Account chunks) | Eliminated by module-scoped retrieval |
| Avg latency | ~633 ms | ~5,874 ms (+2 LLM calls: classifier + reranker) |
| Qdrant chunks | 2,441 (incl. 30 legacy noise) | 2,413 (cleaned, indexed on `module` + `source_file`) |
| Data safety posture | No snapshot before edits | Full JSON backup (points + vectors + payloads) before any destructive op |

**Trade-off:** the pipeline prioritises answer correctness over speed, which is acceptable for a Q&A workload where a wrong answer costs far more than an extra 5 seconds. Both LLM calls use GPT-4o-mini to keep cost negligible.

## Context engineering

Retrieval quality and context quality are not the same problem. Retrieval decides what is available; context engineering decides what actually reaches the model, in what order, and with what around it. Most of the work in Phase 7 was the second one.

**Chunk on the document's own structure, not on a character count.** Splitting by `##` and `###` headings means a chunk is a section, so it arrives with its own topic intact. Oversized sections split at paragraph boundaries with sentence-level overlap, so a rule that straddles a split is still recoverable from either side. Fixed-width chunking would have been faster to write and would have cut definitions in half.

**Carry the heading trail as metadata, not as prose.** Each chunk stores its module, section heading and parent heading. That metadata does two jobs: it is what the module filter matches on, and it is what tells the model where a passage came from without spending context on a breadcrumb sentence.

**Spend the window on precision, not volume.** Retrieval pulls top-15, and only 5 reach the generation call. Sending all 15 would use more of the window and measurably lower answer quality, because the ten weakest passages give the model plausible material to blend in. The reranker exists to make the context smaller, not larger, and that is the single change that moved in-module precision from 20 to 40% up to 100%.

**Respect the hard limits deliberately.** A 30K-character cap per chunk keeps every embedding call inside OpenAI's 8192-token limit, and generation is capped at 1024 output tokens. Both are chosen rather than inherited, and a chunk that would breach the cap is split rather than truncated, because truncation silently loses the end of a section.

## What I'd do differently

**Write the eval set before building the pipeline, not at Phase 4.** The 19-case harness arrived after the retrieval path already worked, which meant the cases were written around behaviour I could already see. Phase 7 then had to discover cross-module bleed by hand, from sanity checks, rather than from a failing case. An eval set written during the spec would have named "a Loans query must not return Account chunks" as a requirement, and the module filter would have been in the first build instead of the third.

**The reranker is an LLM-as-judge, and it works because the question is narrow.** GPT-4o-mini is asked one bounded thing, how relevant is this passage to this question on a 0 to 10 scale, and it is reliable at that. It would not be reliable if asked for an overall answer-quality verdict, which is why the 6-dimension eval scores each dimension separately against a written rubric rather than asking for a single score. The same rule applies to the noise-rejection behaviour: 0 to 1 across all candidates is a judgement about passages, not a decision about the user.

**Observability on retrieval was worth more than prompt work.** Every quality problem here turned out to be a retrieval problem. Making the top-K visible and looking at rerank-score distributions is what turned "the answers feel wrong" into "the right chunk was never in the context", which is a different and far more fixable bug.

**No fine-tuning, and none needed.** Better chunking, a module filter and a reranker covered every failure mode encountered. All three are changeable in an afternoon; a training run is not, and it would have bought consistency of form rather than the correctness of retrieval that was actually missing.

## Operational costs

| Service | Free Tier | Estimated Monthly (Production) |
|---|---|---|
| OpenAI Embeddings | — | ~$0.50–$2 (embedding queries) |
| OpenAI GPT-4o | — | ~$5–$15 (answer generation) |
| Qdrant Cloud | 1 GB free cluster | $0 (free tier sufficient) |
| Netlify | 100 GB bandwidth, 125 K functions | $0 (free tier sufficient) |
