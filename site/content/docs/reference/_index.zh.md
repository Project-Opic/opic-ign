---
title: 参考手册
linkTitle: 参考手册
weight: 6
description: >-
  API、配置、命令与错误码速查。
---

## API 概览

业务接口前缀 `/api/v1/ign/*`，使用统一信封；交付门面 `/api/v1/ign/delivery/*` 使用
flat `{return_code, error_msg}` + HTTP 状态。

| 分组 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| 版本目录 | `/api/v1/ign/releases` | JWT + 权限码 | 登记/修改/下载/归档/软删/列表 |
| 镜像预推 | `/api/v1/ign/images` | JWT + 权限码 | 预推/覆写/续推/明细 |
| 执行机 | `/api/v1/ign/executors` | JWT + 权限码 | 注册/重签/注销/能力/列表 |
| 通道证书 | `/api/v1/ign/certs` | JWT + 权限码 | 绑定/续期/降级/清单 |
| 任务 | `/api/v1/ign/tasks` | JWT + 权限码 | 提交/取消/台账/详情/日志 |
| 对账 | `/api/v1/ign/reconcile` | JWT + 权限码 | 统计/参数/纠偏台账 |
| 审批 | `/api/v1/ign/approvals` | JWT + 权限码 | 强制注销单级审批 |
| 门面 | `/api/v1/ign/delivery/*` | Bearer 门面令牌 | 受理/回执/撤销 |
| 健康 | `/health/live|ready` | 公开 | 探针 |

## 配置项

| 键 | 默认值 | 说明 |
|---|---|---|
| `CENTER_CODE` | `ign` | 中心标识 |
| `PG_HOST / PG_PORT` | `127.0.0.1 / 5433` | PostgreSQL |
| `DB_NAME / DB_SCHEMA` | `opicdb / ign` | 数据库与 schema |
| `IGN_FACADE_TOKEN` | `—` | 门面 Bearer 令牌 |
| `AUTH_MODE` | `local` | local / oidc |
| `JWT_SECRET` | `（生成）` | 必须覆盖默认值 |
| `EVENTBUS_DRIVER` | `local` | local / nats |
| `WORKFLOW_DRIVER` | `local` | local / temporal |
| `EXECUTOR_MODE` | `local` | local（后端容器即执行位） |

## 常用命令

| 命令 | 说明 |
|---|---|
| `make dev` | 本地后端 |
| `make dev-frontend` | 本地前端 |
| `make build` | 编译后端 |
| `make test` | 单元测试 |
| `make migrate-up/status/down` | 迁移 |
| `make compose-up/down` | 本地栈 |
| `go run ./cmd/smoke` | 冒烟（如提供） |

## 错误码

| 码 | 含义 | 处置 |
|---|---|---|
| `return_code 0` | 成功 | — |
| `403` | 治理拒绝 | 检查动作码白名单与令牌权限 |
| `400` | 形态/规则违反 | 按契约修正字段 |
| `409` | 状态/容量/唯一冲突 | 查询后重试或调整目标 |
| `404` | 引用未命中 | 检查版本/执行机/证书是否存在 |
| `500` | 其他错误 | 查看服务日志 |

## 目录结构

```text
cmd/techbase/          后端组合根
cmd/smoke/             冒烟入口
internal/api/          业务 + 门面路由
internal/service/      版本/执行机/证书/任务/对账
internal/service/delivery/  门面受理/回执/撤销
migrations/            8 个 goose 迁移
models/                本体模型
frontend/              React 控制台 + 审批中心
docs/                  深度文档与验收报告
site/                  OINK 文档站
```
