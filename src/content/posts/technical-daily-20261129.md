---
title: "技术深潜｜2026年11月29日"
date: "2026-11-29"
description: "围绕Linux / DevOps / Kubernetes的生产级技术推演、排障思路与 AI 应用项目推荐。"
tags: ["Linux / DevOps / Kubernetes", "Java", "系统设计", "AI 工程"]
categories: ["每日技术推送"]
---

【高级面试题｜2026-11-29】
【今日方向】：Linux / DevOps / Kubernetes

### 场景 + 问题

你负责一个运行在 Kubernetes 上的支付 API，20k RPS、跨 3 个可用区，要求发布期间零中断。Deployment 配置了 `maxUnavailable: 0、maxSurge: 25%`，Service 前有云负载均衡，接口包含 HTTP/2 与 gRPC 长连接。

某次发布后出现：

- 新 Pod 的容器、进程和基础 Readiness Probe 均显示正常；
- 发布过程中 502、连接重置和 p99 延迟明显升高；
- 旧 Pod 被删除后，仍有少量请求进入已收到 SIGTERM 的进程；
- 回滚后故障消失；
- 应用日志显示“正在优雅退出”，但部分请求未完成；
- 不能简单地暂停发布，也不能通过扩大副本数永久规避。

**请你设计完整的定位与修复方案，并说明 Kubernetes Pod 终止、Readiness、EndpointSlice、kube-proxy、云 LB 连接复用之间的时序关系。**

### 一句话结论

这不是“Pod 显示 Ready 就一定可接流量”的问题，而是发布期间流量摘除、连接排空和进程退出没有形成可靠的时序闭环，必须同时修复就绪探针、终止流程、连接排空和发布策略。

### 核心原理

Pod 终止通常经历：

1. Pod 进入 `Terminating`，控制面开始从 EndpointSlice 中移除端点；
2. kube-proxy/云 LB 异步感知端点变化，存在传播延迟；
3. 执行 `preStop`，随后向主进程发送 SIGTERM；
4. 应用停止接收新请求，并等待已有请求完成；
5. 超过 `terminationGracePeriodSeconds` 后发送 SIGKILL。

关键问题是：**从 EndpointSlice 移除到所有转发层停止选用该 Pod，并非瞬时完成**。云 LB 还可能复用已有 TCP/HTTP2 连接，因此“端点已删除”不等于“请求立即归零”。

Readiness 只表示“当前可以接收新流量”，不负责已有连接排空，也不天然覆盖数据库、下游 RPC、配置热加载等依赖状态。进程收到 SIGTERM 后如果立刻退出，长连接请求就会被重置。

### 关键实现

应用应在收到 SIGTERM 后先进入 draining 状态：

```java
volatile boolean draining = false;

@PreDestroy
public void shutdown() {
    draining = true;              // readiness 立即失败
    grpcServer.shutdown();        // 拒绝新 RPC
    httpServer.stopAccepting();   // 不再接受新连接
    grpcServer.awaitTermination(25, TimeUnit.SECONDS);
}
```

Readiness 必须反映 draining 状态，而不是只检查端口：

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 2
  failureThreshold: 1

lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10"]

terminationGracePeriodSeconds: 40
```

发布策略还要限制并发替换，避免新旧版本同时造成容量抖动：

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 25%
minReadySeconds: 15
progressDeadlineSeconds: 600
```

`preStop` 的 sleep 只是给 EndpointSlice、kube-proxy 和 LB 留传播时间，不能替代应用自身的优雅退出。应保证：

`传播等待时间 + 请求排空时间 + 安全余量 < terminationGracePeriodSeconds`

同时配置 PDB 保护节点维护和驱逐，但要注意：PDB 约束的是自愿中断，不等于发布过程中的流量排空机制。

### 工程取舍与故障边界

- `preStop` 过短：仍可能有新请求打到 terminating Pod。
- `preStop` 过长：发布速度下降，节点排空可能被 `terminationGracePeriodSeconds` 卡住。
- Grace Period 过短：长请求被 SIGKILL，表现为 502、RST、gRPC `UNAVAILABLE`。
- Grace Period 过长：异常进程长期占用资源，影响扩容和故障恢复。
- 只增加副本：只能降低概率，不能修复错误的连接排空时序。
- 只依赖 Readiness：无法处理云 LB 已建立连接的继续复用。
- `maxUnavailable: 0`：需要集群有足够余量，否则新 Pod 可能因资源不足无法调度。
- PDB 过严：可能阻塞节点维护；过松：无法保护最低可用容量。
- HTTP/2、gRPC 长连接：必须在应用层发送 GOAWAY 或执行等价的连接排空，否则连接可能持续复用旧 Pod。

### 监控与排障顺序

1. 查看发布与终止时间线：

```bash
kubectl describe deploy pay-api
kubectl get pods -l app=pay-api -o wide
kubectl get events --sort-by=.lastTimestamp
kubectl get endpointslice -l kubernetes.io/service-name=pay-api -o yaml
```

2. 对齐指标时间戳：

- Deployment available/updated replicas；
- Pod Ready 状态变化；
- 5xx、RST、gRPC `UNAVAILABLE`、请求 p99；
- EndpointSlice 端点增删延迟；
- 云 LB 后端摘除与连接排空指标；
- kube-proxy sync latency、规则更新失败；
- 节点 CPU、conntrack 使用率、丢包和 SYN backlog。

3. 用请求 ID、Pod IP、节点和连接四元组关联日志；必要时在节点抓包，确认请求是否仍被转发到 terminating Pod。

4. 若只有单节点异常，重点查 kube-proxy、CNI、conntrack、节点丢包；若所有节点随发布同步异常，重点查应用退出、探针和 LB；若只有长连接异常，优先查 HTTP/2/gRPC drain。

### 常见追问

- 为什么 `kubectl delete pod` 后仍可能收到请求？
- `preStop` 与 SIGTERM 谁先执行？
- PDB 能否保证发布零中断？
- `maxSurge`、`maxUnavailable` 如何按容量计算？
- 如何验证修复确实覆盖了 EndpointSlice 和云 LB 的传播延迟？
- 如果应用启动慢，如何用 `startupProbe` 避免错误重启？
- 如果必须强制终止，如何通过超时、重试和幂等设计降低重复支付风险？

### AI 应用层 GitHub 项目

推荐：**crewAIInc/crewAI**  
简介：用于编排角色扮演型、自主 AI Agent 的框架，支持多个 Agent 协作完成复杂任务。  
语言：Python；Stars：61,339  
https://github.com/crewAIInc/crewAI
