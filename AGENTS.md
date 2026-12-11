# AGENTS.md — OPIC IGN 工作记忆索引（Agent 开工先读本文件）

> 本文件是工作记忆的**索引层**（第二层）。原始记录见 `docs/sessions/`（编年体，只增不改）。
> 维护规则见站点 [工作记忆规范](https://project-opic.github.io/opic-ign/contribute/session-log/)。

## 项目一句话

OPIC IGN（O-IGN）是交付执行域的能力中心：破坏性动作必须经过动作码白名单，命令面不出域；上游中心通过交付门面单步下发并获取增量日志。

## 必读顺序（新会话开工前）

1. 本文件（索引）
2. 相关 ADR：`site/content/design/adr-00*/`
3. 相关 SPEC/DESIGN：`docs/specs/`
4. 手册：`site/content/docs/`（架构、快速开始、部署、运维、参考）

## 当前状态（2026-12-11 更新）

- ✅ 文档站上线（OINK 主题，GitHub Pages）：https://project-opic.github.io/opic-ign/
- ✅ 浏览器回归 17/17 通过（含卡片点击与全站链接巡检）：`docs/test-reports/2026-12-11-site/report.md`
- ✅ SDD 流程生效：SPEC 模板、active 队列、Session Log、AGENTS.md 索引
- ✅ 8 个 goose 迁移、交付门面、LOCAL 执行机、白名单任务与对账纠偏可用

## 关键取舍速查

| 主题 | 结论 | 出处 |
|---|---|---|
| 交付门面 | flat JSON + 非 200 状态，请求体不含命令面 | ADR-001 |
| 执行安全 | 动作码白名单；argv 映射不入模型、不出域 | ADR-002 |
| 执行位 | 后端容器即执行位；日志逐行脱敏；重启后在途任务判 LOST | ADR-003 |

## 已否决方案（勿重复提议）

- 向上游暴露命令行/参数数组（命令面泄露，无法审计）
- 交付门面套用业务统一信封（上游需要明确 HTTP 状态语义）
- 把动作码→argv 映射写入本体模型（私有实现进入语义层）
- 日志先落盘再脱敏（敏感信息已泄露）
- 平台重启后把在途任务当作成功/失败（状态不可知，必须显式 LOST）

## 下一步方向（按优先级）

1. 更多执行机能力类型与通道证书轮换场景
2. 对账纠偏的自动化修复比例提升
3. 交付门面增量日志的游标与断点续传完善

## 会话索引

| 日期 | 主题 | 记录 |
|---|---|---|
| 2026-12-11 | 文档站上线 + SDD 流程建立 | `docs/sessions/2026-12-11-docs-bootstrap.md` |
| 2026-12-11 | 栏目卡片链接 404 排查与修复（OINK v1.7.0 尾斜杠根路径） | `docs/sessions/2026-12-11-card-links-fix.md` |
