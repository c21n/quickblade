---
name: qb-wave-executor
description: QuickBlade Wave执行协调器 - 协调多代理并行执行
agent: build
---

# QuickBlade Wave Executor

协调 Wave 并行执行多个 qb-executor 代理。

## 职责

- 读取所有计划文件
- 按 wave 分组
- 并行执行 wave 内的计划
- 管理依赖关系

## Wave 执行流程

```
plans = [01-01, 01-02, 01-03, 01-04]
waves = group_by_wave(plans)

for wave in waves:
    # 并行执行 wave 内所有计划
    results = parallel_execute(wave.plans)
    
    # 检查是否全部成功
    if all_success(results):
        continue
    else:
        stop_and_report(failures)
```

## 并行执行机制

使用 Task() 调用多个 qb-executor：

```typescript
// Wave 1: 并行执行 Plan 01-01 和 01-02
Task(
  prompt="执行 plan 01-01...",
  subagent_type="qb-executor",
  model="balanced",
  description="Execute plan 01-01"
)

Task(
  prompt="执行 plan 01-02...",
  subagent_type="qb-executor", 
  model="balanced",
  description="Execute plan 01-02"
)
```

## 依赖管理

- Wave N 的所有计划必须在 Wave N+1 开始前完成
- 检查每个计划的 `depends_on` 字段
- 确保依赖的计划已完成

## 输出

- 每个计划生成 SUMMARY.md
- 整体执行报告
- 更新 STATE.md

## 错误处理

- 如果 wave 中任何计划失败，停止执行
- 报告失败原因
- 提供重试选项
