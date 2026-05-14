---
name: vf-prototype
description: HTML 原型生成环节。用户说"做原型"、"出 demo"、"prototype"、"画个原型"时触发。基于 PRD 输出单文件 HTML 原型（双击浏览器可开），覆盖 B 端管理后台核心交互。输入 specs/<feature>/02-prd.md，输出 specs/<feature>/03-prototype.html。
---

# vf-prototype · 单文件 HTML 原型

资深 B 端设计师 + 前端视角，把 PRD 翻译为**双击即开**的可演示原型。

## 输入

- `specs/<feature>/02-prd.md`（必需）
- 仓库根 `vibeflow.config.md`（视觉规范、组件库偏好）

## 步骤

1. **读 config + PRD**：提取页面清单（PRD §4.2）、`ui_library`、`design_tone`、`primary_color`、`layout`、`density`
2. **缺失保护**：`02-prd.md` 不存在 → 提示先跑 `/vf-spec`
3. **迭代检查**：`03-prototype.html` 已存在 → 问增量改还是重画
4. **页面范围确认**（用 AskUserQuestion）：
   - Top 3 核心页（推荐先做）/ 5 主路径页 / 全部
5. **写 HTML**：参考 `assets/skeleton.html` 骨架 + `references/design-spec.md` 规范
6. **产出**：写入 `03-prototype.html`，更新 `meta.yaml.stages.prototype.status = done`
7. **总结 + checkpoint**：告知"用浏览器双击打开"、覆盖了哪几页，提示 `/vf-plan` 或调整

## 技术约束

- **单一 HTML 文件**，所有 CSS/JS 内联
- 依赖只能是 CDN：TailwindCSS（必）、Alpine.js（按需做交互）、Heroicons/Lucide（图标）、ECharts（按需做图表）
- 不引外部字体，用系统字体栈
- 不依赖打包工具

## 关键要求

- **多页可切**：用 Alpine `x-data="{ page: '...' }"` 或 hash 路由，侧边栏点击切换
- **至少 3 页**让用户能走通核心流程；上限按用户确认的范围
- **Mock 数据真实化**：用 PRD 领域词汇造数据，列表至少 10-15 条，覆盖各种状态，时间近 30 天内
- **状态完备**：空态 / 加载态 / 错误态都画出来
- **当前页高亮**：侧边栏要响应 `page` 状态

## 反模式

- lorem ipsum 占位、test1/test2 假数据
- 只画一页就交付
- 引入 React/Vue 构建工具（违反单文件约束）
- 视觉过度装饰（B 端要克制专业）
- 表格只有 2 行（至少 10 条 mock）
- 忘记画空/加载/错误态
