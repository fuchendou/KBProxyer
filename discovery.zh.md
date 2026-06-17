# 外部知识库网关 - 需求发现

> 来自一次结构化需求访谈的记录（17 轮，约 55 个决策）。
> 本文件是 `spec.md` 的来源依据。每条记录都包含问题、选择的答案以及设计含义。

---

## 0. 背景研究摘要

**外部知识库网关** 是一个抽象层，位于多个异构知识后端之前。这些后端可能包括向量/混合搜索、文档解析型 RAG、知识图谱、多模态存储、结构化数据库、实时 SaaS 数据源等。网关对外暴露 **一个检索接口**，通常由 LLM agent 使用。几乎通用的契约是一个很窄的动作：
`retrieve(query, top_k, filters) -> ranked [{content, score, metadata, source}]`，每个后端都隐藏在 connector/adapter 后面。

**所有设计都会面对两组核心张力：**
1. **本地一次性索引**（排序一致、低延迟、完整的混合检索控制，但会复制数据且可能变旧）
   对比 **实时远程查询**（数据新鲜、保留原生权限、不复制数据，但每次查询都有延迟、可能局部失败、不同后端分数不可比）。
2. 网关中做 **集中融合/重排**，对比 **把排序委托给各个后端**。

**市场上有三类路线：** 托管的一体化方案（AWS Bedrock KB、Vertex AI Search、Azure AI Search agentic retrieval）、可组合开源方案（LlamaIndex `BaseRetriever`/`QueryFusionRetriever`/`RouterRetriever`、Dify 和 RAGFlow 的 "External Knowledge API"）、以及 MCP 原生方案（把后端作为 MCP server，在运行时发现）。

**本项目得到的架构原型：** 一个 **多范式知识织物**，即基于可组合开源能力、只负责检索，在一个统一契约后面服务本地知识处理范式和实时 connector 协议。

**分层原则：** 向量/混合、知识图谱、多模态是 **知识处理范式**。MCP、HTTP/Dify-compatible、generic REST/OpenAPI 是 **实时 connector 协议**。架构和产品 UX 里应把两者分开表达，避免用户把“知识如何表示”和“外部服务如何接入”混为一谈。

---

## 1. 决策记录

### 第 1 轮 - 基础范围
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 1 | 网关的核心工作是什么，它返回给调用方什么？ | **只负责检索**（返回排序后的 chunk；调用方自己组装 prompt 并运行 LLM） | 网关是纯粹的 **检索平面**；不做答案生成，不在生成阶段引入 LLM。 |
| 2 | 主要消费者是谁？ | **内部应用 + LLM agent** | 既需要稳定的机器 API，也需要面向 agent 的工具表面。 |
| 3 | 首发需要支持哪些能力？ | **三类本地处理范式 + 实时 connector**：向量/混合、知识图谱、多模态，以及 MCP/HTTP 实时接入。文档解析型 RAG 作为向量/混合摄取路径的一部分。 | 仍是宽口径的 "knowledge fabric"，但明确区分处理范式和接入协议。 |

### 第 2 轮 - 构建姿态与数据位置
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 4 | 是自建还是购买？ | **可组合开源**（LlamaIndex/LangChain 风格 + 自己的胶水层） | 完全控制检索/融合；需要自建并运维 connector、融合、安全和运维能力。 |
| 5 | 本地摄取并索引，还是实时查询数据源？ | **混合**：稳定语料本地摄取，变化快/带权限的数据源实时查询 | 两条检索路径：本地索引 + 实时查询 connector。 |
| 6 | 第一天需要接入多少后端系统？ | **少数几个引擎**（2 到 4 个） | 范围聚焦，并且可证明。 |

### 第 3 轮 - 查询契约、路由、融合
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 7 | 统一查询契约应该多丰富？ | **两层**：简单 `retrieve()` + 高级 endpoint | 便于应用快速采用，同时给高级调用方保留强能力。 |
| 8 | 如何决定查询哪些后端？ | **调用方指定 + 默认全量 fan-out** | 调用方可以指定 source；否则查询全部后端并融合。 |
| 9 | 如何合并/排序异构结果？ | **分数归一化 -> 加权混合**（默认不做集中 rerank） | 已标记风险：跨引擎分数天然不可比，因此后续在第 14 轮加入 reranker。 |

### 第 4 轮 - 结果与文档解析
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 10 | 统一结果 envelope 是什么？ | **归一化、有分数的文本片段 + source ID** | 图路径/媒体会序列化为文本；调用方契约统一且精简。 |
| 11 | provenance/citation 的严格程度？ | **只保留 source ID** | 轻量级 grounding；不强制页码、bbox、时间戳。 |
| 12 | 文档解析策略和 chunking 由谁负责？ | **每个文档可插拔解析器 + 网关负责 layout-aware chunking** | 按文档路由到不同 parser；网关统一 chunking 标准。 |

