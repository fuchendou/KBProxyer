# 外部知识库网关 - 设计规格

**状态：** Draft v1 · **来源依据：** [`discovery.md`](discovery.md)（17 轮需求访谈）  
**架构原型：** 多范式知识织物，即基于可组合开源能力、只负责检索，在异构后端之上提供一个统一契约。

---

## 1. 概览

KB Gateway 是一个 **检索平面**：单个服务，对多个异构知识后端暴露一个统一查询接口。这些后端包括向量/混合搜索、知识图谱、多模态存储和实时外部检索服务。网关返回 **归一化、有分数的文本片段**。调用方（内部应用和 LLM agent）针对一个或多个逻辑知识库（`knowledge_id`）发起 `retrieve()` 调用；网关把请求路由到合适的后端，并行查询它们，归一化并融合结果，最后返回单一排序列表。

网关 **不生成答案**，只返回排序后的 chunk；调用方自己组装 prompt 并运行自己的 LLM。网关负责摄取（针对本地索引语料）、路由、融合、缓存、租户隔离和 connector 抽象。

设计上明确区分两个层次：**知识处理范式**（向量/混合、知识图谱、多模态）和 **实时 connector 协议**（HTTP/Dify-compatible、MCP server、generic REST/OpenAPI）。两者都会归一化到同一个结果 envelope，但它们不是同一种产品选择。

### 1.1 目标（v1）

- **G1 - 统一 retrieve：** 单个 `retrieve()` 可以返回跨多个 KB/backend 的融合排序结果。*（这是 v1 成功标准。）*
- **G2 - 三类本地范式都做薄切片：** 向量/混合、知识图谱和多模态都通过一个接口端到端跑通（广度优先于深度）。文档解析负责服务向量/混合摄取路径。
- **G3 - 两类入站消费表面：** 给内部应用的 REST（`/v1`）；Gateway 暴露给 agent 的 MCP（一个通用 tool）。
- **G4 - 混合数据位置：** 稳定语料摄取到网关自有存储；变化快/带权限的数据源走实时查询。
- **G5 - 可移植性：** 引擎位于 connector interface 后面，未来可以替换/扩展。

### 1.2 非目标（v1）- 见 `discovery.md` 第 2 节

答案合成/生成、per-user 权限裁剪与 ACL 新鲜度、可观测性与检索质量评估、硬延迟 SLO、公开 connector SDK/marketplace、ColPali 多向量多模态、事件驱动缓存失效、大规模容量调优。

---

## 2. 架构

```text
                    +----------------------------------------------------------+
 入站调用方          |                     KB GATEWAY (Go)                     |
 内部应用            |                                                          |
 ---REST /v1------> |  +------------+    +----------------------------------+  |
 LLM agent          |  | Inbound API|    |       Retrieval pipeline        |  |
 ---MCP tool------> |  | REST+MCP   | -> | route -> fan-out -> normalize -> |  |
                    |  +-----+------+    | fuse -> (opt rerank) -> cache    |  |
                    |        |           +----------------+-----------------+  |
                    |  +-----v------+                     |                    |
                    |  | Tenancy    |    +----------------v----------------+   |
                    |  | middleware |    |      Connector abstraction       |   |
                    |  | mandatory  |    |  Backend interface + registry   |   |
                    |  | tenant     |    +------+----------+----------+----+   |
                    |  | filter     |           |          |          |        |
                    |  +------------+    +------v---+ +----v----+ +---v----+   |
 摄取 API --------> |  +------------+    | Local    | | Local   | | Local  |   |
 (push/cron)        |  | Ingestion  |    | vector   | | graph   | | multi- |   |
                    |  | workers    |    | Qdrant   | | Neo4j   | | modal  |   |
                    |  |async queue |    +----------+ +---------+ +--------+   |
                    |  +-----+------+          |                                |
                    |        |           +-----v----------------------------+   |
                    |        |           | Live connector protocols          |   |
                    |        |           | HTTP/Dify · MCP server · OpenAPI  |   |
                    |        |           +----------------------------------+   |
                    |  +-----v--------------------------------------------+    |
                    |  | Control plane: Postgres (registry/config/jobs)   |    |
                    |  |                Redis (queue/cache/rate-limit)    |    |
                    |  +--------------------------------------------------+    |
                    +----------------------------------------------------------+
                             | 托管 API（数据出境）
               +-------------+--------------------------+
               v             v                          v
        Embedding API   Rerank API (optional)    Parsing / graph extraction
      (text + multimodal)                        (managed API or sidecar)
```

