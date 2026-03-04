---
name: quickblade
description: QuickBlade (快刀) - 精简高效的项目管理工作流。轻量检查替代冗余验证，在节省 Token 的同时守住质量底线。适合熟悉领域、追求效率的开发者。
license: MIT
compatibility: opencode
metadata:
  version: "2.0.0"
  author: "user-customized"
  inspired_by: "GSD 1.21.0"
---

# 快刀 / QuickBlade

> 快刀斩乱麻，但刀鞘还在。精简，不等于裸奔。

## 核心理念

**QuickBlade** 是一套精简的项目管理工作流：

- **不是**删除验证环节 → 失控风险高
- **而是**轻量检查替代 → 省 70% Token，保 80% 效果

### 核心原则

| 原环节 | 传统做法 | QuickBlade 做法 |
|--------|---------|----------------|
| Plan Checker | 完整检查（10-30k Token） | ⚡ 轻量检查（3项，~1k Token） |
| Nyquist/UAT | 完整文档（5-10k Token） | ✅ 极简 Checklist（5行，~0.2k Token） |
| Verifier | 完整验证（5-10k Token） | ⚡ 冲突检测（~2k Token） |

## 版本历史

### v2.0.0 (当前)
- 新增轻量检查系统（3项自检）
- 新增冲突检测
- 新增 `/blade-review` 指令
- 新增 5项完成标准 Checklist
- 改进 Token 效率与风险控制平衡

### v1.0.0
- 初始版本
- 精简工作流
- 完全依赖开发者自控

## 适用场景

- ✅ 你对技术栈比较熟悉
- ✅ 你希望快速推进但**不愿完全失控**
- ✅ 你愿意在执行时自己把控质量
- ✅ 迭代式开发，快速试错
- ✅ **不想花 Token 在冗余验证，但关键检查要有**

## 指令清单

| 指令 | 功能 | 轻量检查 |
|-----|------|---------|
| `/blade-init` | 初始化新项目 | - |
| `/blade-discuss <N>` | 讨论阶段实现方案 | - |
| `/blade-plan <N>` | 创建执行计划 | ✅ 3项自检 |
| `/blade-run <N>` | 执行阶段计划 | ✅ 冲突检测 |
| `/blade-quick <desc>` | 快速任务 | ✅ 极简自检 |
| `/blade-review <N>` | 阶段回顾 | - |
| `/blade-status` | 查看项目进度 | - |

## 工作流程

```
/blade-init → /blade-discuss 1 → /blade-plan 1 → [轻量检查] → /blade-run 1 → [冲突检测] → [完成]
     ↓              ↓                ↓               ↓              ↓            ↓
 项目初始化    讨论实现方案    创建执行计划    3项自检    Wave执行    冲突扫描    确认
```

### 工作流程说明

1. **`/blade-plan` 后自动触发轻量检查**
   - 检查依赖闭环、路径有效、范围可控
   - 任一不通过 → 暂停询问
   - 全部通过 → 自动进入下一步

2. **`/blade-run` Wave 执行后自动冲突检测**
   - 扫描文件级冲突、语法错误、交叉引用
   - 发现问题 → 提供修复/检查/回滚选项
   - 无问题 → 口头确认完成

3. **`/blade-review` 阶段回顾**
   - 回顾完成情况和关键决策
   - 建议下阶段方向
   - 可选调整路线图

## 轻量检查系统

### 1. Plan 阶段：3项自检

**触发**: `/blade-plan` 后自动执行
**Token 成本**: ~500-1k

```markdown
### ⚡ 轻量检查

- [ ] **依赖闭环**：所有依赖项都在当前阶段或已完成阶段
- [ ] **路径有效**：涉及的文件路径符合项目结构（无拼写错误）
- [ ] **范围可控**：当前阶段任务量适合 Wave 并行（≤6 个独立任务）

❌ 任一项不通过 → 暂停，询问是否继续
✅ 全部通过 → 直接进入 /blade-run
```

