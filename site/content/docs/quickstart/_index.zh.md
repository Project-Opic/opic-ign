---
title: 快速开始
linkTitle: 快速开始
weight: 2
description: >-
  环境准备、本地启动、种子与冒烟路径。
---

## 前置条件

| 工具 / 资源 | 版本 | 用途 |
|---|---|---|
| Go | ≥ 1.27 | 后端 |
| Node.js | ≥ 20 | 前端 |
| PostgreSQL | 16+ | schema `ign` |
| Docker + Compose | 最近版 | 本地依赖栈 |
| Temporal | 可选 | 审批流 |

## 首次启动

### 1. 克隆与依赖

```bash
git clone https://github.com/Project-Opic/opic-ign.git
cd opic-ign
go mod download
(cd frontend && npm install)
cp configs/config.yml configs/config.local.yml
```
### 2. 本地启动

```bash
make dev            # 后端 :9680，自动迁移 + M5/M6 种子
cd frontend && npm run dev   # :5173
```

种子会创建 LOCAL 执行机与门面服务账号。
### 3. 配置门面令牌

```bash
# .env / config.local.yml
IGN_FACADE_TOKEN=<仅门面接口所需权限的令牌>
```

上游中心使用该令牌调用 `/api/v1/ign/delivery/*`。
### 4. 冒烟

```bash
go run ./cmd/smoke   # 如仓库提供
```

或按 UI：登记版本 → 预推镜像 → 注册执行机 → 绑定证书 → 提交任务 → 查看日志 → 对账。

## 验证

- `curl -fsS http://localhost:9680/health/live`
- `curl -fsS http://localhost:9680/health/ready`
- `curl -fsS http://localhost:9680/metrics | head`
- `用门面令牌调用一次只读/受理接口`

## 注意

- 交付门面与业务接口的令牌权限分离；门面令牌不能调用业务管理接口。
- 生产执行机必须走通道证书绑定；不要在本地关闭 TLS 校验。
- 日志脱敏规则变更需要回归，避免误伤或漏脱敏。
