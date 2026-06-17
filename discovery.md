# External Knowledge Base Gateway — Requirements Discovery

> Captured from a structured requirements interview (17 rounds, ~55 decisions).
> This file is the source of truth for `spec.md`. Each entry records the question,
> the chosen answer, and the design implication.

---

## 0. Background research summary

An **external KB gateway** is an abstraction layer that sits in front of multiple
heterogeneous knowledge backends (vector/hybrid search, document-parsing RAG,
knowledge graphs, multimodal stores, structured DBs, live SaaS sources) and exposes
**one retrieval interface**, usually consumed by LLM agents. The near-universal contract
is a narrow verb: `retrieve(query, top_k, filters) → ranked [{content, score, metadata, source}]`,
with each backend hidden behind a connector/adapter.

**Two tensions define every design:**
1. **Index-once-locally** (consistent ranking, low latency, full hybrid control — but copied & stale data)
   vs. **query-live-remote** (fresh, native permissions, no copy — but per-query latency, partial failures, incomparable scores).
2. **Centralized fusion/reranking** in the gateway vs. **delegating ranking** to each backend.

**Three market schools:** managed all-in-one (AWS Bedrock KB, Vertex AI Search, Azure AI Search
agentic retrieval), composable OSS (LlamaIndex `BaseRetriever`/`QueryFusionRetriever`/`RouterRetriever`,
Dify & RAGFlow "External Knowledge API"), and MCP-native (backends as MCP servers with runtime discovery).

**Resulting archetype for this project:** a **multi-paradigm knowledge fabric** — composable OSS,
retrieve-only, serving local knowledge-processing paradigms and live connector protocols behind
one uniform contract.

**Layering principle:** vector/hybrid, knowledge graph, and multimodal are **knowledge-processing
paradigms**. MCP, HTTP/Dify-compatible, and generic REST/OpenAPI are **live connector protocols**.
They should be shown separately in architecture and product UX so users do not confuse "how
knowledge is represented" with "how an external service is connected."

---

## 1. Decision log

### Round 1 — Foundational scope
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 1 | What is the gateway's core job — what does it hand back to its caller? | **Retrieve-only** (return ranked chunks; caller assembles prompt & runs LLM) | Gateway is a pure **retrieval plane**; no answer synthesis / no LLM-in-the-loop for generation. |
| 2 | Who are the primary consumers? | **Internal apps + LLM agents** | Needs both a stable machine API and an agent-facing tool surface. |
| 3 | Which capabilities must be served at launch? | **Three local processing paradigms + live connectors**: vector/hybrid, knowledge graph, multimodal, plus MCP/HTTP live access. Doc-parsing RAG feeds the vector/hybrid ingest path. | Broad "knowledge fabric" shape, but with a clear separation between processing paradigms and access protocols. |

### Round 2 — Build posture & data locus
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 4 | Build-vs-buy posture? | **Composable OSS** (LlamaIndex/LangChain-style + own glue) | Full control of retrieval/fusion; we build & operate connectors, fusion, security, ops. |
| 5 | Ingest+index locally, or query sources live? | **Hybrid** — ingest stable corpora, live-query fast-changing/permissioned sources | Two retrieval paths: local index + live-query connectors. |
| 6 | How many backend systems on day one? | **A few engines** (2–4) | Focused, provable footprint. |

### Round 3 — Query contract, routing, fusion
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 7 | How rich should the unified query contract be? | **Two-tier** — simple `retrieve()` + advanced endpoint | Easy adoption for apps; power features for advanced callers. |
| 8 | How to decide which backends to query? | **Caller-specified + fan-out-all default** | Caller may name sources; otherwise query all and fuse. |
| 9 | How to merge/rank heterogeneous results? | **Score-normalize → weighted blend** (no central rerank by default) | Flagged risk: cross-engine scores aren't naturally comparable → reranker added later (R14). |

### Round 4 — Results & document parsing
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 10 | Unified result envelope? | **Normalized scored text passages + source IDs** | Graph paths / media serialized to text; uniform, lean caller contract. |
| 11 | Provenance/citation strictness? | **Source-ID only** | Lightweight grounding; no mandatory page/bbox/timestamps. |
| 12 | Document-parsing strategy + chunking owner? | **Pluggable parsers per document + layout-aware chunking owned by gateway** | Per-document parser routing; gateway standardizes chunking. |

