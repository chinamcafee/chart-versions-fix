# AGENTS.md — chart-versions-fix（存档，不参与研发）

> 本文件是本仓库的 AI 入口。**这是一个存档仓库，默认不要改动。**

## 1. 定位

- 2023-12-14 冻结的一次性修数据工具，用于修复历史 chart 版本数据。
- 基线 `3384cc5`（2023-12-14，上游 `main`）；`origin` = `github.com/chinamcafee/chart-versions-fix`。
- 项目群口径：11 个仓库 / **10 个研发对象** / **1 个存档**——本仓库就是那个"1"。

## 与 RexynOpsProjects 的关系

本项目不是独立的 Devtron 发行版，而是 **RexynOps 的执行层**。`DevtronProjects` 下所有仓库 fork 自上游 Devtron 并做深度二次开发，目的只有一个：把 Devtron 的应用交付与 K8s 集群资源能力，接进 `RexynOpsProjects` 这个"AI 全自主的公有云运维 Agent"。

```text
RexynDesktop（运维工作台 / HITL）
RexynControlPlane（编排 / 策略 / 审批 / 跨云 Provider）
        │  REST API / Webhook / GitOps
Devtron fork（k3s/k8s 应用交付控制平面）   ← 本项目
        │  Argo CD / Helm / K8s API
目标 k3s / k8s 集群
```

- **上游**：保持与 Devtron 官方仓库可同步；定制只落 `rexyn-dev`，不向上游提 PR。
- **下游**：RexynOps 通过 Devtron API（`/orchestrator/...`）、Webhook 与 GitOps 仓库获取事实、触发部署/回滚；RexynDesktop 可将 Devtron Dashboard 作为受管 Web 控制台打开（内置浏览器 / Browser Use），RexynControlPlane 则直接调用 API。
- **分工**：AI 推理、策略与审批、跨云采购、证据与审计在 RexynOps 侧；本项目只做**确定性执行与事实回传**，不内置 RexynOps 的模型与策略，也不替代 Argo CD。
- **契约**：跨边界以 Devtron HTTP API 与 `contracts/error-codes.yaml`（`businessCode`/`params`）为准；RexynOps 不直连 Devtron 数据库。
- **文档**：本仓库的定制与部署细节写在 `RexynDevtron-Develop-Book`；RexynOps 侧的系统设计写在 `RexynOpsProjects/docs/RexynOps-DevDocs`。

**本仓库的角色**：存档工具，不参与 RexynOps 运行时链路，仅在历史数据修复时使用。

## 2. 明确不做的事

- 不定制、不同步上游、不构建镜像、不纳入验证矩阵。
- 不改 `Dockerfile.local`（即使存在也不使用）。
- 不把新功能加到这里。

## 3. 什么时候才会用到

只有在"恢复 2023 年前的老库"这类历史数据修复场景才使用；使用前先确认目标数据版本与工具行为匹配。

## 4. 文档

见 Develop 书 `repo-chart-versions-fix`（仅作历史说明）。
