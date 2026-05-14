# vibe-flow

一个面向 **B 端管理后台/内部工具**的轻量级 VibeCoding 研发框架。从一句"模糊需求"出发，经过 **需求澄清 → PRD → 可演示原型 → 技术方案** 四个环节，产出可直接交付开发的设计资产。

> 设计哲学：**Spec-Driven Development（SDD）+ 人在回路（Human-in-the-Loop）+ 团队可扩展**。每个环节有明确产物，关键节点暂停等人工确认，产物以 Markdown/HTML 落盘到 `specs/` 目录，天然支持 Git 协作和持续迭代。

---

## 快速开始

### 1. 把框架引入你的业务仓库

```bash
# 方式一：把 .claude/skills/ 和 vibeflow.config.md 复制到你的业务仓库
cp -r vibe-flow/.claude your-project/
cp vibe-flow/vibeflow.config.md your-project/

# 方式二：作为 git submodule（推荐用于团队共享框架升级）
cd your-project
git submodule add <vibe-flow-repo-url> .vibeflow
ln -s .vibeflow/.claude/skills .claude/skills
cp .vibeflow/vibeflow.config.md .
```

### 2. 配置 `vibeflow.config.md`

打开仓库根目录的 `vibeflow.config.md`，按提示填入团队的：
- 业务术语表
- 视觉/组件规范（如 Ant Design / Arco Design）
- 默认技术栈偏好
- 编码公约

> 这是唯一的扩展点。所有 skill 运行时都会自动读取此文件。

### 3. 开启一个需求流

在 Claude Code 里调用编排 skill：

```
/vibeflow
```

按提示输入需求描述，框架会引导你走完 4 个环节，每个节点暂停等你确认。

---

## 框架结构

```
your-project/
├── vibeflow.config.md           # 团队规范配置（唯一扩展点）
├── .claude/skills/
│   ├── vibeflow/                # 编排 skill（主入口）
│   ├── vf-clarify/              # 需求澄清
│   ├── vf-spec/                 # PRD 编写
│   ├── vf-prototype/            # HTML 原型生成
│   └── vf-plan/                 # 技术方案 + 任务拆解
└── specs/                       # 需求产物（按 feature 组织）
    └── <feature-slug>/
        ├── meta.yaml            # 状态追踪（当前阶段、检查点）
        ├── 01-clarify.md        # 澄清纪要
        ├── 02-prd.md            # PRD 文档
        ├── 03-prototype.html    # 单文件可演示原型
        └── 04-plan.md           # 技术方案 + 任务清单
```

---

## 工作流

```
模糊需求
   │
   ├──▶ [vf-clarify]  分轮追问（按场景适配）─────▶ 01-clarify.md
   │       │
   │       ✋ checkpoint：用户 review 澄清纪要
   │
   ├──▶ [vf-spec]     结构化 PRD ─────────────────▶ 02-prd.md
   │       │
   │       ✋ checkpoint：用户 review PRD
   │
   ├──▶ [vf-prototype] 单文件 HTML 原型 ──────────▶ 03-prototype.html
   │       │
   │       ✋ checkpoint：用户在浏览器打开预览
   │
   └──▶ [vf-plan]     技术选型+模块拆分+任务清单 ─▶ 04-plan.md
           │
           ✋ checkpoint：用户 review，交付开发
```

**几个关键约定：**

- **4 个子 skill 都可单独调用**，比如某需求已经有 PRD，可以直接 `/vf-prototype` 跳到原型环节
- **状态持久化在 `meta.yaml`**，断点续跑、跨人协作都靠它
- **每次迭代**：同一个 feature 目录直接重跑某环节，旧产物保留时间戳备份在 `_history/` 下

---

## 多人协作

- `specs/<feature>` 就是协作单位，跟着分支走
- A 同学跑完 clarify+spec，提 PR；B 同学拉分支跑 prototype+plan
- `meta.yaml` 记录 `current_stage` 和 `last_actor`，避免重复劳动
- 任何环节的产物都是纯文本/HTML，可在 PR 中直接 review

---

## 扩展机制

只需编辑 `vibeflow.config.md`，所有 skill 自动适配：

- 新增业务术语 → 澄清和 PRD 自动用对应术语
- 切换 UI 组件库 → 原型生成自动用对应组件风格
- 调整技术栈偏好 → plan 环节按你的选型出方案

> 框架本身保持极简，不在 skill 里硬编码业务约定，所有"可变"的东西都收敛到 config。

---

## 文档

- [walkthrough-ddd.md](docs/walkthrough-ddd.md) — 以"DDD 实施指导和资产管理系统"为例，详细演示框架每个环节的使用方法
- 各 skill 的 `SKILL.md` 是该环节的完整工作指令

---

## 设计参考

- [openspec](https://github.com/anthropics/openspec) — Spec-Driven Development 范式
- 行业各家 AI 研发框架（v0, bolt, cursor 等）的优秀实践
