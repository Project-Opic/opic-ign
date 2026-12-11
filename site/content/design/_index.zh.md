---
title: 设计
linkTitle: 设计
weight: 20
description: >-
  架构决策记录（ADR）：关键取舍、边界与被否决方案。
---

架构决策记录（Architecture Decision Record）记录"为什么这样做"，与代码同等重要。

{{< cards >}}
{{< card link="/design/adr-001/" title="ADR-001">}}门面不套业务信封，用状态码表达治理/形态/冲突。{{< /card >}}
{{< card link="/design/adr-002/" title="ADR-002">}}上游只传动作码与受控参数，命令映射是 IGN 私有实现。{{< /card >}}
{{< card link="/design/adr-003/" title="ADR-003">}}执行位在后端容器内，日志先脱敏，重启后在途任务显式 LOST。{{< /card >}}
{{< /cards >}}