### 第 5 轮 - 知识图谱与多模态
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 13 | 图检索模式如何暴露？ | **内部归一化**（一个 `retrieve()` 路由不同图检索模式；返回文本片段） | 隐藏图细节，保持统一契约。 |
| 14 | 图抽取和新鲜度如何处理？ | **schema-guided ontology + incremental upserts** | 生产级知识图谱；精确 NL2Cypher，不做全量重建。 |
| 15 | 多模态表示/评分和查询模态如何设计？ | **单一多模态 embedding + cosine；接受文本和图片查询** | 务实基线；ColPali 多向量能力作为后续升级。 |

### 第 6 轮 - 引擎抽象、查询改写、租户
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 16 | 混合搜索 + 元数据过滤如何抽象？ | **标准 Mongo 风格 filter DSL**，每个后端自行转译（优先 pre-filter） | 一套 filter 语言；每个引擎有自己的 transpiler。 |
| 17 | 网关是否做查询改写/扩展？ | **可选 multi-query**（opt-in flag，默认关闭） | 按需提升 recall；默认保护延迟。 |
| 18 | 租户隔离模型和规模？ | **共享池模型**：共享索引 + tenant partition-key + 强制 tenant filter | 软件层隔离；漏掉 filter 就会泄露（见第 7 轮）。 |

### 第 7 轮 - 权限与协议
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 19 | 是否按最终用户做权限裁剪？ | **延期**：暂时不在范围内 | v1 只应用租户边界；per-user ACL 之后再做。 |
| 20 | 权限撤销后的 ACL 新鲜度 SLA？ | **延期** | v1 不做 per-user ACL 同步。 |
| 21 | 入站协议表面有哪些？ | **REST + Gateway 暴露的 MCP** | REST 给内部应用；MCP（通用 tool）给 agent。这是调用方面向的表面，和出站实时 connector 不同。 |

### 第 8 轮 - 可扩展性、成本、可观测性
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 22 | connector/plugin 的可扩展性？ | **先做内部 connector SDK**（之后再做公开 SDK）+ **实时 connector 协议层** | 内部接口清晰；当前只做第一方 connector。实时 connector 协议包括 HTTP/Dify-compatible、MCP server、generic REST/OpenAPI。 |
| 23 | 首发是否做 rate limit / cost control？ | **缓存（精确 + 语义）+ token 级 rate limit** | 通过 cache 和 token budget 控制成本。 |
| 24 | 可观测性 + 检索质量评估？ | **延期**（“现在不做”） | v1 没有 eval harness / tracing（作为风险记录）。 |

### 第 9 轮 - 性能边界与失败处理
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 25 | v1 的语料规模？ | **暂时未知**：按可移植性设计 | 保持引擎可替换；规模优化后置。 |
| 26 | `retrieve()` 的 p95 延迟预算？ | **没有硬指标**：质量优先 | 允许 fan-out、multi-query、reranking 和实时 source。 |
| 27 | fan-out 的某个后端慢或不可用时怎么办？ | **返回局部结果 + 每个 source 的状态标记** | 有韧性；响应会标明覆盖不完整。 |

### 第 10 轮 - 具体引擎与备选方案
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 28 | Vector + hybrid 有哪些方案？ | **v1 默认：Qdrant**；备选：OpenSearch/Elasticsearch hybrid；Postgres pgvector + full-text 或 Vespa | Qdrant 让 v1 更小且易自托管；备选方案用于不同运维/搜索要求。 |
| 29 | 关键词/稀疏 + hybrid 如何处理？ | **v1 默认：放在向量数据库里**（Qdrant 原生 sparse+dense） | v1 不单独引入 Elasticsearch，系统更少。Elasticsearch/OpenSearch 是记录在案的备选，而不是 v1 依赖。 |
| 30 | GraphRAG 的图引擎有哪些方案？ | **v1 默认：Neo4j**；备选：Memgraph/Apache AGE；RDF/SPARQL triple store | Neo4j 是务实的 property-graph 默认方案；备选覆盖轻量 Postgres-native graph 或 ontology-first 部署。 |

### 第 11 轮 - Embedding 与推理托管
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 31 | 文本 embedding 方案？ | **托管 API**（OpenAI/Voyage/Cohere） | 不做 GPU 运维；有 token 成本和数据出境。 |
| 32 | 多模态表示有哪些方案？ | **v1 默认：单一多模态 embedding + Qdrant cosine**；备选：ColPali/ColQwen 多向量；OCR/caption 文本索引 + image-vector 双通道 | 单向量是务实基线；更强的视觉文档检索作为升级路径保留。 |
| 33 | 推理托管姿态？ | **全面使用托管 API** | 内容会离开边界用于 embed/parse（数据驻留问题延期）。 |

### 第 12 轮 - 摄取管线
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 34 | 摄取触发方式？ | **按需 API push + 定时 batch/crawl** | 显式 push + 周期性 pull connector。 |
| 35 | 变更/重复如何处理？ | **增量 upsert + 去重**（content-hash） | 正确更新/删除，避免浪费的全量重建。 |
| 36 | 摄取 job 的结构？ | **异步队列 + worker**，带 job status | 可扩展；parse+embed+index 管线有韧性。 |

