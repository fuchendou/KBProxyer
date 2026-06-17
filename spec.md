# External Knowledge Base Gateway — Design Specification

**Status:** Draft v1 · **Source of truth:** [`discovery.md`](discovery.md) (17-round requirements interview)
**Archetype:** Multi-paradigm knowledge fabric — composable OSS, retrieve-only, one uniform contract over heterogeneous backends.

---

## 1. Overview

The KB Gateway is a **retrieval plane**: a single service that exposes one uniform query
interface over multiple heterogeneous knowledge backends — vector/hybrid search,
knowledge graphs, multimodal stores, and live external retrieval services — and
returns **normalized, scored text passages**. Callers (internal apps and LLM agents) issue
a `retrieve()` call against one or more logical knowledge bases (`knowledge_id`s); the
gateway routes to the appropriate backends, queries them in parallel, normalizes and fuses
their results, and returns a single ranked list.

The gateway **does not generate answers** — it hands back ranked chunks; the caller assembles
the prompt and runs its own LLM. It owns ingestion (for corpora that are indexed locally),
routing, fusion, caching, tenancy isolation, and the connector abstraction.

The design separates two layers that are easy to conflate:
**knowledge-processing paradigms** (vector/hybrid, knowledge graph, multimodal) and
**live connector protocols** (HTTP/Dify-compatible, MCP server, generic REST/OpenAPI).
Both normalize into the same result envelope, but they are not the same product choice.

### 1.1 Goals (v1)

- **G1 — Unified retrieve:** a single `retrieve()` returns fused, ranked results spanning
  multiple KBs/backends. *(This is the v1 success criterion.)*
- **G2 — Three local paradigms, thin:** vector/hybrid, knowledge graph, and multimodal
  each work end-to-end through the one interface (breadth over depth). Document parsing
  feeds the vector/hybrid ingest path.
- **G3 — Two inbound consumer surfaces:** REST (`/v1`) for internal apps; Gateway-exposed
  MCP (one generic tool) for agents.
- **G4 — Hybrid data locus:** ingest stable corpora into gateway-owned stores; live-query
  fast-changing/permissioned sources through HTTP/MCP/OpenAPI live connectors.
- **G5 — Portability:** engines sit behind a connector interface so they can be swapped/scaled later.

### 1.2 Non-goals (v1) — see `discovery.md` §2

Answer synthesis/generation · per-user permission trimming & ACL freshness · observability &
retrieval-quality evaluation · hard latency SLOs · public connector SDK/marketplace · ColPali
multi-vector multimodal · event-driven cache busting · large-scale capacity tuning.

---

## 2. Architecture

```
                 ┌──────────────────────────────────────────────────────────────┐
 Inbound callers │                      KB GATEWAY (Go)                         │
 Internal apps   │                                                              │
 ──REST /v1─────▶│  ┌──────────────┐     ┌──────────────────────────────────┐   │
 LLM agents      │  │ Inbound API  │     │       Retrieval pipeline         │   │
 ──MCP tool─────▶│  │ REST + MCP   │────▶│ route → fan-out → normalize →     │   │
                 │  └──────┬───────┘     │ fuse → (opt rerank) → cache       │   │
                 │         │             └────────────────┬─────────────────┘   │
                 │  ┌──────▼───────┐                      │                     │
                 │  │ Tenancy      │     ┌────────────────▼─────────────────┐   │
                 │  │ middleware   │     │      Connector abstraction       │   │
                 │  │ mandatory    │     │  Backend interface + registry    │   │
                 │  │ tenant filter│     └──────┬──────────┬──────────┬─────┘   │
                 │  └──────────────┘            │          │          │         │
                 │  ┌──────────────┐     ┌──────▼───┐ ┌────▼────┐ ┌──▼──────┐  │
 Ingest API ────▶│  │ Ingestion    │     │ Local    │ │ Local   │ │ Local   │  │
 (push/cron)     │  │ workers      │     │ vector   │ │ graph   │ │ multi-  │  │
                 │  │ async queue  │     │ Qdrant   │ │ Neo4j   │ │ modal   │  │
                 │  └──────┬───────┘     └──────────┘ └─────────┘ └─────────┘  │
                 │         │                    │                              │
                 │         │             ┌──────▼───────────────────────────┐  │
                 │         │             │ Live connector protocols          │  │
                 │         │             │ HTTP/Dify · MCP server · OpenAPI  │  │
                 │         │             └──────────────────────────────────┘  │
                 │  ┌──────▼──────────────────────────────────────────────┐    │
                 │  │ Control plane: Postgres (registry/config/jobs)       │    │
                 │  │                Redis (queue / cache / rate-limit)    │    │
                 │  └──────────────────────────────────────────────────────┘    │
                 └──────────────────────────────────────────────────────────────┘
                          │ managed APIs (egress)
            ┌─────────────┼──────────────────────────┐
            ▼             ▼                          ▼
     Embedding API   Rerank API (optional)    Parsing / graph extraction
   (text + multimodal)                         (managed API or sidecar)
```

