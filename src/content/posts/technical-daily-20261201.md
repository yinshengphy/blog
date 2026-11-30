---
title: "技术深潜｜2026年12月01日"
date: "2026-12-01"
description: "围绕AI 工程与大模型应用开发的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["AI 工程与大模型应用开发", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-01】
【今日方向】：AI 工程与大模型应用开发

### 场景+问题

你负责一个面向企业客服的 Java AI 应用：用户问题先经过意图识别，再从企业知识库检索文档，最后由大模型生成带引用的答案。系统约有 2 万家租户、5 亿条文档切片，要求：

- 租户数据严格隔离，文档权限必须在检索阶段生效；
- 在线接口 p95 < 2 秒，支持流式输出；
- 知识库持续增量更新，不能因重建索引导致长时间不可用；
- 答案必须给出可验证引用，禁止无依据编造；
- 模型调用成本可控，外部模型偶发超时、限流或返回不合规 JSON。

近期故障现象是：一次 embedding 模型升级和索引切换后，客服反馈答案“看似相关但引用错误”；部分租户的召回率下降约 30%，p95 从 1.4 秒升至 4.8 秒，模型 token 消耗上升 60%，偶发出现跨租户引用。请你设计整体方案，并说明如何定位和修复。

### 一句话结论

生产级 RAG 的核心不是“把文档塞进 Prompt”，而是以租户权限、索引版本、证据链和可观测性为边界，构建可回滚、可降级、可验证的检索增强系统。

### 核心原理

1. **权限先于相关性**  
   tenant_id、用户角色、文档 ACL 必须作为检索硬过滤条件，不能只放进 Prompt 让模型“自觉遵守”。

2. **召回与生成解耦**  
   先用 BM25/关键词 + 向量进行混合召回，再用 reranker 精排；模型只消费有限且有分数的证据，不能直接访问全库。

3. **索引必须可版本化**  
   embedding 模型、chunk 规则、分词器和向量库 collection 组成索引版本。增量写入和全量重建均采用双写、校验、灰度、原子切换和快速回滚。

4. **答案必须可验证**  
   生成结果采用结构化协议：answer、citations、confidence、refusal_reason。引用只能指向本次检索返回的 chunk_id，并在服务端二次校验。

5. **失败时优先保证正确性**  
   检索为空、证据冲突、模型超时或输出不合规时，应降级为“无法确认+原文链接/转人工”，而不是扩大上下文强行回答。

### 关键实现

请求链路可拆为：`鉴权 → 查询改写 → ACL 过滤 → 混合召回 → 去重/精排 → 上下文预算 → 模型生成 → 引用校验 → 审计`。

关键数据至少包含：

```java
record Chunk(
    String tenantId, String chunkId, String docId,
    String text, Set<String> acl, String indexVersion) {}

record Evidence(String chunkId, String text, double score) {}

record Answer(String content, List<String> citations,
              double confidence, String refusalReason) {}
```

检索时必须把租户和权限下推到数据源：

```java
List<Evidence> retrieve(Query q, User user, String indexVersion) {
    Filter f = Filter.and(
        Filter.eq("tenant_id", user.tenantId()),
        Filter.in("acl", user.roles()),
        Filter.eq("index_version", indexVersion));

    List<Evidence> lexical = bm25.search(q.text(), f, 50);
    List<Evidence> vector  = vectorStore.search(embed(q.text()), f, 50);

    return reranker.rank(deduplicate(merge(lexical, vector)), 8);
}
```

生成前限制上下文 token 数，保留 chunk_id 和来源；生成后校验：

```java
Answer generate(Query q, List<Evidence> es) {
    if (es.isEmpty() || es.get(0).score() < MIN_SCORE)
        return refuse("没有检索到足够证据");

    String prompt = promptBuilder.build(q, es, TOKEN_BUDGET);
    ModelResult r = model.call(prompt, Duration.ofMillis(1200));

    Answer a = parser.parseStrict(r.text());
    Set<String> allowed = es.stream().map(Evidence::chunkId).collect(toSet());

    if (!allowed.containsAll(a.citations()) || a.confidence() < 0.6)
        return refuse("引用或置信度校验失败");
    return a;
}
```