### 第 13 轮 - 实现栈
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 37 | 主语言/框架？ | **Go** | 很适合作网关/编排器；ML 库较薄，因此重活通过 API/sidecar。 |
| 38 | 控制平面状态存储？ | **Postgres + Redis** | Postgres 存 registry/config/job state；Redis 做 queue/cache/rate-limit。 |
| 39 | v1 部署目标？ | **Docker Compose** | 单机：gateway + Qdrant + Neo4j + Postgres + Redis。 |

### 第 14 轮 - Reranking 与缓存细节
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 40 | 是否在 score-blend 之上加 reranker 层？ | **可选托管 rerank**（Cohere），默认仍然是 blend | 质量敏感查询可以 opt-in rerank；接口为它预留。 |
| 41 | 语义缓存的风险姿态？ | **精确缓存 + 保守语义缓存**（只用高相似度阈值） | 在低错误结果风险下节省成本。 |
| 42 | 缓存失效？ | **短 TTL** | 简单控制陈旧性；event-busting 之后再做。 |

### 第 15 轮 - KB 数据模型
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 43 | 调用方如何定位知识？ | **逻辑 `knowledge_id`** 映射到内部 backend | 对调用方隐藏拓扑（Dify 风格）。 |
| 44 | 一个逻辑 KB 能否跨多个后端？ | **可以，KB 跨后端**；网关 fan-out + fuse | 一个 KB 可以同时由 Qdrant + Neo4j + multimodal 支撑。 |
| 45 | chunk/document 的元数据 schema？ | **核心字段 + 自由扩展字段** | 固定核心字段（tenant、kb_id、doc_id、source、timestamps、hash）+ 任意用户 metadata。 |

### 第 16 轮 - API 表面细节
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 46 | MCP 检索形态？ | **一个通用 retrieve tool** + 用于 KB 发现的 list resource | KB 数量增长时仍然稳定。 |
| 47 | API 版本管理？ | **URL path `/v1`**，版本内只做加法 | 明确且常见。 |
| 48 | 响应模式？ | **同步 retrieve，异步 ingest** | ingest 返回 job id，符合 worker 管线。 |

### 第 17 轮 - MVP 排期
| # | 问题 | 答案 | 设计含义 |
|---|------|------|----------|
| 49 | 第一个可交付里程碑范围？ | **三类本地范式薄切片 + 一个实时 connector 协议** | 同时验证本地多范式检索和外部实时接入，但不实现所有候选方案。 |
| 50 | 团队规模/构建背景？ | **较大团队（7 人以上）** | 可以并行推进多个范式工作流。 |
| 51 | v1 主要成功标准？ | **跨本地与实时后端的统一 retrieve 可工作** | 一个 `retrieve()` -> 来自 Qdrant + Neo4j + multimodal + 一个 live connector 的融合排序结果，这就是核心论点。 |

---

## 2. v1 延期/范围外事项（之后再回看）

- **per-user 权限裁剪与 ACL 新鲜度**（R19、R20）：v1 只应用租户边界。
- **可观测性与检索质量评估**（R24）：初期没有 tracing/eval harness。
- **规模调优**（R25）：按可移植性设计，明确规模后再优化。
- **硬延迟 SLO**（R26）：当前质量优先于延迟。
- **公开 connector SDK / marketplace**（R22）：先只做内部 SDK。
- **v1 默认方案之外的替代引擎/协议**（R28、R30、R32、R49）：记录方案矩阵，但每条 lane 先只实现一个默认方案。
- **ColPali 多向量多模态**（R32）：先做单向量基线。
- **事件驱动缓存失效**（R42）：先使用 TTL。

## 3. 需求发现阶段标记的开放风险

1. **分数归一化 + blend 在 Qdrant 与 Neo4j 之间很脆弱**（分数尺度不可比）。通过可选托管 reranker（R40）缓解。
2. **共享池租户模型 + 权限延期**（R18 + R19）：如果漏掉 tenant filter，就会跨租户泄露。即便 per-user ACL 延期，强制 tenant-filter middleware 也必须绝对可靠。
3. **Go + 较薄的 ML 生态**（R37）：解析、embedding、图抽取需要托管 API 或 Python sidecar；不做进程内 ML。
4. **“所有范式都做薄切片” + 托管 API embedding**（R49 + R33）：图抽取（LLM 调用）和多模态 embedding 成本可能较高，需要相应预算。
5. **eval 延期**（R24）：没有 recall@k/groundedness 指标时，fusion/weight 调优是盲调。作为 v1 论点可以接受，但在扩大质量前必须补上。
6. **实时 connector 协议不匹配**（R22 + R49）：Dify-compatible HTTP、generic REST/OpenAPI、MCP server 的鉴权、schema、timeout 行为不同。需要统一到 `live:*` 后面，但不要把核心网关契约绑定到任何单一协议。