### 2.1 Components

| Component | Responsibility |
|-----------|----------------|
| **Inbound API layer** | REST `/v1` (two-tier: simple + advanced) and Gateway-exposed MCP server (one generic retrieve tool + KB list resource). |
| **Tenancy middleware** | Resolves tenant from auth context; injects a **mandatory tenant partition filter** into every backend query. Airtight by construction. |
| **Retrieval pipeline** | Route → fan-out → per-backend query → normalize → fuse → optional rerank → cache. |
| **Connector abstraction** | One `Backend` interface; a registry maps `knowledge_id` → local indexed backends and live protocol connectors. First-party connectors only (internal SDK). |
| **Live connector protocol layer** | Outbound connectors for HTTP/Dify-compatible retrieval, MCP servers, and generic REST/OpenAPI sources. These are normalized into the same result envelope. |
| **Ingestion workers** | Async queue + workers for ingested backends: fetch → parse → chunk → embed → index, with content-hash incremental upsert + dedup and job-status tracking. Live connectors bypass ingest. |
| **Control plane** | Postgres = KB registry, connector config, ingest job state, tenant metadata. Redis = job queue, cache, rate-limit counters. |
| **External managed APIs** | Embeddings (text + multimodal), optional reranker, document parsing / graph extraction. |

---

## 3. Core data model

### 3.1 Knowledge base (logical)

A **knowledge base** is a logical unit addressed by a stable `knowledge_id`. Crucially, **one
logical KB may span multiple backends** (e.g. the same corpus indexed in Qdrant for vector
search *and* in Neo4j as a graph). The gateway hides this topology from callers and fans out
across a KB's backends, fusing the results.

```jsonc
// KB registry record (Postgres)
{
  "knowledge_id": "kb_hr_policies",
  "tenant_id": "acme",
  "display_name": "HR Policies",
  "backends": [                       // a KB → many backends
    { "type": "qdrant",    "collection": "kb_hr_policies", "weight": 1.0 },
    { "type": "neo4j",     "graph": "hr_policies",         "weight": 0.8 },
    { "type": "multimodal","collection": "kb_hr_media",    "weight": 0.6 },
    { "type": "live:http", "endpoint": "https://kb.example.com/retrieval", "weight": 0.5 }
  ],
  "data_locus": "hybrid",             // "ingested" | "live" | "hybrid"
  "default_embedding_model": "voyage-3",
  "created_at": "...", "updated_at": "..."
}
```

### 3.2 Result envelope (uniform)

All backends — vector, graph, multimodal, live — normalize to the **same shape**: a scored
text passage with a source ID. Graph paths and media segments are serialized to text.
Provenance is **source-ID only** in v1.

```jsonc
{
  "content": "Employees accrue 1.5 vacation days per month ...",
  "score": 0.83,                      // normalized to [0,1] before fusion
  "source": {                         // source-ID-only provenance
    "knowledge_id": "kb_hr_policies",
    "backend": "qdrant",
    "doc_id": "doc_4412",
    "chunk_id": "doc_4412#7"
  },
  "metadata": { "domain": "hr", "lang": "en", "updated_at": "..." }
}
```

### 3.3 Chunk / document metadata schema

**Core fields** (fixed, always present; used for filtering & lifecycle) **+ free-form** user metadata:

| Core field | Purpose |
|------------|---------|
| `tenant_id` | Mandatory isolation partition (every query filters on it). |
| `knowledge_id` | Logical KB membership. |
| `doc_id` | Stable document identity (dedup / incremental upsert). |
| `chunk_id` | Stable chunk identity. |
| `source` | Origin (connector, URI). |
| `content_hash` | Change detection for incremental ingest. |
| `created_at` / `updated_at` | Lifecycle / freshness. |
| `metadata` (object) | Arbitrary user key/values for filtering. |

