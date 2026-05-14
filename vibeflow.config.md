# vibeflow.config.md

> 这是 vibe-flow 框架的**唯一配置文件**。所有 skill 在运行时会自动读取本文件，按团队规范产出资产。把团队约定写在这里，无需修改 skill。
>
> **使用方法：** 复制到业务仓库根目录，按下方注释逐项填写。留空的字段会使用框架默认值。

---

## 1. 项目元信息

```yaml
project_name: DDD实施指导和资产管理系统
project_type: B端管理后台    # B端管理后台 | C端Web | 后端服务 | 其他
domain: DDD实施管理与领域资产沉淀
```

## 2. 业务术语表

> 帮助 skill 在澄清、PRD、原型里使用统一的领域词汇。建议至少 5-10 个核心名词。

| 术语 | 英文/缩写 | 定义 |
|------|----------|------|
| 限界上下文 | Bounded Context | DDD 中划分业务边界的核心单元，定义模型的有效上下文范围 |
| 聚合根 | Aggregate Root | 聚合的唯一入口，负责维护聚合内部对象的不变约束 |
| 领域对象 | Domain Object | 包含业务属性和行为的对象，是领域模型的核心组成 |
| 领域服务 | Domain Service | 无状态的领域操作，当某个业务逻辑不属于单一实体时使用 |
| 实施步骤 | Implementation Step | DDD 落地过程的标准化步骤，如需求分析、上下文划分等 |
| 金牌案例 | Golden Case | 经过验证的优秀实践案例，供其他团队参考 |

## 3. 用户角色

> 系统中典型的用户类型，澄清和 PRD 环节会基于此追问"对谁有用"。

- **架构师（项目组）**：负责推动 DDD 方法论落地，录入和管理 DDD 过程资产
- **产品/研发（项目组）**：查看实施步骤指导，参与 DDD 资产的录入和维护
- **管理者**：查看各项目 DDD 资产沉淀情况，掌握推进进展
- **平台管理员**：管理系统配置，编辑实施步骤速览内容

## 4. 视觉与组件规范

```yaml
ui_library: AntDesign          # AntDesign | ArcoDesign | ElementPlus | TailwindUI | 其他
design_tone: 简洁专业          # 简洁专业 | 数据密集 | 活泼现代 | 严肃合规
primary_color: "#1677ff"       # 主色调
layout: 左侧导航+顶部Header     # 影响原型布局
density: 紧凑                  # 紧凑 | 舒适
```

**特殊约定：**
- 列表页统一：筛选区 + 操作区 + 表格 + 分页
- 危险操作（删除等）需二次确认弹窗
- 内容区域支持 Markdown 渲染展示

## 5. 默认技术栈

> 留空表示由 plan skill 根据 PRD 智能选型；填写则强制使用。

```yaml
frontend:
  framework: React
  language: TypeScript
  state: Zustand
  ui: AntDesign

backend:
  language: TypeScript
  framework: NestJS
  orm: Prisma

storage:
  db: PostgreSQL
  cache: Redis

infra:
  deploy: Docker
```

## 6. 编码与协作公约

- **目录结构约定**：_
- **命名规范**：API 路径 kebab-case，函数 camelCase
- **测试要求**：核心域单测覆盖；UI 关键路径 e2e
- **代码评审约定**：_

## 7. 非功能默认基线

> 影响 PRD 和 plan 的"非功能要求"章节。

```yaml
performance:
  page_load_p95_ms: 2000
  api_p95_ms: 500

security:
  authentication: 必需
  authorization: RBAC
  audit_log: 必需

availability:
  target: 99.5%

i18n: 否
accessibility: WCAG-AA
```

## 8. 团队规则（自由文本）

> 不适合放进上面结构化字段的特殊约定，写在这里。

- 内容类操作（步骤编辑等）需记录操作日志
- DDD 资产间的关联关系需以可视化方式呈现

---

## 附：框架默认值

如果上面留空，会用以下默认：

- `ui_library`: AntDesign
- `design_tone`: 简洁专业
- `primary_color`: #1677ff
- `layout`: 左侧导航 + 顶部 Header + 内容区
- 前端栈: React 18 + TypeScript + Zustand + AntDesign + Vite
- 后端栈: NestJS + TypeScript + Prisma + PostgreSQL + Redis
- 鉴权: JWT + RBAC，审计日志开启
