---
description: QB帮助。显示分阶段工作流说明。
---

# QuickBlade 帮助

## 分阶段工作流

```
阶段零（可选）: /blade-discuss 1  → 新开对话
阶段一: /blade-init               → 新开对话
阶段二: /blade-plan 1             → 新开对话
阶段三: /blade-run 1              → 新开对话
查询: /blade-status               → 任意对话
```

## 核心原则

- **阶段零 discuss**：只讨论，不实现
- **阶段一 init**：只规划，不写代码
- **阶段二 plan**：只创建计划，不实现
- **阶段三 run**：执行计划，实现代码

## 命令列表

| 命令 | 阶段 | 完成后操作 |
|-----|------|-----------|
| `/blade-discuss` | 阶段零 | 新开对话 |
| `/blade-init` | 阶段一 | 新开对话 |
| `/blade-plan` | 阶段二 | 新开对话 |
| `/blade-run` | 阶段三 | 新开对话 |
| `/blade-status` | 查询 | 任意对话 |
| `/blade-quick` | 快速 | 单对话完成 |

## 为什么分阶段？

- 避免上下文累积（200k limit）
- 保持高质量输出
- 清晰的工作断点