增量 ingestion 要使用事件 ID 或文档版本做幂等键：原文解析、切片、embedding、索引写入均记录状态；失败可重试，不能重复追加。新旧索引并行构建后，用离线评测集比较 Recall@K、MRR、引用准确率和租户隔离测试，再灰度切换。

### 工程取舍

- **混合检索 vs 纯向量**：纯向量语义好但对订单号、错误码、专有名词不稳定；混合检索成本更高，但更适合企业知识库。
- **reranker**：提升精度但增加延迟，应只处理 Top 30～100，并设置超时后退回初始排序。
- **上下文长度**：上下文越长不一定越准，还会增加成本、延迟和“迷失在中间”；应按证据分数、来源多样性和 token 预算截断。
- **流式输出**：可以降低首字节延迟，但最终引用必须在服务端确认后发送，或先流式正文、末尾输出已校验引用；不能把未经验证的 token 当作事实。
- **模型路由**：简单问答使用便宜模型，复杂推理再升级；但路由依据必须可解释并可回放。

### 故障边界、监控与排障

先按“检索问题、索引问题、权限问题、模型问题、成本问题”分层，不要直接调大 Prompt。

1. **先确认请求是否命中新旧索引**  
   记录 `request_id、tenant_id、index_version、embedding_version、chunk_rule_version`。若同一查询在不同版本结果差异大，优先回滚索引，而非修改生成 Prompt。

2. **验证召回链路**  
   对固定评测集比较 Recall@5、Recall@20、MRR、空召回率和 rerank 前后分数。embedding 升级后下降，常见原因是查询与文档使用了不同模型、向量维度/归一化不一致、chunk 规则变化或过滤条件未下推。

3. **排查跨租户引用**  
   对每个 `citation` 反查 chunk 的 tenant_id，并在服务端断言必须等于当前租户；发现一次即阻断响应并告警。缓存 key 必须包含 tenant、用户权限摘要、查询规范化结果和索引版本，禁止只用 query 做 key。

4. **定位延迟和成本**  
   分段统计 embedding、关键词检索、向量检索、rerank、模型首 token、模型总耗时及 token 数。若 rerank 或模型超时，使用短超时、有限重试、指数退避和熔断；禁止无边界重试造成雪崩。

5. **检查生成质量**  
   记录证据 ID、分数、最终 Prompt 哈希、模型版本、finish_reason 和结构化解析失败率，但脱敏保存原文。监控无引用率、引用命中率、拒答率、人工转接率、用户纠错率和离线事实一致性。

### 常见追问

- **如何避免 Prompt Injection？**  
  文档内容视为不可信数据；系统指令与证据分区，禁止证据执行工具或覆盖规则；工具调用采用白名单、参数校验和权限再检查。
- **如何处理文档删除？**  
  删除事件必须进入同一索引流水线，设置 tombstone；查询侧过滤已删除版本，并保证缓存失效。
- **如何评估 RAG？**  
  离线评估召回、排序、引用正确性、答案事实性和拒答准确率；线上结合人工抽检、用户反馈与分租户指标，不能只看 BLEU 或模型自评分。
- **模型输出 JSON 不合法怎么办？**  
  优先使用结构化输出能力；解析失败只允许一次低成本修复调用，仍失败则拒答，不把原始文本当可信答案。

### AI 应用层 GitHub 项目推荐

[The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)

- 简介：An open-source engine that turns continuous content streams into search and monitoring. Durable ingestion, hybrid search, alerts, and plugins for formats, models and business rules.
- 语言：Go
- Star：39,667
- 最近更新：2026-11-30
