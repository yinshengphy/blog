---
title: "技术深潜｜2026年12月25日"
date: "2026-12-25"
description: "围绕AI 工程与大模型应用开发的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["AI 工程与大模型应用开发", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-25】
【今日方向】：AI 工程与大模型应用开发

**场景+问题：**  
某企业为 3000 个租户建设知识库问答平台：约 1000 万份 PDF、Word、网页和工单持续增量接入；要求答案必须带可追溯引用，租户数据绝不能串读，首 token 延迟 P95<2 秒、完整响应 P95<8 秒。上线后出现：部分回答引用旧版本文档，少量回答跨租户，复杂问题延迟升至 15 秒，模型 Token 成本一周上涨 40%。

请你设计生产级 RAG 应用，并说明：数据接入与版本管理、混合检索与权限过滤、重排和上下文组装、模型调用与降级、流式输出、如何定位上述故障，以及如何证明系统没有数据越权。

**一句话结论：**  
生产级 RAG 的核心不是“把文档向量化”，而是把租户权限、文档版本、检索质量、模型治理和可观测性做成一条可验证的端到端链路。

**核心原理：**  
1. **权限先于相关性**：租户、用户、组织、文档 ACL 必须进入检索过滤条件，不能只依赖 Prompt 约束。  
2. **版本必须可追踪**：文档内容、切片、Embedding、索引和 ACL 都带 `docVersion`；删除和撤权要有可传播的失效机制。  
3. **召回与生成解耦**：先用关键词+向量做高召回，再重排；生成模型只能使用经过权限校验的证据。  
4. **答案可验证**：要求模型输出引用 ID，服务端校验引用是否来自本次检索结果；无证据时明确拒答或降级为澄清。

**原理+关键实现+工程取舍：**

推荐链路：  
`解析/OCR → 清洗去重 → 按语义切片 → ACL继承 → Embedding → 增量索引 → BM25+向量召回 → Rerank → 上下文压缩 → LLM → 引用校验`

关键实现应包括：

- **幂等接入**：以 `tenantId + sourceId + contentHash` 去重；任务状态使用 Outbox/事件表，避免“数据库已提交但索引未更新”。
- **切片策略**：按标题、段落和表格边界切分，保留父文档、页码、章节、版本等元数据；不要只按固定 Token 数切割。
- **检索策略**：先做租户和 ACL 过滤，再执行混合召回；TopK 不宜盲目增大，应通过离线评测集选择召回数、重排数和上下文预算。
- **上下文组装**：去重、按文档和章节聚合，限制单文档占比，防止一个长文档挤占全部上下文。
- **模型治理**：按任务路由小模型/大模型；设置超时、重试上限、熔断、Token 预算和敏感信息脱敏。重试必须带幂等请求 ID，避免重复扣费。
- **流式输出**：先返回检索状态和首 token；最终发送 `citations`、`finish_reason` 与审计 ID。不能把未完成的模型文本直接当作最终答案。

关键代码片段：

```java
List<Chunk> hits = search.hybrid(
    query,
    Filter.of("tenantId", tenantId)
          .and("acl", aclSnapshot)
          .and("docVersion", Version.ACTIVE)
);

List<Chunk> evidence = reranker.topK(hits, 8);
Prompt prompt = promptBuilder.withEvidence(evidence)
    .requireCitations()
    .build();

ModelResult result = llm.call(prompt, timeoutMs, budget);
citationVerifier.verify(result.citations(), evidence);
audit.log(tenantId, requestId, evidence, result.usage());
```

**工程取舍：**  
强一致 ACL 会增加索引更新和查询成本，但属于安全底线；Embedding 可异步最终一致，撤权、删除应优先走黑名单/版本校验。Rerank 提升准确率却增加延迟，可按问题复杂度启用。模型降级能保 SLA，但必须标记答案质量等级，不能静默返回低可信结果。

**故障边界+监控排障：**

- **引用旧版本**：检查文档版本链、索引更新时间、消费延迟和缓存 Key；查询必须校验 `activeVersion`，不能只依赖向量库删除。
- **跨租户回答**：优先审计检索请求中的 `tenantId/ACL`，确认过滤是否在向量库服务端执行；再检查缓存是否缺少租户维度。发现越权应立即阻断回答并告警，而不是仅修 Prompt。
- **延迟升高**：分段统计解析、Embedding、混合召回、Rerank、首 token、生成各阶段；重点看 TopK、上下文 Token、模型排队、重试率和超时率。
- **成本上涨**：按租户、模型、路由、Token、缓存命中率拆分；检查重复重试、上下文膨胀、无效长问题和缓存键污染。
- **质量下降**：建立包含“可回答、不可回答、权限边界、时效性、引用正确性”的离线评测集，分别监控 Recall@K、NDCG、引用准确率、拒答准确率和人工采纳率。
- **必须有的审计字段**：`requestId、tenantId、userId、queryHash、retrievedChunkIds、docVersion、model、promptVersion、tokenUsage、policyDecision`。生产日志禁止直接记录原始敏感内容。

**常见追问：**
1. 为什么不能只在 Prompt 里写“不要泄露其他租户数据”？——模型约束不可替代服务端授权。  
2. 如何处理“检索到了但答案仍错”？——区分召回错、重排错、上下文截断、模型推理错和引用校验错。  
3. 如何防 Prompt Injection？——把文档视为不可信数据；指令与证据分离，过滤工具调用权限，输出进行策略校验。  
4. 什么时候不用 RAG？——结构化指标查询优先走受控 API/SQL；RAG 不应替代权限清晰的业务查询。

**GitHub 项目推荐：**  
[The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)：AI 应用层开源引擎，面向持续内容流的搜索与监控，包含持久化接入、混合搜索、告警及格式/模型/业务规则插件。GitHub API 核实：Go，39,722 Stars，最近更新于 2026-12-24。