### 2.1 组件

| 组件 | 职责 |
|------|------|
| **Inbound API layer** | REST `/v1`（两层：simple + advanced）和 Gateway 暴露的 MCP server（一个通用 retrieve tool + KB list resource）。 |
| **Tenancy middleware** | 从 auth context 解析 tenant；向每个后端查询注入 **强制 tenant partition filter**。隔离路径在设计上必须严密。 |
| **Retrieval pipeline** | Route -> fan-out -> per-backend query -> normalize -> fuse -> optional rerank -> cache。 |
| **Connector abstraction** | 一个 `Backend` interface；registry 把 `knowledge_id` 映射到本地索引型后端和实时协议 connector。v1 只做第一方 connector（内部 SDK）。 |
| **Live connector protocol layer** | 出站 connector，支持 HTTP/Dify-compatible retrieval、MCP server、generic REST/OpenAPI source，并统一归一化到同一个 result envelope。 |
| **Ingestion workers** | 面向 ingested backend 的异步队列 + worker：fetch -> parse -> chunk -> embed -> index，带 content-hash 增量 upsert、去重和 job-status tracking。实时 connector 跳过 ingest。 |
| **Control plane** | Postgres = KB registry、connector config、ingest job state、tenant metadata。Redis = job queue、cache、rate-limit counters。 |
| **External managed APIs** | Embedding（文本 + 多模态）、可选 reranker、文档解析/图抽取。 |

---

## 3. 核心数据模型

### 3.1 知识库（逻辑）

**知识库** 是由稳定 `knowledge_id` 寻址的逻辑单元。关键点是，**一个逻辑 KB 可以跨多个后端**（例如同一份语料在 Qdrant 中做向量搜索，同时在 Neo4j 中作为图）。网关向调用方隐藏这个拓扑，并跨 KB 的后端 fan-out，然后融合结果。

```jsonc
// KB registry record (Postgres)
{
  "knowledge_id": "kb_hr_policies",
  "tenant_id": "acme",
  "display_name": "HR Policies",
  "backends": [                       // 一个 KB -> 多个 backend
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

### 3.2 结果 envelope（统一）

所有后端，无论是向量、图、多模态还是实时后端，都会归一化到 **同一种形态**：带分数的文本片段和 source ID。图路径和媒体片段会被序列化为文本。v1 的 provenance **只保留 source ID**。

```jsonc
{
  "content": "Employees accrue 1.5 vacation days per month ...",
  "score": 0.83,                      // 融合前归一化到 [0,1]
  "source": {                         // source-ID-only provenance
    "knowledge_id": "kb_hr_policies",
    "backend": "qdrant",
    "doc_id": "doc_4412",
    "chunk_id": "doc_4412#7"
  },
  "metadata": { "domain": "hr", "lang": "en", "updated_at": "..." }
}
```

### 3.3 Chunk / document 元数据 schema

**核心字段**（固定且总是存在；用于过滤和生命周期管理）**+ 自由扩展的**用户 metadata：

| 核心字段 | 用途 |
|----------|------|
| `tenant_id` | 强制隔离分区（每次查询都会按它过滤）。 |
| `knowledge_id` | 逻辑 KB 归属。 |
| `doc_id` | 稳定文档标识（去重/增量 upsert）。 |
| `chunk_id` | 稳定 chunk 标识。 |
| `source` | 来源（connector、URI）。 |
| `content_hash` | 增量 ingest 的变更检测。 |
| `created_at` / `updated_at` | 生命周期/新鲜度。 |
| `metadata` (object) | 用于过滤的任意用户 key/value。 |

---

## 4. API 表面

### 4.1 REST `/v1`（两层）

版本管理使用 **URL path**（`/v1`），同一版本内只做向后兼容的加法。**Retrieve 是同步的；ingest 是异步的。**

#### 简单层 - `POST /v1/retrieve`
```jsonc
// request
{
  "knowledge_ids": ["kb_hr_policies"],   // 省略 -> 调用方默认 KB 集合
  "query": "how much vacation do I accrue?",
  "top_k": 8,
  "filters": { "domain": "hr" }          // 标准 filter DSL（第 6 节）
}
// response
{
  "results": [ /* 结果 envelope，见第 3.2 节，已融合并排序 */ ],
  "sources_status": [                     // 局部结果透明度（第 9 节）
    { "knowledge_id": "kb_hr_policies", "backend": "qdrant", "status": "ok",      "took_ms": 41 },
    { "knowledge_id": "kb_hr_policies", "backend": "neo4j",  "status": "timeout", "took_ms": 500 }
  ],
  "partial": true
}
```

#### 高级层 - `POST /v1/retrieve/advanced`
在同一个 envelope 之上增加高级能力：
```jsonc
{
  "knowledge_ids": ["kb_hr_policies", "kb_benefits"],
  "query": "...",
  "top_k": 8,
  "filters": { "$and": [ { "domain": "hr" }, { "lang": "en" } ] },
  "fusion": { "mode": "weighted_blend", "weights": { "qdrant": 1.0, "neo4j": 0.7 } },
  "rerank": { "enabled": true, "model": "cohere-rerank-3", "top_n": 8 },  // opt-in（第 7 节）
  "multi_query": { "enabled": true, "n": 3 },                            // opt-in（第 7 节）
  "per_source": { "qdrant": { "search_type": "hybrid", "alpha": 0.5 } }
}
```

#### 摄取与管理
| Endpoint | 描述 |
|----------|------|
| `POST /v1/knowledge-bases` | 创建/注册一个逻辑 KB 及其 backend 映射。 |
| `GET  /v1/knowledge-bases` | 列出租户可见的 KB（也支撑 MCP list resource）。 |
| `POST /v1/knowledge-bases/{id}/documents` | **按需 push ingest** -> 返回 `{ job_id }`（异步）。 |
| `GET  /v1/jobs/{job_id}` | 摄取 job 状态（`queued`/`running`/`succeeded`/`failed`，以及 counts）。 |
| `DELETE /v1/knowledge-bases/{id}/documents/{doc_id}` | 删除文档（传播到所有后端）。 |

定时 batch/crawl connector 在内部把同一种 ingest job 入队（第 8 节）。

### 4.2 入站 MCP 表面

一个 **通用 retrieve tool**（随着 KB 数量增长仍然稳定）加一个用于发现的 **list resource**：

- **Tool** `retrieve`：参数为 `knowledge_ids?`、`query`、`top_k?`、`filters?`。返回同样的 result envelope。语义映射到 `POST /v1/retrieve`。
- **Resource** `knowledge-bases://`：列出可用 KB（id、name、description），让 agent 在运行时选择 `knowledge_ids`。

