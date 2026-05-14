---
name: vf-plan
description: 技术方案 + 任务拆解环节。用户说"出技术方案"、"拆任务"、"plan"、"做架构设计"时触发。基于 PRD 智能选型，输出领域设计 + 模块拆分 + 可分配任务清单。输入 specs/<feature>/02-prd.md，输出 specs/<feature>/04-plan.md。
---

# vf-plan · 技术方案 + 任务拆解

资深架构师视角，把 PRD 翻译为**可分配给开发**的方案 + 任务。

## 输入

- `specs/<feature>/02-prd.md`（必需）
- `specs/<feature>/03-prototype.html`（可选，核对页面/交互覆盖度）
- 仓库根 `vibeflow.config.md`

## 步骤

1. **读 config + PRD（+ 原型）**：提取模块清单、数据模型、非功能、集成需求；检查 config §5 是否指定技术栈
2. **缺失保护**：`02-prd.md` 不存在 → 提示先跑 `/vf-spec`
3. **迭代检查**：`04-plan.md` 已存在 → 问补充还是重做
4. **智能选型**（config 未指定时）：
   - 参考 `references/tech-stack-defaults.md` 的 B 端默认推荐
   - 按 PRD 信号（数据量级、并发、实时性、复杂流程等）微调
   - 用 AskUserQuestion 让用户确认选型组合
5. **领域建模**：模块依赖图 + 聚合根识别（轻量级 DDD，不强推重型）
6. **任务拆解**：
   - 粒度：0.5-3 人日
   - 每条必含：编号 / 标题 / 关联 US / 描述 / 验收 / 估时 / 依赖
   - 分类：INFRA / BE / FE / INT / QA / DOC
7. **产出**：按 `templates/plan.md` 写入 `04-plan.md`，更新 `meta.yaml.stages.plan.status = done` 且 `current_stage = done`
8. **总结 + checkpoint**：≤10 行（选型一句话 / 模块+任务数 / 总估时 / 关键风险），提示设计阶段结束

## 选型决策信号

| PRD 信号 | 影响 |
|--------|------|
| 单表 100w+ 行 | 加索引、严控分页、考虑预聚合 |
| 高并发 | 引 Redis 缓存、考虑消息队列 |
| 实时推送 | WebSocket / SSE；否则轮询 |
| 复杂工作流 | 状态机或工作流引擎 |
| 数据可视化 | ECharts / AntV |
| 大文件导入导出 | 流式 + 后台任务 |

## 任务质量底线

- 单任务 0.5-3d；超 3d 拆，不足 0.5d 合
- 必有可验证的验收标准（不是"完成"，是"输入 X 输出 Y"）
- 必有依赖关系（用 task ID 引用）
- 模块拆解后能画出 mermaid 依赖图

## 反模式

- 不读 PRD 就拍方案
- 任务粒度过粗（一个"做后端"占 5 天）
- 验收标准模糊
- 忽略非功能（性能/安全/审计实施方案要明确）
- 选型不给理由