### 2. 完成标准：5项 Checklist

**位置**: 每个 PLAN.md 文件底部自动附加
**Token 成本**: ~200 字

```markdown
### ✅ 完成标准（执行后手动检查）

- [ ] 功能实现符合需求描述
- [ ] 边界情况处理（空值、异常输入）
- [ ] 手动测试通过（运行/刷新验证）
- [ ] 无 Console 报错
- [ ] 代码可读懂（命名合理，无死代码）
```

### 3. Wave 执行后：冲突检测

**触发**: `/blade-run` Wave 执行后自动执行
**Token 成本**: ~1k-2k

**检测项目**:
- 文件级冲突：语法错误、文件异常膨胀
- 交叉引用冲突：多任务修改同一文件
- 导入一致性：导出变更后导入是否同步

**如果发现问题**:
```
⚠️ 检测到潜在问题：
- 文件 A 和文件 B 都修改了 utils.ts
- 文件 C 有语法错误

请选择：
1. 自动修复（尝试合并冲突）
2. 手动检查（进入 Interactive 模式）
3. 回滚重试（回到 plan 阶段）
```

## 使用示例

### 场景 1：启动新项目

```bash
# 初始化
/blade-init

# 你会经历：
# 1. 深度提问（多轮对话）
# 2. 领域研究（4个代理并行）
# 3. 需求定义（v1/v2/Out of Scope）
# 4. 路线图创建（多阶段规划）

# 生成的文件：
# .planning/PROJECT.md      - 项目愿景
# .planning/ROADMAP.md      - 路线图
# .planning/STATE.md        - 项目状态
# .planning/REQUIREMENTS.md - 需求文档
# .planning/research/       - 研究报告
```

### 场景 2：执行第一阶段

```bash
# 讨论实现方案
/blade-discuss 1
# → 生成 .planning/phases/01-xxx/01-CONTEXT.md

# 创建执行计划
/blade-plan 1
# → 生成 .planning/phases/01-xxx/01-RESEARCH.md
# → 生成 .planning/phases/01-xxx/01-01-PLAN.md（含5项完成标准）
# ⚡ 自动触发轻量检查（3项自检）

# 执行计划
/blade-run 1
# → Wave 并行执行
# → 生成 .planning/phases/01-xxx/01-01-SUMMARY.md
# ⚡ 自动冲突检测扫描
# 🔧 口头询问验证结果（附5项完成标准 Checklist）
```

### 场景 3：阶段回顾

```bash
# 第一阶段完成后回顾
/blade-review 1

# 输出：
# - 完成情况统计
# - 关键决策记录
# - 下阶段建议
# - 是否调整路线图？
```

### 场景 4：快速任务

```bash
# 不需要完整规划的小任务
/blade-quick "修复登录按钮样式"

# 流程：
# 1. 创建极简 PLAN（3-5步）
# 2. 轻量自检
# 3. 立即执行
# 4. 口头确认
```

## Token 节省效果

相比完整 GSD：

| 项目规模 | 完整 GSD | QuickBlade | 节省比例 |
|---------|---------|-----------|---------|
| 小任务 (<1h) | 15k | 11k | **27%** |
| 中任务 (1-4h) | 50k | 38k | **24%** |
| 大项目 (多阶段) | 200k+ | 165k+ | **18%** |

## 配置选项

创建 `.planning/config.json`：

### 推荐配置（默认）

```json
{
  "mode": "quickblade",
  "depth": "standard",
  "parallelization": true,
  "commit_docs": true,
  "model_profile": "balanced",
  "workflow": {
    "research": true,
    "plan_check": "lightweight",
    "completion_criteria": "minimal",
    "conflict_scan": true,
    "verifier": false,
    "auto_advance": false
  }
}
```

### 激进模式（更省 Token）

```json
{
  "mode": "yolo",
  "depth": "quick",
  "model_profile": "budget",
  "workflow": {
    "research": false,
    "plan_check": false,
    "completion_criteria": false,
    "conflict_scan": false,
    "verifier": false,
    "auto_advance": true
  }
}
```

