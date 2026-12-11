---
title: 部署指南
linkTitle: 部署指南
weight: 4
description: >-
  构建、部署、迁移与回滚的完整路径。
---

## 构建矩阵

| 产物 | 命令 | 说明 |
|---|---|---|
| 后端二进制 | `make build` | `bin/techbase` |
| 前端产物 | `make frontend-build` | `frontend/dist` |
| 后端镜像 | `make docker-build` | compose 服务 `ign` |
| 前端镜像 | `make frontend-image` | nginx |
| Harbor 镜像 | `make harbor-build/push` | 受控仓库 |
| 生产部署 | `make deploy-prod` | 服务器侧构建 + compose |

## 部署步骤

### 1. 生产 compose

```text
opic-net
  ign         Gin :9680（schema ign）
  frontend    nginx
入口 Traefik  ign.<domain>
```
### 2. 迁移与种子

启动自动执行 8 个 goose 迁移；M5 种子与 M6 审批流幂等导入。
首次启动后核对 LOCAL 执行机、门面服务账号与参数缺省。
### 3. 上游对接

```bash
# O-CLC 侧
IGNITION_BASE_URL=https://ign.<domain>
IGNITION_TOKEN=<facade-token>
```

门面令牌按接口最小授权；撤销/轮换在 IGN 侧操作。
### 4. 执行机接入

1. 在 IGN 注册执行机，获取令牌；
2. 执行机侧配置通道证书；
3. 心跳/能力上报正常后，才可接收任务；
4. 退役前先注销并等待在途任务完成。

## 升级与回滚

- 应用回滚：恢复上一版镜像 tag。
- 迁移回滚：逐笔 `migrate-down`；先备份。
- 门面契约变更：上游需兼容旧版本；不支持时按版本灰度。
- 在途任务：回滚前先取消或等待完成；重启后会被判 `LOST`。

## 注意事项

- 门面接口的 HTTP 状态语义不能随意改；上游依赖它做分支处理。
- 执行位在后端容器内，资源限制与隔离必须配置。
- 动作码白名单变更需要安全评审与回归。