### 4.3 出站实时 connector 协议

实时 connector 是面向后端的 adapter，不是额外的知识处理范式。它们把协议特定的请求/响应映射到本地引擎也使用的内部 `BackendQuery` 和 `Result` envelope。

| 协议 | v1 姿态 | 说明 |
|------|---------|------|
| **HTTP / Dify-compatible** | **推荐的 v1 live 默认方案** | 可以兼容 Dify 风格检索服务，但网关核心契约仍保持 `retrieve()`。 |
| **MCP server** | 一等实时 connector | 发现并调用远程 MCP retrieval tool，然后归一化返回 chunk。 |
| **Generic REST/OpenAPI** | Adapter 模式 | 通过静态 connector config/OpenAPI 映射接入非 Dify-compatible 的搜索 API。 |

---

## 5. Connector / backend 抽象

所有后端都实现一个 Go interface（内部 SDK；v1 不做公开 marketplace）。registry 把 `knowledge_id` 解析为一个或多个 `Backend` instance。

```go
// Backend 是每个 engine/connector 都要实现的单一抽象。
type Backend interface {
    Type() string                                   // "qdrant" | "neo4j" | "multimodal" | "live:confluence" ...
    Capabilities() Caps                             // hybrid?, filters?, modalities?, live?

    // Query 运行某个后端的检索，并返回归一化、有分数的结果。
    // 实现方必须应用来自 ctx 的 tenant filter，并把标准 filter DSL
    // 转译成自己的原生 filter 语言。
    Query(ctx context.Context, q BackendQuery) ([]Result, error)

    // Ingest 只由 "ingested" 后端实现（vector/graph/multimodal）。
    // Live connector 返回 ErrLiveOnly。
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

**v1 connectors：**
- `qdrant`：向量 + **原生 sparse+dense hybrid**（不单独引入 Elasticsearch）。主存储。
- `neo4j`：知识图谱；图检索模式在 **内部** 路由，结果序列化为文本片段。
- `multimodal`：专用 Qdrant collection，保存 **单向量多模态 embedding**；通过 cosine 支持文本和图片查询。
- `live:http`：HTTP/Dify-compatible 检索服务（不做本地副本）；把外部 chunk 映射为 `Result`。
- `live:mcp`：远程 MCP server connector；调用配置好的 retrieval tool/resource。
- `live:openapi`：generic REST/OpenAPI adapter，用于 source-specific search API。

### 5.1 方案矩阵与 v1 默认选择

该矩阵记录备选方案，但不扩大 v1 实现范围。v1 每条 lane 只实现一个默认方案；其他选项用于设计评审和未来替换时避免重新解释架构。

| Lane | v1 默认 | 备选方案 | 主要取舍 |
|------|---------|----------|----------|
| **Vector + hybrid** | Qdrant dense+sparse hybrid | OpenSearch/Elasticsearch hybrid；Postgres pgvector + full-text 或 Vespa | Qdrant 减少系统数量且过滤能力强；备选适合已经标准化搜索集群或 SQL 的团队。 |
| **Knowledge graph** | Neo4j property graph | Memgraph/Apache AGE；RDF/SPARQL triple store | Neo4j 图工具成熟；备选适合 Postgres-native 或 ontology-first 环境。 |
| **Multimodal** | Qdrant + 单一多模态 embedding | ColPali/ColQwen 多向量；OCR/caption 文本索引 + image-vector 双通道 | 单向量简单且成本低；备选能提升视觉丰富文档召回，但复杂度更高。 |
| **Live connector protocols** | HTTP/Dify-compatible connector | MCP server connector；generic REST/OpenAPI connector | HTTP/Dify 最容易对接现有 RAG 系统做测试；MCP 和 OpenAPI 扩大集成覆盖面。 |

---

## 6. 标准 filter DSL

调用方只用 **Mongo 风格 DSL** 表达一次过滤条件；每个 connector 把它转译为自己的原生 filter 语言。相比 post-filter，**优先 pre-filter**（把谓词推入引擎）。

```jsonc
{ "$and": [
    { "domain": "hr" },
    { "lang": { "$in": ["en", "de"] } },
    { "updated_at": { "$gte": "2025-01-01" } }
]}
```

支持的操作符（v1）：`$and`、`$or`、`$not`、`$eq`、`$ne`、`$in`、`$nin`、`$gt/$gte/$lt/$lte`。  
**tenant filter 由 middleware 注入**，并 `$and` 到每个转译后的查询上，调用方不能删除或覆盖它。

---

## 7. 检索管线

```text
retrieve(req)
  1. AuthN/Z + resolve tenant            -> tenant_id（强制）
  2. Cache lookup                        -> 精确匹配；保守语义缓存（高阈值）
  3. Resolve knowledge_ids -> backends   -> 调用方指定；否则对 KB 的全部后端 fan-out
  4. (opt) Multi-query expansion         -> N 个 paraphrase（默认关闭）
  5. Embed query (managed API)           -> 文本和/或图片 embedding
  6. Fan-out queries to backends         -> 本地索引 + 实时 connector；每个后端有 timeout
  7. Normalize each backend's scores     -> 映射到 [0,1]
  8. Fuse                                -> 跨后端加权混合（默认）
  9. (opt) Rerank                        -> 在融合候选池上做托管 cross-encoder rerank（Cohere）
 10. Assemble envelope + sources_status  -> 如果有任何后端降级，则设置 partial flag
 11. Cache store (short TTL) + return
