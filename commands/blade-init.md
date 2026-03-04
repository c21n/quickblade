---
description: QB阶段一：项目初始化。检查环境→提问→研究→生成文档→完成提示
---

## ⚠️ QB阶段一：项目初始化

🚫 **禁止**：实现代码、创建代码文件、执行命令
✅ **只做**：提问、生成规划文档（非代码）

## 执行步骤

1. **环境检查**
   - 检查当前目录可写
   - 检查 git 状态（建议初始化）
   - 检查是否存在 .planning/ 目录

2. **深度提问（4个问题）**
   - 你要做什么项目？（一句话描述）
   - 核心功能是什么？（2-3个）
   - 有什么技术偏好？（框架、语言等）
   - 预计需要几个阶段？（建议3-5）

3. **可选：并行研究**
   如果用户需要，启动4个研究者代理：
   ```typescript
   Task(subagent_type="qb-researcher-stack")
   Task(subagent_type="qb-researcher-features")
   Task(subagent_type="qb-researcher-architecture")
   Task(subagent_type="qb-researcher-pitfalls")
   ```
   然后调用 qb-synthesizer 汇总。

4. **创建路线图**
   调用 qb-roadmapper 创建 ROADMAP.md

5. **生成规划文件**（非代码！）
   - PROJECT.md（项目概述）
   - ROADMAP.md（阶段规划）
   - STATE.md（状态跟踪）
   - REQUIREMENTS.md（需求文档）
   - .planning/config.json（QB配置）

6. **显示完成**

## 完成提示

完成后必须显示：
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✅ QB阶段一完成：项目初始化
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

已生成规划文件（非代码）：
✓ PROJECT.md
✓ ROADMAP.md
✓ STATE.md
✓ REQUIREMENTS.md
✓ .planning/config.json

🚫 注意：本阶段只完成规划，未实现任何代码

🔴 请新开对话继续：/blade-plan 1

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**绝不自动继续！绝不写代码！**