---

## 4. API surface

### 4.1 REST `/v1` (two-tier)

Versioning is **URL-path** (`/v1`), additive within a version. **Retrieve is synchronous;
ingest is asynchronous.**

#### Simple tier — `POST /v1/retrieve`
```jsonc
// request
{
  "knowledge_ids": ["kb_hr_policies"],   // omit → caller-default KB set
  "query": "how much vacation do I accrue?",
  "top_k": 8,
  "filters": { "domain": "hr" }          // canonical filter DSL (§6)
}
// response
{
  "results": [ /* result envelopes, §3.2, fused & ranked */ ],
  "sources_status": [                     // partial-result transparency (§9)
    { "knowledge_id": "kb_hr_policies", "backend": "qdrant", "status": "ok",      "took_ms": 41 },
    { "knowledge_id": "kb_hr_policies", "backend": "neo4j",  "status": "timeout", "took_ms": 500 }
  ],
  "partial": true
}
```

#### Advanced tier — `POST /v1/retrieve/advanced`
Adds power features over the same envelope:
```jsonc
{
  "knowledge_ids": ["kb_hr_policies", "kb_benefits"],
  "query": "...",
  "top_k": 8,
  "filters": { "$and": [ { "domain": "hr" }, { "lang": "en" } ] },
  "fusion": { "mode": "weighted_blend", "weights": { "qdrant": 1.0, "neo4j": 0.7 } },
  "rerank": { "enabled": true, "model": "cohere-rerank-3", "top_n": 8 },  // opt-in (§7)
  "multi_query": { "enabled": true, "n": 3 },                            // opt-in (§7)
  "per_source": { "qdrant": { "search_type": "hybrid", "alpha": 0.5 } }
}
```

#### Ingestion & management
| Endpoint | Description |
|----------|-------------|
| `POST /v1/knowledge-bases` | Create/register a logical KB and its backend mappings. |
| `GET  /v1/knowledge-bases` | List KBs visible to the tenant (also backs the MCP list resource). |
| `POST /v1/knowledge-bases/{id}/documents` | **On-demand push ingest** → returns `{ job_id }` (async). |
| `GET  /v1/jobs/{job_id}` | Ingestion job status (`queued`/`running`/`succeeded`/`failed`, counts). |
| `DELETE /v1/knowledge-bases/{id}/documents/{doc_id}` | Delete a document (propagates to all backends). |

Scheduled batch/crawl connectors enqueue the same ingest jobs internally (§8).

### 4.2 Inbound MCP surface

One **generic retrieve tool** (stable as KB count grows) plus a **list resource** for discovery:

- **Tool** `retrieve` — params: `knowledge_ids?`, `query`, `top_k?`, `filters?`. Returns the
  same result envelopes. Maps to `POST /v1/retrieve` semantics.
- **Resource** `knowledge-bases://` — lists available KBs (id, name, description) so the agent
  can choose `knowledge_ids` at runtime.

### 4.3 Outbound live connector protocols

Live connectors are backend-facing adapters, not additional knowledge-processing paradigms.
They map protocol-specific requests/responses into the same internal `BackendQuery` and
`Result` envelope used by local engines.

| Protocol | v1 posture | Notes |
|----------|------------|-------|
| **HTTP / Dify-compatible** | **Recommended v1 live default** | Accepts Dify-style retrieval services as a compatibility target, but the gateway core contract remains `retrieve()`. |
| **MCP server** | First-class live connector | Discovers and invokes a remote MCP retrieval tool, then normalizes returned chunks. |
| **Generic REST/OpenAPI** | Adapter pattern | Uses static connector config/OpenAPI mapping for services that expose search APIs but are not Dify-compatible. |

---

## 5. Connector / backend abstraction

All backends implement one Go interface (internal SDK; no public marketplace in v1). The
registry resolves `knowledge_id` → one or more `Backend` instances.

