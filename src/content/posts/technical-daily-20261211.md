---
title: "技术深潜｜2026年12月11日"
date: "2026-12-11"
description: "围绕Linux / DevOps / Kubernetes的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Linux / DevOps / Kubernetes", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-12-11】
【今日方向】：Linux / DevOps / Kubernetes

**问题：**  
某 Java 订单服务运行在 Kubernetes 生产集群，跨 3 个可用区、Deployment 12 副本，入口为云 LB + Ingress。发布新版本时要求零业务中断，SLO 为 99.95%，正常请求耗时 100～800ms，但部分支付请求可能持续 30 秒，并存在 WebSocket 连接。约束是最多同时增加 20% Pod，不能临时扩容数据库，发布期间 HPA 仍可能缩容。

最近滚动发布时出现：Ingress 5xx 从 0.01% 升至 2%，客户端大量 499；旧 Pod 日志出现 `SIGTERM` 后仍有请求处理中，部分请求被重置。Deployment 最终显示成功，Pod 数量和 readiness 也正常。你如何定位根因并设计修复方案？

**一句话结论：**  
这通常不是“Pod 已 Ready 但程序不稳定”，而是终止流程中应用停止接收新流量、EndpointSlice/Ingress/LB 更新和长连接排空存在时间差，必须实现应用级优雅下线并配合合理的滚动参数、探针和可观测性。

**核心原理：**

1. Pod 删除后，EndpointSlice 更新、kube-proxy/Ingress/LB 同步并非瞬时完成；旧 Pod 在短时间内仍可能收到新请求。
2. `readinessProbe` 失败只表示“不应接收新流量”，不等于已有连接立即消失。
3. kubelet 终止容器时会执行 `preStop`，随后发送 `SIGTERM`，超出 `terminationGracePeriodSeconds` 才发送 `SIGKILL`。
4. Java 应用必须在收到 `SIGTERM` 后停止接收新请求、等待在途请求完成，并对 WebSocket/长请求设置明确上限。
5. `PodDisruptionBudget` 主要约束自愿驱逐，不保证 Deployment 发布期间绝对零中断；`maxUnavailable: 0` 也不能解决 LB 传播延迟。

**关键实现：**

Deployment 至少应具备足够的排空时间、稳定探针和保守发布策略：

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 20%
  minReadySeconds: 30
  progressDeadlineSeconds: 900
  template:
    spec:
      terminationGracePeriodSeconds: 90
      containers:
      - name: order
        image: order:v2
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          periodSeconds: 5
          failureThreshold: 2
        lifecycle:
          preStop:
            httpGet:
              path: /internal/drain
              port: 8080
```

`/internal/drain` 应幂等地将应用标记为 draining，使 `/ready` 立即返回失败；应用收到 `SIGTERM` 后停止接收新请求，等待在途请求，最后关闭 HTTP、数据库连接池和消息消费者。`preStop` 不应只是无条件 `sleep`，因为它无法确认请求是否已排空；若必须使用短暂 sleep，应作为 LB/Ingress 传播延迟的兜底，而不是主要机制。

Java 服务还应设置连接和请求超时，避免单个请求无限占用优雅退出窗口；对消费型服务先暂停拉取，再处理完已获取消息，并确保 ack、幂等和重试策略一致。

**工程取舍：**

- `maxUnavailable: 0` 能降低容量风险，但会增加发布耗时，并要求集群有足够资源容纳 `maxSurge`。
- `terminationGracePeriodSeconds` 不能无限增大，否则发布、节点维护和故障恢复都会变慢。
- `minReadySeconds` 可避免刚 Ready 就继续淘汰旧 Pod，但会降低发布速度。
- PDB、反亲和性、TopologySpread Constraints 可减少单 AZ 或单节点风险，但不能替代应用排空。
- 长连接应优先采用连接迁移、服务端最大连接年龄和客户端重连；无法在固定窗口内排空的请求，不应依赖 Pod 终止流程保证完成。

**监控、排障与故障边界：**

先区分“应用主动拒绝”“连接被代理转发到已终止 Pod”和“应用自身异常”：

1. 对齐发布时间线：  
   `kubectl rollout history/status`、Pod `deletionTimestamp`、容器退出码、Ingress access log、LB 5xx/499、EndpointSlice 变更时间。
2. 检查终止过程：  
   `kubectl describe pod` 查看 `PreStopHook`、探针失败、`Killing` 事件；确认是否因 `terminationGracePeriodSeconds` 到期被 `SIGKILL`。
3. 对比指标：  
   在途请求数、请求耗时分位数、连接数、readiness 状态、Ingress upstream reset、Java 线程池/连接池、GC pause、CPU throttling、OOMKilled。
4. 验证传播延迟：  
   删除一个 Pod，在其 `/ready` 变为失败后持续压测，观察 Ingress 是否仍将新请求转发到该 Pod；同时查看 EndpointSlice 和 Ingress Controller 日志。
5. 复现长请求与 WebSocket：  
   在滚动发布期间建立连接，确认应用是否主动发送关闭信号、客户端是否按退避策略重连，以及重连是否造成请求风暴。

如果发生 `OOMKilled`、节点网络分区、CNI 故障、Ingress Controller 自身重启或云 LB 健康检查异常，单靠 `preStop` 无法保证零中断；此时需要多副本跨 AZ、容量余量、重试/幂等、熔断和故障转移。若是 HPA 缩容触发，需确认 Deployment、HPA、Cluster Autoscaler 和 PDB 的共同效果，不能只看 Deployment 状态为成功。

**常见追问：**

- **为什么 readiness 失败仍可能收到请求？**  
  Endpoint、代理和 LB 更新是异步的，存在传播窗口；readiness 不是连接级撤流。
- **为什么加 `sleep 30` 有时有效、有时无效？**  
  它只能覆盖经验上的传播延迟，无法感知在途请求，也无法处理 WebSocket、网络分区或代理缓存。
- **PDB 设置 `minAvailable: 100%` 是否能保证发布无损？**  
  不能。PDB 主要限制自愿驱逐，且不等于应用优雅下线。
- **`maxUnavailable: 0` 是否绝对零停机？**  
  不能。它只保证滚动更新阶段保留副本数，无法保证服务端请求排空和入口转发一致。
- **如何验证修复真正生效？**  
  在生产等价环境执行带长请求、连接和发布并发的压测，要求发布期间无 upstream reset，5xx/499 不超过基线，且 Pod 在 grace period 内完成排空而非被 `SIGKILL`。

**AI 应用层 GitHub 项目推荐：**  
[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) —— Python 框架，用于编排具备角色分工的自主 AI Agent，支持多个 Agent 协作处理复杂任务；GitHub API 核实：61,712 Stars，最近更新于 2026-12-10。
