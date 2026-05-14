---
name: vibeflow
description: vibe-flow 主编排器。用户说"开始新需求"、"用 vibeflow"、"走完整流程"、"从需求到方案"时触发。按顺序串联 vf-clarify → vf-spec → vf-prototype → vf-plan 四个 skill，每节点暂停等用户确认。
---

# vibeflow 编排器

把一句模糊需求引导走完 4 阶段：澄清 → PRD → 原型 → 技术方案。

## 启动步骤

1. **读 config**：检查仓库根 `vibeflow.config.md`，不存在则提示用户先复制并填写（也可继续用默认值）
2. **建目录**：`specs/` 不存在则创建
3. **收集入口**（用 AskUserQuestion）：
   - 一句话需求
   - `feature-slug`（kebab-case）
   - 新建 / 续跑（续跑则让用户从 `specs/` 现有目录选一个）
4. **初始化** `specs/<slug>/meta.yaml`：

```yaml
feature: <slug>
title: <需求一句话>
created_at: <YYYY-MM-DD>
current_stage: clarify
stages:
  clarify:   { status: pending, file: 01-clarify.md }
  spec:      { status: pending, file: 02-prd.md }
  prototype: { status: pending, file: 03-prototype.html }
  plan:      { status: pending, file: 04-plan.md }
history: []
```

## 推进循环（4 个阶段）

对每个阶段执行：

1. 把对应 stage 状态置 `in_progress`
2. 调用子 skill，传入 feature 目录路径
3. 子 skill 完成后产物落盘
4. ✋ **Checkpoint**：用 AskUserQuestion 问 `通过 / 修改（描述要改的点）/ 暂停`
5. 通过则置 `done` + 推进 `current_stage`，在 `history` 追加记录

顺序：**clarify → spec → prototype → plan**

## 收尾

全部完成后输出交付清单（4 个产物路径 + 一句话摘要），提示用户可基于 `04-plan.md` 开发或回到任一环节迭代。

## 迭代场景

重跑某环节时：
- 旧产物移到 `specs/<feature>/_history/<stage>-<timestamp>.<ext>`
- 重新运行该 skill
- `meta.yaml.history` 追加 `{ stage, action: rerun, at, reason }`
- 提示用户下游产物是否需联动更新

## 核心原则

- **绝不跳过 checkpoint**——每节点必须等用户明确确认
- **子 skill 自读 config**，编排器只传 feature 路径
- **失败处理**：子 skill 报错则置 `failed` + 记录错误 + 回到 checkpoint 等用户决策
- **简报式沟通**：中文、列表为主、不 dump 内部状态
- 用户也可绕过编排器直接调用任意子 skill（`/vf-spec` 等）
