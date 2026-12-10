---
name: z-finish
description: 归档已完成的 Zyes 计划。用户输入 /z-finish、明确要求归档，或同意 z-implement 的归档询问时使用。
---

# 归档已完成的计划

用户输入 `/z-finish`、明确要求归档，或明确同意归档询问，即确认任务完成并授权归档。目标明确后直接归档。

以 agent 启动时工作目录所属的仓库为锚点。从仓库根目录 `AGENTS.md` 的 `<!-- zyes:start -->` 块解析 `<ZYES_PROJECT_ROOT>`：相对 `Root` 按仓库根目录解析，`<ZYES_HOME>` 从全局 `<!-- zyes-global:start -->` 块替换。

1. 定位并读取 `plans/active/` 下的 `PLAN.md`。优先按用户指定的标题或路径定位，未指定时沿用当前会话的计划，两者都没有时使用唯一的活跃计划。无法确定目标时，请用户指定；目标已归档时，返回现有路径。
2. 确认目标目录尚不存在后，用 `date +%F`（PowerShell：`Get-Date -Format yyyy-MM-dd`）获取当前日期，沿用计划的语言和格式，在进度日志中追加一行，记录用户确认完成。将 `status` 改为 `done`，原样保留勾选状态和验证记录。
3. 将整个计划目录移入 `plans/done/`，保留附件及相对链接。成功后返回归档后的 `PLAN.md` 绝对路径；移动失败时撤回本次对计划的修改并说明原因。