```go
// Backend is the single abstraction every engine/connector implements.
type Backend interface {
    Type() string                                   // "qdrant" | "neo4j" | "multimodal" | "live:confluence" ...
    Capabilities() Caps                             // hybrid?, filters?, modalities?, live?

    // Query runs one backend's retrieval and returns NORMALIZED, scored results.
    // Implementations MUST apply the tenant filter from ctx and translate the
    // canonical filter DSL to their native filter language.
    Query(ctx context.Context, q BackendQuery) ([]Result, error)

    // Ingest is implemented only by "ingested" backends (vector/graph/multimodal).
    // Live connectors return ErrLiveOnly.
    Ingest(ctx context.Context, batch []Chunk) error
    Delete(ctx context.Context, docIDs []string) error
}

type Caps struct {
    Hybrid     bool
    Filters    bool
    Modalities []string // "text","image"
    Live       bool
    Protocol   string   // "native" | "http" | "mcp" | "openapi"
}
```

**v1 connectors:**
- `qdrant` — vector + **native sparse+dense hybrid** (no separate Elasticsearch). Primary store.
- `neo4j` — knowledge graph; graph retrieval modes routed **internally**, results serialized to text passages.
- `multimodal` — a dedicated Qdrant collection holding **single-vector multimodal embeddings**; serves text- and image-queries via cosine.
- `live:http` — HTTP/Dify-compatible retrieval service (no local copy); maps external chunks into `Result`.
- `live:mcp` — remote MCP server connector; invokes a configured retrieval tool/resource.
- `live:openapi` — generic REST/OpenAPI adapter for source-specific search APIs.

### 5.1 Option matrix and v1 defaults

The matrix documents alternatives without expanding v1 implementation scope. v1 implements
one default per lane; other options are recorded so design reviews and future swaps do not
reinterpret the architecture.

| Lane | v1 default | Alternatives | Main tradeoff |
|------|------------|--------------|---------------|
| **Vector + hybrid** | Qdrant dense+sparse hybrid | OpenSearch/Elasticsearch hybrid; Postgres pgvector + full-text or Vespa | Qdrant minimizes systems and keeps strong filtering; alternatives fit teams already standardized on search clusters or SQL. |
| **Knowledge graph** | Neo4j property graph | Memgraph/Apache AGE; RDF/SPARQL triple store | Neo4j has mature graph tooling; alternatives fit Postgres-native or ontology-first environments. |
| **Multimodal** | Qdrant + single multimodal embedding | ColPali/ColQwen multi-vector; OCR/caption text index + image-vector dual channel | Single-vector is simple and cheap; alternatives improve visually rich document recall at higher complexity. |
| **Live connector protocols** | HTTP/Dify-compatible connector | MCP server connector; generic REST/OpenAPI connector | HTTP/Dify is easiest to test against existing RAG systems; MCP and OpenAPI widen integration coverage. |

---

## 6. Canonical filter DSL

Callers express filters once in a **Mongo-style DSL**; each connector transpiles to its native
filter language. **Pre-filtering is preferred** (push the predicate into the engine) over
post-filtering.

```jsonc
{ "$and": [
    { "domain": "hr" },
    { "lang": { "$in": ["en", "de"] } },
    { "updated_at": { "$gte": "2025-01-01" } }
]}
```
Supported operators (v1): `$and`, `$or`, `$not`, `$eq`, `$ne`, `$in`, `$nin`, `$gt/$gte/$lt/$lte`.
The **tenant filter is injected by middleware** and `$and`-ed onto every transpiled query —
callers cannot remove or override it.

---

## 7. Retrieval pipeline

```
retrieve(req)
  1. AuthN/Z + resolve tenant            → tenant_id (mandatory)
  2. Cache lookup                        → exact match; conservative semantic (high threshold)
  3. Resolve knowledge_ids → backends    → caller-specified, else fan-out-all of the KB(s)
  4. (opt) Multi-query expansion         → N paraphrases (off by default)
  5. Embed query (managed API)           → text and/or image embedding
  6. Fan-out queries to backends         → local indexed + live connectors; per-backend timeout
  7. Normalize each backend's scores     → map to [0,1]
  8. Fuse                                → weighted blend across backends (default)
  9. (opt) Rerank                        → managed cross-encoder over fused pool (Cohere)
 10. Assemble envelope + sources_status  → partial flag if any backend degraded
 11. Cache store (short TTL) + return
```

### 7.1 Routing (step 3)
- **Caller-specified:** `knowledge_ids` (and optionally `per_source`) name the targets.
- **Fan-out-all default:** if unspecified, query *all* backends of the named KB(s) and fuse.
- No LLM planner in v1 (deferred; the abstraction leaves room for it).

