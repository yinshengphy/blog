---
title: "技术深潜｜2026年12月23日"
date: "2026-12-23"
description: "围绕Linux / DevOps / Kubernetes的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Linux / DevOps / Kubernetes", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-23】
【今日方向】：Linux / DevOps / Kubernetes

结论：Kubernetes 的“零停机发布”不是只配置 `RollingUpdate`，而是要同时保证 Pod 可接流量、能优雅摘流、进程有序退出，并让发布策略与 PDB、Ingress、长连接和容量约束一致。

**场景**

你负责一个支付 API，运行在 Kubernetes 生产集群：

- 3 个副本，分布在 2 个可用区；
- Ingress-NGINX 转发，接口 P99 要求小于 300ms；
- 单个请求最长可能执行 90 秒，存在 HTTP Keep-Alive；
- 新版本发布期间不能扩容，最多只能维持 3 个 Pod；
- `PodDisruptionBudget` 配置为 `minAvailable: 2`；
- 发布采用 `RollingUpdate`，`maxSurge: 1`、`maxUnavailable: 0`。

某次发布后出现：

1. 新 Pod 已经 `Ready`，但开始收到请求后频繁 502；
2. 旧 Pod 被删除时，部分请求出现 `connection reset by peer`；
3. Deployment 长时间卡在 progressing，偶发所有 Pod CPU 不高但接口 P99 飙升；
4. 回滚后故障缓解，但仍有少量长请求失败。

**面试题**

请你从 Kubernetes 控制器、Service/Ingress 转发、Readiness、优雅终止、连接生命周期和发布容量等角度，分析故障根因，并设计一套可落地的发布与排障方案。要求说明 YAML 关键配置、工程取舍、故障边界，以及如何证明方案有效。

**核心原理**

- `Ready` 只表示 Pod 当前可接收流量，不代表应用已经完成预热，也不代表终止时会立即摘流。
- Pod 删除通常经历：Endpoint 移除、执行 `preStop`、发送 SIGTERM、等待 `terminationGracePeriodSeconds`、最终 SIGKILL；但各组件传播存在延迟。
- 应用必须停止接收新请求，同时等待在途请求完成；仅设置 `preStop: sleep` 不能替代应用级 graceful shutdown。
- `maxUnavailable: 0` 只能约束 Deployment 期望状态，不能保证 Ingress、EndpointSlice、应用连接池在同一时刻完成切换。
- 长请求最长 90 秒，因此终止宽限期、Ingress 超时、应用 shutdown timeout 必须协同，否则必然存在截断请求。

**关键实现**

应用应支持：

1. 收到 SIGTERM 后先标记“拒绝新请求”；
2. 等待 Readiness 变为失败并完成流量摘除；
3. 停止接收新连接，等待在途请求；
4. 到达内部 shutdown deadline 后主动取消残余请求并退出。

示例 Deployment 关键片段：

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  minReadySeconds: 30
  progressDeadlineSeconds: 600
  template:
    spec:
      terminationGracePeriodSeconds: 120
      containers:
      - name: payment
        image: payment:v42
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          periodSeconds: 3
          failureThreshold: 2
        startupProbe:
          httpGet:
            path: /startup
            port: 8080
          periodSeconds: 2
          failureThreshold: 60
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 10"]
```

`preStop` 的 10 秒只是给 EndpointSlice、Ingress 和连接池传播时间；应用本身仍必须监听 SIGTERM 并执行优雅退出。由于最长请求是 90 秒，实际应将：

`terminationGracePeriodSeconds >= 摘流传播时间 + 90 秒 + 安全余量`

例如 120 秒只是起点，应通过压测和生产指标校准。

**工程取舍**

- `maxSurge: 1` 会短暂需要第 4 个 Pod。若“最多 3 个 Pod”是硬限制，则应改为 `maxSurge: 0, maxUnavailable: 1`，但这会先减少容量，可能导致延迟上升甚至不可用。
- 若 3 个副本是硬容量上限，又要求无损发布，通常无法同时满足“完全零容量损失、长请求不断、无额外副本”三个条件，需要业务方接受临时扩容或分批流量切换。
- PDB 主要保护主动驱逐，不等价于发布过程的可用性保证；`minAvailable: 2` 也不保证剩余 Pod 有足够容量。
- `minReadySeconds` 防止新 Pod 刚变 Ready 就立即继续发布，但不能替代真实的业务预热检查。
- 不应把 readiness 永久设置为成功。数据库、依赖服务、线程池或连接池未就绪时，必须返回失败。

**故障边界**

- 若 502 只发生在新 Pod：重点检查应用启动后依赖未就绪、路由注册、端口监听、Ingress 到 Pod 的协议配置。
- 若 reset 只发生在旧 Pod 终止阶段：重点检查 SIGTERM 处理、Ingress keep-alive、HTTP/2 连接复用和 termination grace period。
- 若所有 Pod 都变慢：重点排查发布造成的可用容量下降、连接池耗尽、下游限流、GC、节点 CPU throttling，而不是只看 Pod CPU。
- 若 Deployment 卡住：检查新 Pod 是否持续未 Ready、探针失败、镜像拉取、资源不足、`progressDeadlineSeconds`，不要直接反复回滚掩盖根因。

**监控与排障**

发布前后应关联以下指标：

- Deployment：`updatedReplicas`、`readyReplicas`、`availableReplicas`、`unavailableReplicas`；
- Pod：Readiness 探针失败率、重启次数、OOMKilled、CPU throttling、内存、GC；
- Ingress：5xx、upstream reset、upstream response time、活动连接数；
- 应用：在途请求数、优雅退出耗时、拒绝新请求数、连接池使用率；
- 业务：支付成功率、重复支付、超时和幂等冲突；
- 事件与日志：`kubectl describe pod`、EndpointSlice 变化、Ingress Controller 日志、应用 SIGTERM 日志。

建议排查顺序：

```bash
kubectl rollout status deploy/payment --timeout=10m
kubectl get pods -l app=payment -o wide
kubectl describe pod <pod>
kubectl get endpointslice -l kubernetes.io/service-name=payment -w
kubectl get events --sort-by=.lastTimestamp
kubectl logs <pod> --since=30m
kubectl logs deploy/ingress-nginx-controller --since=30m
```

验证方案不能只看 `kubectl rollout status`，还应在发布期间持续压测长请求、Keep-Alive 和 HTTP/2，确认：

1. 新 Pod 只有在依赖和预热完成后才进入 Endpoint；
2. 旧 Pod 摘流后不再接收新请求；
3. 在途请求能在宽限期内完成；
4. 5xx、reset、P99 和业务成功率无异常；
5. 任何一个 Pod 终止时，剩余容量仍能承受峰值流量。

**常见追问**

- 为什么 Pod 已经从 Service Endpoint 移除，仍可能收到请求？
- `preStop sleep` 与应用真正 graceful shutdown 的边界是什么？
- PDB 为什么不能阻止 Deployment 删除旧 Pod？
- `maxSurge: 0` 和 `maxUnavailable: 0` 能否同时配置？
- 如何处理无法在 120 秒内完成的请求？
- 什么时候应采用金丝雀、蓝绿或 Service 双切，而不是普通 RollingUpdate？

**AI 应用层 GitHub 项目推荐**

[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)：用于编排具备不同角色的自主 AI Agent、实现协作式任务处理的 Python 框架。GitHub 元数据：61,248 stars，最近更新于 2026-12-22。