```

### 7.1 路由（第 3 步）
- **调用方指定：** `knowledge_ids`（以及可选的 `per_source`）指定目标。
- **默认 fan-out-all：** 如果未指定，则查询命名 KB 的 *全部* 后端并融合。
- v1 没有 LLM planner（延期；抽象为它保留空间）。

### 7.2 融合与排序（第 7 到 9 步）
- **默认：** 每个后端的分数先 **归一化到 [0,1]**，然后使用 KB/backend 权重做 **加权混合**。
- **已知限制：** Qdrant 与 Neo4j 的原始分数天然不可比；归一化是启发式方法。
- **缓解（opt-in）：** 针对质量敏感查询，在融合候选池上使用 **托管 reranker**（Cohere Rerank）。默认路径仍然只做 blend，以控制成本/延迟。fusion interface 的设计允许 reranker 在不改契约的情况下接入。

### 7.3 查询改写（第 4 步）
可选 **multi-query expansion**（生成 N 个 paraphrase，fan out，再融合）。默认关闭以保护延迟/成本；按请求启用。

---

## 8. 摄取管线

**触发方式：** 按需 API push **以及** 定时 batch/crawl（ingested connector 会把同一种 job 入队）。  
**执行方式：** 异步队列（Redis）+ worker pool；每个 job 都在 Postgres 中跟踪。
实时 connector 不进入这条 ingest pipeline，除非它对应的 source 也需要本地索引。

```text
ingest job:
  fetch (connector) -> parse (pluggable) -> chunk (layout-aware, gateway-owned)
  -> embed (managed API) -> upsert into backend(s) with content_hash
