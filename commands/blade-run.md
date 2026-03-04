---
description: QB阶段三：执行计划。加载计划→Wave并行执行→冲突检测→提交→生成摘要→完成提示
---

## ⚠️ QB阶段三：执行计划

🚫 **禁止**：规划新项目、创建路线图
✅ **只做**：执行已有 PLAN.md，实现代码 + 冲突检测

## 执行步骤

1. **加载计划**
   - 发现所有 {phase}-*-PLAN.md 文件
   - 按 Wave 分组
   - 检查依赖关系

2. **Wave 并行执行**
   调用 qb-wave-executor：
   ```typescript
   Task(
     subagent_type="qb-wave-executor",
     model="bailian-coding-plan/qwen3.5-plus"
   )
   ```
   
   qb-wave-executor 内部：
   ```
   Wave 1: 并行执行 Plan 01-01 + Plan 01-02
     ↓ 等待完成
   Wave 2: 执行 Plan 01-03
     ↓ 等待完成
   Wave 3: 并行执行 Plan 01-04 + Plan 01-05
   ```
   
   每个 Plan 调用 qb-executor：
   ```typescript
   Task(
     subagent_type="qb-executor",
     model="bailian-coding-plan/qwen3-coder-plus"
   )
   ```

3. **每个任务执行**
   - 读取相关文件
   - 实现变更
   - 运行验证
   - Git commit

4. **⚡ 冲突检测（Wave 执行后自动执行）**
   
   不调用完整 Verifier，自动化扫描：
   
   ```
   === ⚡ QuickBlade 冲突检测 ===
   
   扫描 1/3: 文件级冲突...
      - 检查语法错误
      - 检查文件异常膨胀（>200%）
   
   扫描 2/3: 交叉引用冲突...
      - 检查多任务修改同一文件
      - 检查函数/变量重复定义
   
   扫描 3/3: 导入一致性...
      - 检查导出变更后导入未更新
      - 检查循环依赖
   ```
   
   **检测结果处理**：
   - ✅ 无问题 → 继续生成摘要
   - ⚠️ 发现问题 → 显示问题列表，提供选项：
     ```
     ⚠️ 检测到潜在问题：
     - 文件 A 和文件 B 都修改了 utils.ts
     - 文件 C 有语法错误
     
     请选择：
     1. 自动修复（尝试合并冲突）
     2. 手动检查（进入 Interactive 模式）
     3. 回滚重试（回到 plan 阶段）
     ```

5. **生成摘要**
   - {phase}-01-SUMMARY.md
   - {phase}-02-SUMMARY.md
   - ...
   - 更新 STATE.md

6. **口头确认完成**
   提示用户对照 PLAN.md 中的完成标准检查：
   ```
   请对照以下 Checklist 确认完成：
   
   ### ✅ 完成标准
   - [ ] 功能实现符合需求描述
   - [ ] 边界情况处理（空值、异常输入）
   - [ ] 手动测试通过（运行/刷新验证）
   - [ ] 无 Console 报错
   - [ ] 代码可读懂（命名合理，无死代码）
   
   全部确认后，阶段完成。
   ```

7. **显示完成**

## 参数

- `phase`：阶段编号（如：1, 2, 3）

## Wave 并行说明

```
Wave 1: Plan 01-01 + Plan 01-02  → 并行执行（2个qb-executor）
  ↓ 等待全部完成
Wave 2: Plan 01-03               → 执行
  ↓ 等待完成
Wave 3: Plan 01-04 + Plan 01-05  → 并行执行
```

每个 qb-executor 有独立 200k 上下文。

## 完成提示

完成后必须显示：
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✅ QB阶段三完成：执行计划
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

阶段：{phase}

执行结果：
✓ Plan 01-01 → 完成 (commit: a1b2c3d)
✓ Plan 01-02 → 完成 (commit: b2c3d4e)
✓ Plan 01-03 → 完成 (commit: c3d4e5f)

⚡ 冲突检测：通过 ✅
   - 文件级冲突：无
   - 交叉引用冲突：无
   - 导入一致性：通过

Git提交：
- a1b2c3d: feat(01-01): [任务描述]
- b2c3d4e: feat(01-02): [任务描述]
- c3d4e5f: feat(01-03): [任务描述]

✅ 请对照 PLAN.md 中的"完成标准"手动检查

🔴 请新开对话继续下一步：
  /blade-review 1   # 阶段回顾
  /blade-plan 2     # 规划下一阶段
  或 /blade-status  # 查看状态
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**绝不自动继续下一阶段！**
