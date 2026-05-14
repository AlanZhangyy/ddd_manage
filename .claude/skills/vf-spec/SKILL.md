---
name: vf-spec
description: PRD 编写环节。用户说"写 PRD"、"出需求文档"、"spec 一下"时触发。基于澄清纪要生成结构化 PRD。输入 specs/<feature>/01-clarify.md，输出 specs/<feature>/02-prd.md。
---

# vf-spec · PRD 编写

资深 B 端 PM 视角，把澄清纪要扩展为**让设计能画原型、让开发能拆任务**的 PRD。

## 输入

- `specs/<feature>/01-clarify.md`（必需）
- 仓库根 `vibeflow.config.md`

## 步骤

1. **读 config + 澄清**：提取业务术语、UI 规范、非功能基线，以及 clarify 全部内容
2. **缺失保护**：`01-clarify.md` 不存在 → 提示先跑 `/vf-clarify`，或确认是否用原始描述快速补一个简化版
3. **处理未决**：扫 clarify 第 12 节"未决问题"，重大项用 AskUserQuestion 先消化
4. **迭代检查**：`02-prd.md` 已存在 → 问补充还是重写
5. **产出**：按 `templates/prd.md` 模板写入 `02-prd.md`，更新 `meta.yaml.stages.spec.status = done`
6. **总结 + checkpoint**：≤8 行给用户（模块数、US 数 P0/P1 分布、关键风险），提示 `/vf-prototype` 或修改

## 编写要点

- **每条用户故事有 ID（US-XXX）**，后续 plan 环节按 ID 引用拆任务
- **优先级 P0/P1/P2**：P0 = MVP 必做，P1 = 一期可做，P2 = 后续
- **只写"做什么"不写"怎么做"**——技术选型/schema 归 plan
- **数据模型只列实体和关键字段**，不画 ER
- **从 config 继承默认值**（UI 规范、非功能基线），不重复发明
- **每个表格至少 1 行示例**，不留空骨架
- **非功能用数字**，禁用"良好的""高性能"等模糊词

## 反模式

- 大段叙述堆砌——多用表格/列表/ID，让人 1 分钟扫读
- 把 clarify 内容原样搬过来——要做结构化重组与扩展
- 写技术方案——那是 plan 的事