### Round 5 — Knowledge graph & multimodal
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 13 | How are graph retrieval modes exposed? | **Normalized internally** (one `retrieve()` routes graph modes; returns text passages) | Graph specifics hidden; uniform contract preserved. |
| 14 | Graph extraction & freshness? | **Schema-guided ontology + incremental upserts** | Production-grade KG; precise NL2Cypher, no full rebuilds. |
| 15 | Multimodal representation/scoring + query modalities? | **Single multimodal embedding + cosine; accept text & image queries** | Pragmatic baseline; ColPali multi-vector is a later upgrade. |

### Round 6 — Engine abstraction, rewriting, tenancy
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 16 | Hybrid search + metadata filtering abstraction? | **Canonical Mongo-style filter DSL** transpiled per backend (pre-filter preferred) | One filter language; per-engine transpilers. |
| 17 | Query rewriting/expansion in the gateway? | **Optional multi-query** (opt-in flag, off by default) | Recall boost on demand; latency-safe default. |
| 18 | Tenant isolation model & scale? | **Pooled** — shared indexes + tenant partition-key + mandatory tenant filter | Software-enforced isolation; missing filter = leak (see R7). |

### Round 7 — Permissions & protocols
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 19 | Per-end-user permission trimming? | **Deferred** — out of scope for now | Only the tenant boundary applies in v1; per-user ACLs come later. |
| 20 | ACL freshness SLA after revocation? | **Deferred** | No per-user ACL sync in v1. |
| 21 | Inbound protocol surface(s)? | **REST + Gateway-exposed MCP** | REST for internal apps; MCP (generic tool) for agents. This is the caller-facing surface, distinct from outbound live connectors. |

### Round 8 — Extensibility, cost, observability
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 22 | Connector/plugin extensibility? | **Internal connector SDK first** (public SDK later) + **live connector protocol layer** | Clean internal interface; first-party connectors now. Live connector protocols are HTTP/Dify-compatible, MCP server, and generic REST/OpenAPI. |
| 23 | Rate-limiting / cost-control at launch? | **Caching (exact + semantic) + token-level rate limits** | Cost control via cache + token budgets. |
| 24 | Observability + retrieval-quality eval? | **Deferred** ("not doing it for now") | No eval harness / tracing in v1 (noted as risk). |

### Round 9 — Performance envelope & failure
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 25 | Corpus scale for v1? | **Unknown yet** — design for portability | Keep engines swappable; defer scale tuning. |
| 26 | p95 latency budget for `retrieve()`? | **No hard target** — quality first | Room for fan-out, multi-query, reranking, live sources. |
| 27 | Behavior when a fan-out backend is slow/down? | **Partial results + per-source status flag** | Resilient; response signals incomplete coverage. |

### Round 10 — Concrete engines and alternatives
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 28 | Vector + hybrid options? | **v1 default: Qdrant**; alternatives: OpenSearch/Elasticsearch hybrid; Postgres pgvector + full-text or Vespa | Qdrant keeps v1 small and self-hostable; alternatives remain documented for different ops/search requirements. |
| 29 | Keyword/sparse + hybrid handling? | **v1 default: in the vector DB** (Qdrant native sparse+dense) | No separate Elasticsearch in v1 — fewer systems. Elasticsearch/OpenSearch is a documented alternative, not a v1 dependency. |
| 30 | Graph engine options for GraphRAG? | **v1 default: Neo4j**; alternatives: Memgraph/Apache AGE; RDF/SPARQL triple store | Neo4j is the pragmatic property-graph default; alternatives cover lighter Postgres-native graph or ontology-first deployments. |

### Round 11 — Embeddings & inference hosting
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 31 | Text embedding approach? | **Managed API** (OpenAI/Voyage/Cohere) | No GPU ops; per-token cost + egress. |
| 32 | Multimodal representation options? | **v1 default: single multimodal embedding + Qdrant cosine**; alternatives: ColPali/ColQwen multi-vector; OCR/caption text index + image-vector dual channel | Single-vector is the pragmatic baseline; richer visual-document retrieval remains an upgrade path. |
| 33 | Inference hosting posture? | **Managed APIs** across the board | Content leaves perimeter for embed/parse (residency deferred). |

### Round 12 — Ingestion pipeline
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 34 | Ingestion trigger(s)? | **On-demand API push + scheduled batch/crawl** | Explicit push + periodic pull connectors. |
| 35 | Change/duplicate handling? | **Incremental upsert + dedup** (content-hash) | Proper updates/deletes; no wasteful full re-index. |
| 36 | Ingestion job structure? | **Async queue + workers** with job status | Scales; resilient parse+embed+index pipeline. |