### 7.2 Fusion & ranking (steps 7–9)
- **Default:** per-backend score **normalization to [0,1]** then **weighted blend** using KB/backend weights.
- **Known limitation:** raw scores from Qdrant vs Neo4j are not naturally comparable; normalization is a heuristic.
- **Mitigation (opt-in):** a **managed reranker** (Cohere Rerank) over the fused candidate pool
  for quality-sensitive queries. Default path stays blend-only for cost/latency. The fusion
  interface is built so the reranker drops in without contract changes.

### 7.3 Query rewriting (step 4)
Optional **multi-query expansion** (generate N paraphrases, fan out, fuse). Off by default to
protect latency/cost; enabled per request.

---

## 8. Ingestion pipeline

**Triggers:** on-demand API push **and** scheduled batch/crawl (ingested connectors enqueue the same jobs).
**Execution:** async queue (Redis) + worker pool; every job tracked in Postgres.
Live connectors do not enter this ingest pipeline unless their source also needs local indexing.

```
ingest job:
  fetch (connector) → parse (pluggable) → chunk (layout-aware, gateway-owned)
  → embed (managed API) → upsert into backend(s) with content_hash
```

### 8.1 Document parsing & chunking
- **Pluggable parsers per document:** route each document to an appropriate parser backend
  (e.g. a managed parsing API, or a Python sidecar where no API exists). The gateway owns the
  contract, not a single parser.
- **Chunking is gateway-owned and layout-aware:** respect titles/sections/table boundaries;
  consistent across parsers so downstream embedding/indexing is uniform.

### 8.2 Incremental upsert & dedup
- Each document carries a stable `doc_id` and a `content_hash`.
- On re-ingest: compare hash → **upsert only changed docs**, dedup by `doc_id`, propagate
  deletes. No wasteful full re-index.

### 8.3 Knowledge graph build (schema-guided + incremental)
- **Ontology-constrained extraction:** a declared schema (entity/relation types) guides LLM
  extraction for precision and reliable NL2Cypher. (Extraction runs via managed LLM API.)
- **Incremental upserts** into Neo4j — no naive full rebuilds.
- **Retrieval modes routed internally:** the gateway picks local/global/hybrid graph retrieval
  per query and returns text passages; callers never see graph-specific knobs (uniform contract).

### 8.4 Multimodal
- **Single multimodal embedding** (managed API) into a dedicated Qdrant collection; cosine scoring.
- Accept **text and image queries**; both embed into the shared multimodal space.
- ColPali-style multi-vector late interaction is a **future upgrade** for visually-rich docs.

---

## 9. Cross-cutting concerns

### 9.1 Tenancy & isolation (pooled)
- **Pooled model:** shared indexes/collections partitioned by `tenant_id`.
- **Mandatory tenant filter:** middleware injects `tenant_id` into every backend query; it is
  `$and`-ed onto the transpiled filter and cannot be overridden by callers.
- **Risk (tracked):** per-user permissions are deferred, so the tenant filter is the *only*
  isolation boundary in v1 — the injection path must be airtight and unit-tested per connector.

### 9.2 Failure handling (partial + flag)
- Fan-out uses **per-backend timeouts**; a slow/down backend does not fail the request.
- Response includes `sources_status[]` (per-backend `ok`/`timeout`/`error` + `took_ms`) and a
  top-level `partial` flag so callers know coverage was incomplete.

### 9.3 Caching & rate limiting
- **Cache:** exact-match always; **conservative semantic cache** (high similarity threshold only)
  to avoid serving off-target results. **Embedding cache** for repeated inputs.
- **Invalidation:** **short TTL** in v1 (event-driven busting deferred).
- **Rate limiting:** **token-level** limits (not just request counts) to control embedding/rerank/
  LLM-extraction cost; counters in Redis.

### 9.4 Observability & evaluation
- **Deferred for v1** (see risks). Minimal structured logging only. Add OTel tracing +
  recall@k/MRR/nDCG golden-set evals before optimizing retrieval quality.

---

## 10. Technology stack & deployment

| Layer | Choice |
|-------|--------|
| Gateway service | **Go** (gateway/router/orchestrator; ML work via managed APIs / sidecar) |
| Vector + hybrid | **Qdrant** (native sparse+dense); alternatives tracked in §5.1 |
| Knowledge graph | **Neo4j**; alternatives tracked in §5.1 |
| Multimodal | **Qdrant collection** + managed multimodal embeddings; alternatives tracked in §5.1 |
| Live connector protocols | **HTTP/Dify-compatible** for the v1 live demo; MCP server and generic REST/OpenAPI as documented options |
| Embeddings / rerank / parsing | **Managed APIs** (OpenAI/Voyage/Cohere; optional Cohere Rerank; parsing API or Python sidecar) |
| Control-plane state | **Postgres** (registry/config/jobs) |
| Queue / cache / rate-limit | **Redis** |
| Packaging | **Docker Compose** (single host: gateway + Qdrant + Neo4j + Postgres + Redis) |