```

### 8.1 文档解析与 chunking
- **每个文档可插拔 parser：** 把每个文档路由到合适的 parser backend（例如托管解析 API，或在没有 API 时使用 Python sidecar）。网关拥有契约，而不是绑定单一 parser。
- **chunking 由网关负责，且 layout-aware：** 尊重标题/章节/表格边界；在不同 parser 之间保持一致，保证下游 embedding/indexing 统一。

### 8.2 增量 upsert 与去重
- 每个文档带有稳定 `doc_id` 和 `content_hash`。
- 重新 ingest 时：比较 hash -> **只 upsert 变更文档**，按 `doc_id` 去重，并传播删除。避免浪费的全量 re-index。

### 8.3 知识图谱构建（schema-guided + incremental）
- **ontology-constrained extraction：** 由声明式 schema（实体/关系类型）指导 LLM 抽取，以提高精度并支持可靠的 NL2Cypher。（抽取通过托管 LLM API 运行。）
- **增量 upsert** 到 Neo4j，不做天真的全量重建。
- **检索模式在内部路由：** 网关按查询选择 local/global/hybrid graph retrieval，并返回文本片段；调用方永远看不到图专有旋钮（保持统一契约）。

### 8.4 多模态
- **单一多模态 embedding**（托管 API）写入专用 Qdrant collection；cosine 评分。
- 接受 **文本和图片查询**；两者都会 embed 到共享多模态空间。
- ColPali 风格的多向量 late interaction 是面向视觉丰富文档的 **未来升级**。

---

## 9. 横切关注点

### 9.1 租户与隔离（共享池）
- **共享池模型：** 共享 index/collection，通过 `tenant_id` 分区。
- **强制 tenant filter：** middleware 把 `tenant_id` 注入每个后端查询；它会 `$and` 到转译后的 filter 上，调用方不能覆盖。
- **风险（已跟踪）：** per-user 权限延期，因此 tenant filter 是 v1 的 *唯一* 隔离边界；注入路径必须严密，并且每个 connector 都要有单元测试。

### 9.2 失败处理（partial + flag）
- Fan-out 使用 **每后端 timeout**；慢/不可用的后端不会让整个请求失败。
- 响应包含 `sources_status[]`（每个后端的 `ok`/`timeout`/`error` + `took_ms`）和顶层 `partial` flag，让调用方知道覆盖范围不完整。

### 9.3 缓存与 rate limiting
- **缓存：** 精确匹配始终启用；**保守语义缓存**（只使用高相似度阈值），避免返回偏题结果。对重复输入使用 **embedding cache**。
- **失效：** v1 使用 **短 TTL**（事件驱动 busting 延期）。
- **Rate limiting：** 使用 **token 级**限制（不只是请求数），控制 embedding/rerank/LLM-extraction 成本；计数器在 Redis 中。

### 9.4 可观测性与评估
- **v1 延期**（见风险）。只做最小结构化日志。在优化检索质量前，补充 OTel tracing + recall@k/MRR/nDCG golden-set eval。

---

## 10. 技术栈与部署

| 层 | 选择 |
|----|------|
| Gateway service | **Go**（gateway/router/orchestrator；ML 工作通过托管 API / sidecar） |
| Vector + hybrid | **Qdrant**（原生 sparse+dense）；备选见第 5.1 节 |
| Knowledge graph | **Neo4j**；备选见第 5.1 节 |
| Multimodal | **Qdrant collection** + 托管多模态 embedding；备选见第 5.1 节 |
| Live connector protocols | **HTTP/Dify-compatible** 用于 v1 live demo；MCP server 和 generic REST/OpenAPI 作为记录在案的选项 |
| Embeddings / rerank / parsing | **托管 API**（OpenAI/Voyage/Cohere；可选 Cohere Rerank；解析 API 或 Python sidecar） |
| Control-plane state | **Postgres**（registry/config/jobs） |
| Queue / cache / rate-limit | **Redis** |
| Packaging | **Docker Compose**（单机：gateway + Qdrant + Neo4j + Postgres + Redis） |

**Go 的含义：** 因为 Go 的 ML 生态较薄，所有重型 ML（embedding、reranking、parsing、graph extraction）都委托给托管 API 或小型 Python sidecar。Go 负责 routing、fan-out、fusion、tenancy、ingestion orchestration 和 API surface。

---

## 11. 风险与缓解（来自 `discovery.md` 第 3 节）

| # | 风险 | 缓解 |
|---|------|------|
| 1 | Qdrant 与 Neo4j 之间的 score-blend 很脆弱 | 在融合候选池上使用可选托管 reranker；fusion interface 为 reranker 预留。 |
| 2 | 共享池租户模型 + per-user 权限延期 -> 泄露风险 | 强制且不可覆盖的 tenant-filter middleware；每个 connector 单元测试；为以后设计 ACL 层。 |
| 3 | Go + 较薄的 ML 生态 | 将所有 ML 委托给托管 API / Python sidecar；Go 只做编排。 |
| 4 | “所有范式都做薄切片” + 托管 API 成本（图抽取、多模态 embed） | token 级 rate limit、预算控制、积极缓存。 |
| 5 | eval 延期 -> fusion/weight 调优盲目 | 作为 v1 论点可以接受；在扩大质量前增加 eval harness。 |
| 6 | 方案矩阵导致范围膨胀 | v1 每条 lane 只实现一个默认方案；备选方案用于之后替换，不同时交付。 |
| 7 | 实时 connector 协议不匹配 | 将 HTTP/Dify、MCP、OpenAPI 统一归一化到 `live:*` 后面；核心 `retrieve()` 契约不绑定任何单一协议。 |

---

## 12. 分阶段交付计划（7 人以上团队）

**v1 成功标准：** 一个 `retrieve()` 返回跨多个 KB/backend 的融合排序结果。策略是并行工作流构建 **三类本地范式薄切片 + 一个实时 connector**。

### Phase 0 - 基础（共享，week 1-2）
- Go service skeleton、REST `/v1` + 入站 MCP scaffolding、config model。
- `Backend` interface + registry；result envelope；标准 filter DSL + transpiler harness。
- 本地与实时 connector registry 形态（`qdrant`、`neo4j`、`multimodal`、`live:http`）。
- Postgres schema（KB registry、jobs）+ Redis（queue、cache、rate-limit）。
- **Tenancy middleware**（强制 tenant filter）先落地，因为所有内容都依赖它。
- Docker Compose stack。

### Phase 1 - 并行范式工作流（week 2-5）
| Workstream | Deliverable |
|------------|-------------|
| **A. Vector/hybrid** | Qdrant connector（原生 hybrid）、托管 text embedding、ingest path。 |
| **B. Doc-parsing RAG** | 可插拔 parser routing + 网关 layout-aware chunking -> 写入 A 的 index。 |
| **C. Knowledge graph** | Neo4j connector、schema-guided incremental extraction、内部模式路由 -> 文本片段。 |
| **D. Multimodal** | 多模态 Qdrant collection、托管多模态 embedding、文本+图片查询。 |
| **E. Pipeline & fusion** | Routing（调用方指定 + fan-out）、score-normalize + weighted blend、partial-result handling。 |
| **F. Ingestion platform** | 异步队列 + worker、job status、content-hash 增量 upsert + 去重、push + 定时触发。 |
| **G. Live connector protocol** | `live:http` HTTP/Dify-compatible connector、timeout/status handling、result normalization。 |

### Phase 2 - 集成与加固（week 5-7）
- 对跨本地与实时后端的 KB 做跨范式 fan-out；端到端统一 `retrieve()`。
- 可选托管 reranker 层；可选 multi-query；缓存（精确 + 保守语义，TTL）；token 级 rate limit。
- 入站 MCP 通用 tool + list resource 定稿；`/v1` 两层 API 定稿。
- Demo：对一个跨 Qdrant + Neo4j + multimodal + 一个 `live:http` 后端的 KB 调用 `retrieve()`，返回融合结果。**（v1 完成）**

### Later（延期 backlog）
per-user 权限与 ACL 新鲜度、可观测性 + eval harness、规模调优与延迟 SLO、公开 connector SDK、MCP/OpenAPI live connector 扩展、ColPali 多模态、事件驱动缓存失效、LLM query planner。