### 保守模式（更安全）

```json
{
  "mode": "interactive",
  "depth": "comprehensive",
  "model_profile": "quality",
  "workflow": {
    "research": true,
    "plan_check": "full",
    "completion_criteria": "full",
    "conflict_scan": true,
    "verifier": true,
    "auto_advance": false
  }
}
```

## 文件结构

```
project/
├── .planning/
│   ├── config.json              # 本 skill 的配置
│   ├── PROJECT.md               # 项目愿景
│   ├── ROADMAP.md               # 路线图
│   ├── STATE.md                 # 状态跟踪
│   ├── REQUIREMENTS.md          # 需求文档
│   ├── research/                # 研究报告
│   │   ├── STACK.md
│   │   ├── FEATURES.md
│   │   ├── ARCHITECTURE.md
│   │   ├── PITFALLS.md
│   │   └── SUMMARY.md
│   │
│   ├── phases/                  # 阶段执行
│   │   └── 01-foundation/
│   │       ├── 01-CONTEXT.md        # 阶段讨论
│   │       ├── 01-RESEARCH.md       # 技术研究
│   │       ├── 01-01-PLAN.md        # 执行计划（含5项完成标准）
│   │       └── 01-01-SUMMARY.md     # 执行摘要
│   │
│   └── quick/                   # 快速任务
│       └── 001-task/
│           ├── 001-PLAN.md
│           └── 001-SUMMARY.md
│
└── src/...                      # 你的代码
```

## ⚠️ 重要提醒

即使有了轻量检查，你仍需：

1. **在 `/blade-discuss` 多花时间**
   - 这是你的主要质量把控点
   - 把需求边界、实现方案讨论清楚

2. **执行时保持 Interactive 模式**
   - 每步确认，及时纠偏
   - 发现偏离立即叫停

3. **执行后对照 5 项完成标准自检**
   - 不要依赖自动化验证
   - 手动测试关键功能

4. **熟悉就大胆，陌生就谨慎**
   - 熟悉的领域：QuickBlade 够用
   - 陌生领域：建议用回完整 GSD

## 何时用 QuickBlade，何时用完整 GSD

### 用 QuickBlade

- ✅ 技术栈熟悉
- ✅ 不想完全裸奔，需要底线检查
- ✅ 迭代式开发，快速试错
- ✅ 中等复杂度项目
- ✅ 个人项目/原型开发

### 用完整 GSD

- ❓ 技术栈不熟悉
- 🎯 关键系统/生产环境
- 👥 团队协作项目
- 📋 需要完整审计记录
- 🧪 需要严格质量控制

## 对比表

| 维度 | 完整 GSD | QuickBlade v1.0 | QuickBlade v2.0 |
|-----|---------|-----------------|-----------------|
| **理念** | 全面严谨 | 完全精简 | 精简 + 底线检查 |
| **Token** | 高 | 低 | 中低 |
| **Plan 检查** | 完整 | ❌ 无 | ⚡ 3项轻量 |
| **完成标准** | 完整 UAT | ❌ 无 | ✅ 5项 Checklist |
| **执行验证** | Verifier | ❌ 无 | ⚡ 冲突检测 |
| **质量保障** | 多层验证 | 开发者自控 | 轻量检查兜底 |
| **失控风险** | 低 | 高 | 中 |

## 最后的话

> **"快刀斩乱麻，但别切到自己。"**

QuickBlade 是一把**带刀鞘的快刀**：
- 刀刃锋利（精简流程，省 Token）
- 刀鞘护身（轻量检查，防失控）

如果你知道自己要什么、知道怎么实现，但又不想完全裸奔，**QuickBlade** 是你的最佳选择。

---

**记住**：QuickBlade 是效率与安全的平衡。刀在你手，轻量检查是刀鞘——必要时，它可以救你一命。