**Go implication:** because the Go ML ecosystem is thin, all heavy ML (embedding, reranking,
parsing, graph extraction) is delegated to managed APIs or a small Python sidecar. Go handles
routing, fan-out, fusion, tenancy, ingestion orchestration, and the API surfaces.

---

## 11. Risks & mitigations (from `discovery.md` §3)

| # | Risk | Mitigation |
|---|------|------------|
| 1 | Score-blend fragile across Qdrant vs Neo4j | Optional managed reranker over fused pool; fusion interface reranker-ready. |
| 2 | Pooled tenancy + deferred per-user permissions → leak risk | Mandatory, un-overridable tenant-filter middleware; per-connector unit tests; ACL layer designed-for-later. |
| 3 | Go + thin ML ecosystem | Delegate all ML to managed APIs / Python sidecar; keep Go to orchestration. |
| 4 | "All paradigms thin" + managed-API cost (graph extraction, multimodal embed) | Token-level rate limits; budget; cache aggressively. |
| 5 | Eval deferred → blind fusion/weight tuning | Acceptable for v1 thesis; add eval harness before quality scaling. |
| 6 | Option matrix causes scope creep | v1 implements one default per lane; alternatives are documented for later swaps, not simultaneous delivery. |
| 7 | Live connector protocol mismatch | Normalize HTTP/Dify, MCP, and OpenAPI behind `live:*`; keep the core `retrieve()` contract independent of any single protocol. |

---

## 12. Phased delivery plan (team of 7+)

**v1 success criterion:** one `retrieve()` returns fused, ranked results across multiple
KBs/backends. Strategy = **thin slice of three local paradigms plus one live connector**
built by parallel workstreams.

### Phase 0 — Foundations (shared, week 1–2)
- Go service skeleton, REST `/v1` + inbound MCP scaffolding, config model.
- `Backend` interface + registry; result envelope; canonical filter DSL + transpiler harness.
- Local-vs-live connector registry shape (`qdrant`, `neo4j`, `multimodal`, `live:http`).
- Postgres schema (KB registry, jobs) + Redis (queue, cache, rate-limit).
- **Tenancy middleware** (mandatory tenant filter) — landed first, since everything depends on it.
- Docker Compose stack.

### Phase 1 — Parallel paradigm workstreams (week 2–5)
| Workstream | Deliverable |
|------------|-------------|
| **A. Vector/hybrid** | Qdrant connector (native hybrid), managed text embeddings, ingest path. |
| **B. Doc-parsing RAG** | Pluggable parser routing + gateway layout-aware chunking → feeds A's index. |
| **C. Knowledge graph** | Neo4j connector, schema-guided incremental extraction, internal mode routing → text passages. |
| **D. Multimodal** | Multimodal Qdrant collection, managed multimodal embeddings, text+image query. |
| **E. Pipeline & fusion** | Routing (caller-specified + fan-out), score-normalize + weighted blend, partial-result handling. |
| **F. Ingestion platform** | Async queue + workers, job status, content-hash incremental upsert + dedup, push + scheduled triggers. |
| **G. Live connector protocol** | `live:http` HTTP/Dify-compatible connector, timeout/status handling, result normalization. |

### Phase 2 — Integration & hardening (week 5–7)
- Cross-paradigm fan-out for a KB that spans local and live backends; end-to-end unified `retrieve()`.
- Optional managed reranker tier; optional multi-query; caching (exact + conservative semantic, TTL); token-level rate limits.
- Inbound MCP generic tool + list resource finalized; `/v1` two-tier finalized.
- Demo: one `retrieve()` against a KB spanning Qdrant + Neo4j + multimodal + one `live:http` backend returns fused results. ✅ **(v1 done)**

### Later (deferred backlog)
Per-user permissions & ACL freshness · observability + eval harness · scale tuning & latency SLOs ·
public connector SDK · MCP/OpenAPI live connector expansion · ColPali multimodal · event-driven cache busting · LLM query planner.
