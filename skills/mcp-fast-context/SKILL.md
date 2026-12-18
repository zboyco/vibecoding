---
name: mcp-fast-context
description: 使用 fast_context_search 定位未知实现、业务流程和跨模块调用链。已知路径、精确文本匹配或仅限本地检索的任务跳过此技能。
---

# 语义代码检索

## 选择检索方式

- 需要从行为推断实现位置或跨模块追踪调用链时，优先使用 `fast_context_search`。
- 已知路径直接读取。只需定位名称、配置项或字符串时，使用 `rg`。例如，查找 `ClaimTask` 出现的位置用 `rg`，追踪任务从领取到失败重试的完整流程用语义检索。
- 工具会将检索上下文发送给远程模型。涉及凭据、密钥或禁止外发的代码时，仅使用本地检索。`include_code_snippets: false` 只控制返回内容。

## 缩小检索范围

- `project_path` 使用目标项目根目录的绝对路径。大型仓库用 `exclude_paths` 排除 `.git`、`node_modules`、构建产物等无关目录。
- `query` 优先用英文描述行为和流程，保留代码标识符与必要的中文业务术语。例如 `Trace how a worker claims a task and schedules a retry after failure. ClaimTask 任务重试`。
- 默认使用 `include_code_snippets: false`，先获取候选路径、行号和关键词，再读取原文件。仅在需要返回代码片段时开启。
- 简单定位可用 `max_results` 3–8、`max_turns` 1–2。跨模块追踪可用 10–20 个结果、3–5 轮。`tree_depth` 通常保留默认值，大仓库可降至 1–2。

## 核验与回退

- 对照原文件确认实现和调用关系，用返回的关键词做精确检索。结果不足时优先用 `rg`、文件读取或项目命令补充。只有出现新的检索线索时才调整查询重试。
- 遇到认证失败、凭据缺失或服务不可用时，直接改用本地检索。不要自动提取其他应用的凭据或读取其认证数据库。