### Round 13 — Implementation stack
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 37 | Primary language/framework? | **Go** | Excellent gateway/orchestrator; thin ML libs → heavy lifting via APIs/sidecar. |
| 38 | Control-plane state store? | **Postgres + Redis** | Postgres = registry/config/job state; Redis = queue/cache/rate-limit. |
| 39 | Deployment target for v1? | **Docker Compose** | Single-host: gateway + Qdrant + Neo4j + Postgres + Redis. |

### Round 14 — Reranking & caching specifics
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 40 | Add a reranker tier over score-blend? | **Optional managed rerank** (Cohere), default stays blend | Opt-in rerank for quality-sensitive queries; interface ready for it. |
| 41 | Semantic-cache risk posture? | **Exact + conservative semantic** (high similarity threshold only) | Cost savings with low wrong-result risk. |
| 42 | Cache invalidation? | **Short TTL** | Simple staleness bound; event-busting can come later. |

### Round 15 — KB data model
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 43 | How does a caller target knowledge? | **Logical `knowledge_id`(s)** mapped to backend(s) internally | Topology hidden from callers (Dify-style). |
| 44 | Can one logical KB span multiple backends? | **Yes — KB spans backends**; gateway fans out + fuses | A KB can be backed by Qdrant + Neo4j + multimodal together. |
| 45 | Chunk/document metadata schema? | **Core fields + free-form** | Fixed core (tenant, kb_id, doc_id, source, timestamps, hash) + arbitrary user metadata. |

### Round 16 — API surface specifics
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 46 | MCP retrieval shape? | **One generic retrieve tool** + list resource for KB discovery | Stable as KB count grows. |
| 47 | API versioning? | **URL path `/v1`**, additive within version | Explicit, ubiquitous. |
| 48 | Response mode? | **Sync retrieve, async ingest** | Ingest returns job id; matches worker pipeline. |

### Round 17 — MVP sequencing
| # | Question | Answer | Implication |
|---|----------|--------|-------------|
| 49 | First shippable milestone scope? | **Thin slice of three local paradigms + one live connector protocol** | Validate both local multi-paradigm retrieval and external live access without implementing every option. |
| 50 | Team size / build context? | **Larger team (7+)** | Can parallelize paradigm workstreams. |
| 51 | Primary v1 success criterion? | **Working unified retrieve** across local and live backends | One `retrieve()` → fused ranked results from Qdrant + Neo4j + multimodal + one live connector = the thesis. |

---

## 2. Deferred / out-of-scope for v1 (revisit later)

- **Per-user permission trimming & ACL freshness** (R19, R20) — only the tenant boundary applies in v1.
- **Observability & retrieval-quality evaluation** (R24) — no tracing/eval harness initially.
- **Scale tuning** (R25) — design for portability, optimize when sized.
- **Hard latency SLOs** (R26) — quality over latency for now.
- **Public connector SDK / marketplace** (R22) — internal SDK only at first.
- **Alternative engines/protocols beyond v1 defaults** (R28, R30, R32, R49) — document the option matrix, but implement one default per lane first.
- **ColPali multi-vector multimodal** (R32) — single-vector baseline first.
- **Event-driven cache busting** (R42) — TTL first.

## 3. Open risks flagged during discovery

1. **Score-normalize + blend is fragile** across Qdrant vs Neo4j (incomparable score scales). Mitigated by the optional managed reranker (R40).
2. **Pooled tenancy + deferred permissions** (R18 + R19) — a missing tenant filter is a cross-tenant leak. The mandatory tenant-filter middleware must be airtight even though per-user ACLs are deferred.
3. **Go + thin ML ecosystem** (R37) — parsing, embeddings, graph extraction need managed APIs or a Python sidecar; no in-process ML.
4. **"All paradigms thin" with managed-API embeddings** (R49 + R33) — graph extraction (LLM calls) and multimodal embedding cost can be significant; budget accordingly.
5. **Eval deferred** (R24) — without recall@k/groundedness measurement, fusion/weight tuning is blind. Acceptable for v1 thesis, but add before scaling quality.
6. **Live connector protocol mismatch** (R22 + R49) — Dify-compatible HTTP, generic REST/OpenAPI, and MCP servers expose different auth, schema, and timeout behaviors. Normalize them behind `live:*`, but do not bind the core gateway contract to any one protocol.
