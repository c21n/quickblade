# QuickBlade ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> 快刀斩乱麻，但刀鞘还在。精简高效的项目管理 Agent 系统。

**QuickBlade** 是一套专为 [OpenCode](https://opencode.ai) 设计的精简项目管理 Agent 系统。在保持核心规划能力的同时，用**轻量检查**替代冗余验证，既省 Token 又防踩坑。

---

## ✨ 核心特性

- ⚡ **轻量检查系统** - Plan 3项自检 + 5项完成标准 + 冲突检测
- 🎯 **精简工作流** - 比完整 GSD 省 20-30% Token
- 🛡️ **风险控制** - Wave 执行后自动冲突扫描
- 📊 **状态追踪** - STATE.md 自动维护项目进度
- 🔄 **阶段回顾** - `/blade-review` 支持迭代优化

---

## 📦 安装

### 快速安装

```bash
# 克隆到 OpenCode 目录
cd ~/.opencode
git clone https://github.com/yourusername/quickblade.git

# 复制命令文件
mkdir -p ~/.config/opencode/commands
cp quickblade/commands/*.md ~/.config/opencode/commands/
```

### 文件结构

```
~/.opencode/
├── skills/quickblade/SKILL.md      # Skill 定义
├── agents/qb-*.md                  # 11 个 Agent
├── quickblade.json                 # 系统配置
└── ...

~/.config/opencode/commands/        # 8 个命令
├── blade-init.md
├── blade-discuss.md
├── blade-plan.md
├── blade-run.md
├── blade-review.md
├── blade-quick.md
└── blade-status.md
```

---

## 🚀 使用方法

### 完整工作流

```bash
# 1. 初始化项目
/blade-init

# 2. 讨论实现方案（可选）
/blade-discuss 1

# 3. 创建执行计划（自动轻量检查）
/blade-plan 1

# 4. 执行计划（自动冲突检测）
/blade-run 1

# 5. 阶段回顾
/blade-review 1
```

### 快速任务

```bash
# 小任务（<30分钟）
/blade-quick "修复登录按钮样式"
```

---

## ⚡ 轻量检查系统

### 1. Plan 阶段：3项自检

```markdown
### ⚡ 轻量检查

- [ ] **依赖闭环**：所有依赖项都在当前阶段或已完成阶段
- [ ] **路径有效**：涉及的文件路径符合项目结构
- [ ] **范围可控**：当前阶段任务量适合 Wave 并行（≤6 个）
```

**Token 成本**: ~500-1k（vs 完整检查 10-30k）

### 2. 完成标准：5项 Checklist

```markdown
### ✅ 完成标准

- [ ] 功能实现符合需求描述
- [ ] 边界情况处理（空值、异常输入）
- [ ] 手动测试通过
- [ ] 无 Console 报错
- [ ] 代码可读懂
```

**Token 成本**: ~200 字（vs 完整 UAT 5-10k）

### 3. Wave 后：冲突检测

- 文件级冲突（语法错误、异常膨胀）
- 交叉引用冲突（多任务改同一文件）
- 导入一致性检查

**Token 成本**: ~1-2k（vs 完整验证 5-10k）

---

## 📊 Token 节省对比

| 项目规模 | 完整 GSD | QuickBlade | 节省 |
|---------|---------|-----------|------|
| 小任务 (<1h) | 15k | 11k | **27%** |
| 中任务 (1-4h) | 50k | 38k | **24%** |
| 大项目 | 200k+ | 165k+ | **18%** |

---

## 📋 指令清单

| 指令 | 功能 | 轻量检查 |
|-----|------|---------|
| `/blade-init` | 初始化新项目 | - |
| `/blade-discuss <N>` | 讨论阶段方案 | - |
| `/blade-plan <N>` | 创建执行计划 | ✅ 3项自检 |
| `/blade-run <N>` | 执行计划 | ✅ 冲突检测 |
| `/blade-quick <desc>` | 快速任务 | ✅ 极简自检 |
| `/blade-review <N>` | 阶段回顾 | - |
| `/blade-status` | 查看进度 | - |

---

## 🔧 配置

创建 `.planning/config.json`：

```json
{
  "mode": "quickblade",
  "depth": "standard",
  "workflow": {
    "research": true,
    "plan_check": "lightweight",
    "conflict_scan": true,
    "verifier": false
  }
}
```

### 模式选择

- **yolo**: 极速模式，所有检查关闭
- **quickblade**: 推荐模式，轻量检查开启
- **interactive**: 保守模式，完整验证

---

## 📁 生成的项目结构

```
your-project/
├── .planning/
│   ├── config.json              # 配置
│   ├── PROJECT.md               # 项目愿景
│   ├── ROADMAP.md               # 路线图
│   ├── STATE.md                 # 状态跟踪
│   ├── REQUIREMENTS.md          # 需求文档
│   ├── research/                # 研究报告
│   └── phases/                  # 阶段执行
│       └── 01-foundation/
│           ├── 01-CONTEXT.md
│           ├── 01-RESEARCH.md
│           ├── 01-01-PLAN.md    # 含完成标准
│           └── 01-01-SUMMARY.md
└── src/...                      # 你的代码
```

---

## 🆚 版本对比

| 维度 | QuickBlade v1.0 | QuickBlade v2.0 |
|------|-----------------|-----------------|
| **理念** | 完全精简 | 精简 + 底线检查 |
| **Plan 检查** | ❌ 无 | ⚡ 3项轻量 |
| **完成标准** | ❌ 无 | ✅ 5项 Checklist |
| **冲突检测** | ❌ 无 | ⚡ 自动扫描 |
| **阶段回顾** | ❌ 无 | ✅ `/blade-review` |
| **Token 节省** | 30-40% | 18-27% |
| **失控风险** | 高 | 中 |

---

## ⚠️ 重要提醒

即使有了轻量检查，你仍需：

1. **在 `/blade-discuss` 多花时间** - 这是主要质量把控点
2. **执行时保持 Interactive 模式** - 每步确认，及时纠偏
3. **执行后对照 5 项完成标准自检** - 手动测试关键功能
4. **熟悉就大胆，陌生就谨慎** - 陌生领域建议用回完整 GSD

---

## 🤝 贡献

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/amazing-feature`
3. 提交更改：`git commit -m 'Add amazing feature'`
4. 推送分支：`git push origin feature/amazing-feature`
5. 创建 Pull Request

---

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- Inspired by [GSD](https://github.com/opencode-ai/gsd) project management system
- Built for [OpenCode](https://opencode.ai) AI coding assistant

---

> **"快刀斩乱麻，但别切到自己。"**
> 
> QuickBlade 是一把带刀鞘的快刀，适合熟悉战场的战士。
