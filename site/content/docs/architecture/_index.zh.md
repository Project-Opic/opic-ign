---
title: 架构
linkTitle: 架构
weight: 3
description: 两个运行单元、交付门面、执行内核与数据模型。
---

## 运行单元

| 单元 | 职责 |
|---|---|
| `ignition-center` | Gin 后端：`/api/v1/ign/*` + `/health` + `/metrics`；启动执行迁移、M5 种子与 M6 审批流 |
| `frontend` | React SPA：七大业务屏 + 审批中心 |

## 请求链路

```text
浏览器 ── Traefik(ign.<domain>) ──┬─ /api /health /metrics ── ignition-center
                                  └─ 其余 ────────────────── frontend

上游中心（O-CLC 等）
   └─ POST /api/v1/ign/delivery/*（Bearer 门面令牌）
        └─ 交付门面 → internal/service → 执行任务/回执

执行位（后端容器）
   └─ fork → 逐行 stdout/stderr → 脱敏 → 游标日志
```

## 交付门面契约

交付门面是**刻意的例外**：不使用业务统一信封，而是：

```json
{"return_code": 0, "error_msg": ""}
```

配合 HTTP 状态语义：

| 状态 | 含义 |
|---|---|
| 403 | 治理拒绝（动作不在白名单/权限不足） |
| 400 | 形态与规则违反 |
| 409 | 状态、容量、唯一性冲突 |
| 404 | 引用未命中 |
| 500 | 其他错误 |

请求体**不含命令面与参数数组**，只含动作码与受控字段。这样上游无法把 IGN 当跳板。

## 执行内核

- 执行位就是后端容器自身（LOCAL executor），fork 子进程执行白名单动作；
- stdout/stderr 逐行采集，写入前脱敏（口令、token、私钥）；
- 日志游标单调，支持增量拉取；
- 取消通过请求标记，子进程收到终止信号；
- 平台重启后，在途任务显式判 `LOST`（第四终态），不猜测成功/失败。

## 数据模型

- schema `ign`，8 个 goose 迁移（以仓库为准），业务表覆盖版本、镜像、执行机、证书、
  任务、日志、对账、参数与审批。
- 种子：角色/权限/菜单/账号/参数缺省/LOCAL 执行机/门面服务账号，全部幂等。
- 事件：NATS stream `OPIC_IGN`，主题域 `opic.ign.>`（可选）。

## 代码结构

| 路径 | 内容 |
|---|---|
| `cmd/techbase/` | 后端组合根 |
| `internal/api/` | 业务路由与交付门面路由 |
| `internal/service/` | 版本、执行机、证书、任务、对账、交付 |
| `internal/service/delivery/` | 门面受理/回执/撤销 |
| `migrations/` | 业务迁移与种子 |
| `models/` | 本体模型 YAML |
| `frontend/` | 控制台与审批中心 |
