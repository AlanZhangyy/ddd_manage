# Walkthrough：用 vibe-flow 搭建"DDD 实施指导与资产管理系统"

> 本文档以一个真实需求场景为例，详细演示从"一句话需求"到"可分配开发任务"的全流程。看完本文，团队任何成员都能上手 vibe-flow。

---

## 0. 场景背景

**用户角色：** 某中台团队的技术负责人 / 架构师 / PMO

**痛点：**
- 公司多个团队在推 DDD 改造，但实施水平参差不齐
- 缺乏统一的 DDD 资产（聚合根定义、限界上下文图、ubiquitous language 词典）管理
- 新人 onboard 时找不到本团队的 DDD 实施现状

**需求一句话：**
> "做一个内部平台，沉淀各团队的 DDD 落地资产，并能给新项目提供实施指导"

接下来，我们用 vibe-flow 把它"流"成一份完整设计。

---

## 1. 准备工作

### 1.1 引入框架到业务仓库

假设我们要把这个新系统的设计资产放在 `ddd-platform` 仓库。先把 vibe-flow 引入：

```bash
cd ddd-platform
cp -r ../vibe-flow/.claude ./
cp ../vibe-flow/vibeflow.config.md ./
mkdir -p specs
```

仓库结构现在长这样：

```
ddd-platform/
├── .claude/skills/
│   ├── vibeflow/
│   ├── vf-clarify/
│   ├── vf-spec/
│   ├── vf-prototype/
│   └── vf-plan/
├── vibeflow.config.md       ← 待填
└── specs/                   ← 产物落这里
```

### 1.2 填 `vibeflow.config.md`

打开配置，填入团队约定（节选）：

```yaml
project_name: DDD 实施指导与资产管理平台
project_type: B端管理后台
domain: DDD 资产沉淀 / 实施指导
```

**业务术语表：**

| 术语 | 英文/缩写 | 定义 |
|------|---------|------|
| 限界上下文 | Bounded Context (BC) | DDD 中划分领域边界的单位 |
| 聚合根 | Aggregate Root (AR) | 强一致性边界的根实体 |
| 通用语言 | Ubiquitous Language | 业务-技术统一的术语表 |
| 防腐层 | Anti-Corruption Layer (ACL) | 与外部系统隔离的转换层 |
| 资产 | Asset | DDD 实施过程中沉淀的可复用产物 |

**用户角色：**
- **架构师**：录入/维护各 BC 的资产，提供咨询
- **业务开发**：浏览资产、按指导实施、提问
- **PMO**：跨团队度量 DDD 落地进展
- **新成员**：onboard 时学习现状

**视觉规范：**
```yaml
ui_library: AntDesign
design_tone: 严肃合规
primary_color: "#1677ff"
layout: 左侧导航+顶部Header
density: 紧凑
```

**编码公约（节选）：**
- 后端按 DDD 四层架构（domain / application / infrastructure / interfaces）
- 资产以"模型+示例+约束"三件套组织

存盘。

---

## 2. 启动框架

在 ddd-platform 仓库下，打开 Claude Code，输入：

```
/vibeflow
```

vibeflow 编排器接管对话：

> **vibeflow**：✓ 已读取 vibeflow.config.md。检测到这是 B 端管理后台 / DDD 资产管理域。
>
> 请告诉我：
> 1. 这次要做的需求一句话描述？
> 2. feature slug 建议是什么？（kebab-case，建议 < 30 字符）
> 3. 是新建还是续跑？

我们回答：

> 1. 内部平台，沉淀各团队的 DDD 落地资产，并能给新项目提供实施指导
> 2. `ddd-asset-platform`
> 3. 新建

编排器初始化目录：

```
specs/ddd-asset-platform/
└── meta.yaml          # 已创建，current_stage=clarify
```

然后调用 **vf-clarify**。

---

## 3. 环节 1：需求澄清（vf-clarify）

### 3.1 第 1 轮追问（破冰）

vf-clarify 用 AskUserQuestion 抛出 4 个问题：

> **Q1（目标）：** 这个平台最核心要解决的问题是？
> - [ ] 沉淀已有 DDD 资产，避免新人重复造轮子
> - [ ] 提供 DDD 实施模板/指南，加速新项目落地
> - [ ] 度量各团队 DDD 落地成熟度
> - [ ] 以上都是

> **Q2（用户）：** 主要用户是？（多选）
> - [ ] 架构师 / [ ] 业务开发 / [ ] PMO / [ ] 新成员

> **Q3（量级）：** 团队/项目规模？
> - [ ] 10 个团队以内
> - [ ] 10-50 个团队
> - [ ] 50+

> **Q4（边界）：** 一期最重要的是？
> - [ ] 沉淀（结构化录入资产）
> - [ ] 浏览（让人能找到、能看懂）
> - [ ] 实施指南（清单化教别人怎么做）
> - [ ] 度量

用户回答：以上都是 / 全选 / 10-50 个团队 / 沉淀 + 浏览（一期），度量二期，指南做模板下载即可

### 3.2 第 2 轮追问（骨架）

> **Q5（核心数据对象）：** 平台要管理的"资产"具体包括哪些？
> - [ ] 限界上下文（BC）定义
> - [ ] 聚合根清单
> - [ ] 通用语言词典
> - [ ] 上下文映射图
> - [ ] 实施案例 / 反模式记录
> - [ ] 度量数据

> **Q6（关键操作）：** 业务开发主要怎么用？
> - [ ] 按 BC 浏览资产，看清楚边界
> - [ ] 搜词典，找一个术语的标准定义
> - [ ] 看模板，下载到自己项目用
> - [ ] 跨 BC 找复用机会

> **Q7（录入方式）：** 资产怎么录入？
> - [ ] 平台内表单录入
> - [ ] Markdown 导入
> - [ ] 从代码仓库自动同步
> - [ ] 手动录入 + 文件附件

用户回答：除度量外都选 / 全选 / 表单录入为主 + Markdown 导入为辅

### 3.3 第 3 轮追问（细节）

> **Q8（权限）：** 资产编辑权限粒度？
> - [ ] 按 BC，BC 负责人才能改
> - [ ] 按团队，团队成员可改本团队
> - [ ] 任何登录用户都能改 + 审计

> **Q9（集成）：** 是否要打通公司的 ...
> - [ ] LDAP/SSO 登录
> - [ ] 代码仓库（GitLab/Gitea）
> - [ ] 项目管理（Jira/Linear）
> - [ ] 暂时都不打通

> **Q10（性能/规模）：** 平台预期数据规模？
> - 大致估算：BC 数量、聚合根数量、词典词条数

用户回答：按 BC + BC 负责人维护 / 一期接 SSO + 代码仓库（只读元数据）/ BC 估计 100 个，聚合根 500 个，词条 1000 个

vf-clarify 判定信息已足够，生成 `01-clarify.md`：

```markdown
# 澄清纪要 · DDD 资产管理平台
> 生成于 2026-05-13 | 状态：已澄清

## 1. 一句话定位
内部 DDD 资产沉淀与浏览平台，让架构师集中维护、业务开发自助检索复用。

## 2. 目标与价值
- 要解决的问题：DDD 实施资产分散，新人/新项目找不到现成参考
- 目标用户：架构师（维护）、业务开发（消费）、PMO（看进度，二期）
- 业务价值：缩短新项目 DDD 设计时间 30%；降低同概念多套定义的混乱
- 成功标志：6 个月内覆盖 80% 团队的 BC 资产；月活架构师/开发 ≥ 50

## 3. 范围
**MVP 必做（一期）：**
- BC、聚合根、通用语言词典、上下文映射的录入与浏览
- 实施案例与反模式记录的浏览
- SSO 登录 + 按 BC 的编辑权限
- 代码仓库元数据只读接入
- Markdown 导入辅助录入

**二期：**
- 度量看板（落地成熟度评分）
- 实施模板下载与版本管理
- 跨 BC 复用机会推荐

**明确不做：**
- 自动从代码生成 BC 资产
- 实时协作编辑（一期单写多读）

## 4. 核心用户与场景
| 角色 | 关键场景 | 频次 |
|------|--------|------|
| 架构师 | 录入/更新本 BC 资产；跨 BC 调研 | 周/次 |
| 业务开发 | 搜词典、看 BC 详情、找复用 | 日/多次 |
| 新成员 | onboard 时按 BC 浏览学习 | 一次性集中 |

## 5. 核心能力清单
- 按 BC 浏览资产清单（含聚合根、词条、负责人、版本）
- 检索通用语言词典（按术语/同义词/所属 BC）
- 录入/编辑 BC 资产（表单 + Markdown 富文本）
- 上下文映射图可视化（节点=BC，边=关系类型）
- 实施案例/反模式专栏，支持标签筛选
- SSO 登录 + 个人收藏

## 6. 关键数据对象
| 对象 | 关键属性 | 来源 | 谁能产生/修改 |
|------|--------|------|-------------|
| BoundedContext | id, name, owner, description, version | 表单录入 | BC 负责人 |
| AggregateRoot | id, bc_id, name, invariants, entities[] | 表单录入 | BC 负责人 |
| GlossaryTerm | id, term, definition, synonyms[], bc_id | 表单/Markdown | BC 负责人 |
| ContextMap | edges[{from_bc, to_bc, type}] | 表单录入 | 架构组 |
| Case | id, type(case/antipattern), title, content_md, tags[] | Markdown | 架构组 |

## 7. 流程与状态
资产更新流程（简化）：编辑草稿 → 提交审核（BC 内 reviewer） → 发布
（一期可先支持"直接发布 + 审计"，省略审核环节）

## 8. 权限与角色
- 数据权限粒度：BC 维度
- 操作权限：
  - 架构师/BC 负责人：编辑本 BC 所有资产
  - 业务开发：浏览全部 + 收藏 + 评论
  - PMO（二期）：看度量

## 9. 集成与依赖
- 上游：SSO（公司账号体系）、GitLab（同步仓库元数据：仓库名/默认分支/最近提交）
- 下游：暂无
- 三方：—

## 10. 非功能要求
- 性能：列表 p95 < 2s；详情页 < 1s
- 安全：SSO 必需；敏感字段不涉及
- 审计：所有编辑操作记录留痕（操作人、时间、diff）
- 可用性：99.5%

## 11. 验收标准
- 100 个 BC、500 个 AR、1000 个词条录入流畅无卡顿
- 5 种角色场景能闭环
- SSO 接入 + 代码仓库元数据同步可用

## 12. 未决问题
- [ ] 上下文映射图是否需要协作编辑（一期单人编辑、多人浏览即可，待用户确认）
- [ ] Markdown 导入的格式约定（自定义还是借鉴 ContextMapper 等开源标准）
```

### 3.4 Checkpoint 1 ✋

vibeflow 编排器暂停：

> 已完成澄清纪要 `specs/ddd-asset-platform/01-clarify.md`。
>
> **核心结论：**
> - MVP：沉淀 + 浏览，BC 为权限粒度
> - 数据规模：BC 100 / AR 500 / 词条 1000
> - 接 SSO + GitLab 元数据
>
> **未决：** 映射图协作编辑、Markdown 格式标准 → 留到 PRD 环节再细化
>
> 请 review 后告诉我：
> - ✅ 通过 → 进入 PRD（/vf-spec）
> - ✏️ 要改：（描述要修改的点）
> - ⏸️ 暂停：稍后继续

用户：**通过**。

---

## 4. 环节 2：PRD 编写（vf-spec）

vf-spec 读取 clarify 后开始写。先抛一个澄清未决问题：

> 在写 PRD 前，先收尾澄清的未决项：
>
> **Q1：** 上下文映射图，一期支持哪种？
> - [ ] 单人编辑 + 实时多人浏览（推荐 MVP）
> - [ ] 多人协作编辑（实现成本高）

用户：单人编辑 + 多人浏览。

然后生成 `02-prd.md`（节选关键部分）：

```markdown
# PRD · DDD 资产管理平台
> 版本：v1.0 | 生成于 2026-05-13

## 1. 背景与目标
### 1.1 业务背景
公司内 30+ 业务团队在推 DDD 实施，但缺乏统一的资产沉淀平台。
不同团队对同一概念的命名/边界定义不一致，新项目无法快速参考既有实践。

### 1.2 目标
- 业务目标：建立公司级 DDD 资产中心，提升跨团队复用率
- 用户目标：架构师能高效维护、业务开发能自助检索
- KPI：6 个月覆盖 80% 团队；月活 ≥ 50；新项目 DDD 设计时长缩短 30%

## 2. 用户与场景
（表格略，沿用 clarify）

## 3. 功能清单

### 3.1 BC 管理
| ID | 用户故事 | 优先级 | 验收标准 |
|----|--------|------|--------|
| US-101 | 作为架构师，我想录入/编辑 BC 基本信息（名称、负责人、描述、关联代码仓库），以便集中维护 | P0 | - 必填字段缺失时提示<br>- 保存后写审计日志<br>- 仓库名校验合法性 |
| US-102 | 作为业务开发，我想浏览所有 BC 卡片列表（带筛选：按域、按负责人、关键词），以便找到目标 BC | P0 | - 默认按更新时间倒序<br>- 筛选可组合使用<br>- 空态友好提示 |
| US-103 | 作为业务开发，我想进入 BC 详情，看到聚合根列表、词条数量、负责人、最近变更 | P0 | - 1s 内加载<br>- 关键字段一屏可见 |

### 3.2 聚合根管理
| ID | 用户故事 | 优先级 | 验收标准 |
| US-201 | 作为架构师，我想在 BC 下新建/编辑聚合根，记录名称、不变量、实体列表 | P0 | ... |
| US-202 | 作为业务开发，我想看聚合根详情（含图示） | P0 | ... |

### 3.3 通用语言词典
| ID | ... | ... |
| US-301 | 全局搜索词条（含同义词） | P0 |
| US-302 | 词条详情看所属 BC、近期使用案例 | P1 |
| US-303 | Markdown 批量导入词条 | P1 |

### 3.4 上下文映射
| US-401 | 可视化展示 BC 间的关系图（D3/ECharts Graph） | P0 |
| US-402 | 单人编辑模式：可拖拽 BC 节点、增删边、保存 | P0 |

### 3.5 案例/反模式
| US-501 | 浏览案例列表（按标签筛选） | P0 |
| US-502 | 录入案例（Markdown 编辑器） | P0 |

### 3.6 权限与登录
| US-601 | SSO 单点登录 | P0 |
| US-602 | BC 负责人才能编辑本 BC 资产 | P0 |

### 3.7 GitLab 接入
| US-701 | BC 关联仓库后，详情页展示仓库元信息（默认分支、最近提交、Star） | P1 |

## 4. 信息架构与导航
\```
首页（个人收藏 + 最近更新）
├── BC 列表
│   └── BC 详情
│       ├── 聚合根 tab
│       ├── 词典 tab
│       └── 关联仓库 tab
├── 上下文映射图
├── 词典（全局搜索）
├── 案例库
│   ├── 优秀案例
│   └── 反模式
└── 设置（个人 / 管理员）
\```

### 4.2 关键页面清单
| 页面 | 路径 | 主要内容 | 关联 US |
|------|----|--------|----|
| 首页 | / | 我收藏的 BC + 全站最近更新 | — |
| BC 列表 | /bcs | 筛选 + 卡片网格 | US-102 |
| BC 详情 | /bcs/:id | tab 结构 | US-103 |
| BC 新建/编辑 | /bcs/new \| /bcs/:id/edit | 表单 | US-101 |
| 聚合根详情 | /bcs/:bcId/ars/:id | 表单/详情 | US-202 |
| 词典搜索 | /glossary | 全局搜索 | US-301 |
| 词条详情 | /glossary/:term | 详情页 | US-302 |
| 上下文映射 | /context-map | 可视化图 | US-401 |
| 案例库 | /cases | 列表 | US-501 |
| 案例详情 | /cases/:id | Markdown 渲染 | US-501 |

## 5. 数据模型
（按 clarify 第 6 节扩展，加入 created_at/updated_at/audit 字段）

## 6. 业务规则
- BC 名称在系统内唯一
- 删除 BC 前必须先解除所有关联（聚合根、词条、映射边）
- 词条 term 不区分大小写但保留原大小写

## 7. 权限矩阵
| 功能 \ 角色 | 架构师/BC负责人 | 业务开发 | 管理员 |
|--|--|--|--|
| 浏览全部 | ✅ | ✅ | ✅ |
| 编辑本BC资产 | ✅ | ❌ | ✅ |
| 编辑全部BC | ❌ | ❌ | ✅ |
| 配置全局（BC 域分组） | ❌ | ❌ | ✅ |

## 8. 集成
| 集成方 | 数据 | 方向 | SLA |
|------|----|----|-----|
| SSO | 登录态、用户基本信息 | 同步 | 99.9% |
| GitLab | 仓库元数据 | 周期拉取（10min） | 失败降级展示缓存 |

## 9. 非功能
（沿用 config 默认值 + clarify 第 10 节）

## 10. 验收标准
- [ ] 全部 P0 用户故事通过
- [ ] 列表页 p95 < 2s（mock 100 BC + 500 AR）
- [ ] SSO + 权限矩阵全覆盖测试通过

## 11. 风险与待定
| 类型 | 描述 | 应对 |
|----|----|----|
| 风险 | 上下文映射图协作冲突 | 一期单人编辑 + 锁机制（编辑时其他人只读） |
| 待定 | Markdown 导入格式 | 一期定义自有 frontmatter 格式，二期对齐开源标准 |
```

### 4.1 Checkpoint 2 ✋

vibeflow 总结：

> 已完成 PRD `specs/ddd-asset-platform/02-prd.md`。
>
> - 7 个功能模块、20+ 条用户故事（P0: 14 / P1: 6）
> - 关键页面 10 个
> - 风险：上下文映射图并发编辑 → 一期用锁机制规避
>
> ✋ 请 review 后告知：✅ 通过 → /vf-prototype | ✏️ 修改 | ⏸️ 暂停

用户：**通过**。

---

## 5. 环节 3：原型生成（vf-prototype）

vf-prototype 先抛页面范围确认：

> PRD 列出了 10 个关键页面。一次画完 HTML 会比较大。建议分批：
>
> **Q：** 一期原型要覆盖哪些页面？
> - [ ] Top 3 核心页（BC 列表 / BC 详情 / 词典搜索）—— **推荐先做这套，定基调**
> - [ ] 5 个主路径页（+ BC 编辑表单、上下文映射图）
> - [ ] 全部 10 页（耗时较长，文件较大）

用户：**5 个主路径页**。

vf-prototype 开始写 `03-prototype.html`。生成的原型包含：

1. **整体框架**：左侧导航 + 顶部 header + 内容区
2. **BC 列表页**：筛选条（域 / 负责人 / 关键词）+ 卡片网格（每张卡片显示名称、负责人头像、AR 数、词条数、最近更新）+ 分页
3. **BC 详情页**：顶部信息卡 + 4 个 Tab（基本信息 / 聚合根 / 词典 / 关联仓库）
4. **BC 编辑表单页**：左标右控 / 必填校验 / 富文本描述
5. **词典搜索页**：搜索框 + 结果列表（高亮匹配 / 同义词标签 / 所属 BC 标签）
6. **上下文映射图页**：ECharts Graph，节点拖拽，右侧详情面板

Mock 数据示例（节选）：

```js
const bcs = [
  { id: 'order', name: '订单上下文', owner: '张三', ars: 4, glossary: 28, updated: '2 小时前', domain: '交易' },
  { id: 'payment', name: '支付上下文', owner: '李四', ars: 3, glossary: 19, updated: '昨天', domain: '交易' },
  { id: 'inventory', name: '库存上下文', owner: '王五', ars: 5, glossary: 31, updated: '3 天前', domain: '供应链' },
  // ... 至少 12 条
];
```

视觉风格：因为 config 是"严肃合规"，主色 `#1677ff`，密度紧凑，整体克制专业，状态色明确（活跃=绿、待审=黄、归档=灰）。

### 5.1 Checkpoint 3 ✋

vibeflow：

> 原型已生成：`specs/ddd-asset-platform/03-prototype.html`
> - 浏览器直接打开（Finder 双击或 `open` 命令）
> - 5 个页面可通过左侧导航切换
> - 表单可填、筛选可用、Mock 数据 12 条 BC + 上下文图 5 节点
>
> ✋ 请预览后告知：✅ 通过 → /vf-plan | ✏️ 调整（哪里改）| ⏸️ 暂停

用户在浏览器打开，发现"BC 详情页的 Tab 顺序不够直观，建议把聚合根放最前"。反馈给 vibeflow。

**迭代场景：** vibeflow 把当前 html 备份到 `_history/prototype-20260513-1430.html`，调用 vf-prototype 增量调整。再次生成后用户确认通过。

---

## 6. 环节 4：技术方案 + 任务拆解（vf-plan）

vf-plan 读完 PRD + 原型 + config（config 未指定后端栈），先做选型确认：

> 根据 PRD 特点（B 端管理后台 / 数据量级 BC 100、AR 500、词条 1000 / 需可视化图 / SSO + GitLab 接入），推荐如下选型：
>
> **Q：** 是否采用以下默认选型？
> - 前端：React 18 + TS + Vite + AntD 5 + Zustand + React Query + React Router v6 + ECharts
> - 后端：NestJS + TS + Prisma + PostgreSQL + Redis
> - 鉴权：SSO（OIDC）+ JWT + Casbin（RBAC + BC 维度数据权限）
> - 部署：Docker + 公司 K8s
>
> [ ] 全部采用 / [ ] 部分调整 / [ ] 我有自己的选型

用户：**全部采用**。

vf-plan 生成 `04-plan.md`：

```markdown
# 技术方案 + 任务清单 · DDD 资产管理平台
> v1.0 | 2026-05-13

## 1. 技术选型总览
（如上）

## 2. 系统架构
\```mermaid
graph TB
    Browser --> Nginx
    Nginx --> FE[React SPA]
    FE --> API[NestJS API]
    API --> Auth[OIDC]
    API --> DB[(PostgreSQL)]
    API --> Cache[(Redis)]
    API --> GitLab[GitLab API]
\```

## 3. 模块与领域设计

### 3.1 模块依赖图
\```mermaid
graph LR
    auth[认证授权] --> bc[BC管理]
    bc --> ar[聚合根]
    bc --> glossary[词典]
    bc --> contextmap[上下文映射]
    bc --> cases[案例库]
    bc --> integration[GitLab集成]
\```

### 3.2 聚合根
- **BoundedContext** 聚合根（包含 AR 列表、词条列表的 id 引用，但 AR/词条本身是独立聚合根，避免聚合过大）
- **AggregateRoot** 聚合根
- **GlossaryTerm** 聚合根
- **ContextMap** 聚合（边集合）
- **Case** 聚合根
- 不变量：BC 名称全局唯一；AR 必须属于一个 BC；删除 BC 前 AR/词条/映射边必须清空

## 4. 数据库
（表清单，关键索引）

## 5. API 设计
（约 30 个端点，节选）

## 6. 前端架构
（目录结构 + 关键约定）

## 7. 关键风险
- T1：上下文映射图编辑并发 → 用 Redis 加 BC 级编辑锁（30 min TTL，可强抢）
- T2：词典全文搜索 → 一期用 PG 的 `pg_trgm` + GIN 索引；二期评估 ES
- T3：GitLab 元数据拉取阻塞 → 后台 Job + 缓存兜底

## 8. 非功能实施
（性能 / 安全 / 审计 / 可观测，分别给出方案）

## 9. 任务清单

### 9.1 里程碑
- M1（W1）：基础设施 + DB schema + SSO 接入
- M2（W2-3）：BC + AR + 词典 CRUD（BE + FE）
- M3（W4）：上下文映射图 + 案例库
- M4（W5）：GitLab 集成 + 权限 + 审计
- M5（W6）：联调测试 + 性能调优 + 上线

### 9.2 任务卡（节选）
#### T-001 [INFRA] 项目脚手架与 CI（1d）
#### T-002 [INFRA] DB schema + Prisma migration（0.5d）
#### T-003 [INFRA] SSO（OIDC）接入 + JWT 签发（1.5d）
#### T-004 [BE] BC 列表/详情/CRUD API（2d，关联 US-101/102/103）
  验收：
  - 列表支持 domain/owner/keyword 筛选
  - 删除前校验关联，有则拒绝并返回提示
  - 单测覆盖：rate of happy/边界/错误
#### T-005 [FE] BC 列表页（1.5d，US-102）
#### T-006 [FE] BC 详情页（含 4 Tab）（2d，US-103）
#### T-007 [FE] BC 编辑表单（1.5d，US-101）
#### T-008 [BE] AR CRUD API（1.5d，US-201）
#### T-009 [FE] AR 详情/编辑（1.5d，US-202）
#### T-010 [BE] 词典 API（含搜索）（2d，US-301）
#### T-011 [FE] 词典搜索页（1.5d，US-301/302）
#### T-012 [BE] 上下文映射 API + 编辑锁（1.5d，US-401/402）
#### T-013 [FE] 上下文映射图可视化（ECharts Graph）（2.5d，US-401/402）
#### T-014 [BE] 案例库 CRUD（1d）
#### T-015 [FE] 案例库浏览/编辑（1.5d）
#### T-016 [BE] GitLab 集成（Job 拉取元数据）（1.5d，US-701）
#### T-017 [BE] 权限：Casbin + BC 维度 ACL（1d）
#### T-018 [BE] 审计日志中间件（0.5d）
#### T-019 [FE] 首页 + 个人收藏（1d）
#### T-020 [INT] 前后端联调 + e2e（2d）
#### T-021 [QA] 性能测试 + 调优（1.5d）
#### T-022 [DOC] 部署文档 + 接口文档（0.5d）

### 9.3 总估时
| 类型 | 工时 |
|----|----|
| INFRA | 3d |
| BE | 11d |
| FE | 13d |
| INT | 2d |
| QA | 1.5d |
| DOC | 0.5d |
| **合计** | **31 人日** |

按 2 BE + 2 FE 并行 → 约 4-5 周（含 buffer）

## 10. 上线
- 灰度：先架构组 5 人 → 扩到 50 人种子用户 → 全员
- 监控：Pino 日志接 ELK；OpenTelemetry → Jaeger
- 回滚：DB migration 设计为兼容上一版 1 周；镜像可回滚到上一 tag
```

### 6.1 Checkpoint 4 ✋

vibeflow：

> 技术方案完成：`specs/ddd-asset-platform/04-plan.md`
>
> - 选型：React + NestJS + PG + Redis
> - 22 个任务，总计 31 人日，按 2+2 并行约 5 周
> - 风险 3 项有应对方案
>
> ✋ 请 review 后确认。整个设计阶段即将结束。

用户：**通过**。

---

## 7. 收尾

vibeflow 输出交付清单：

```
✅ 设计阶段完成
specs/ddd-asset-platform/
├── meta.yaml              (current_stage: done)
├── 01-clarify.md          5 个角色 / MVP 范围明确
├── 02-prd.md              7 模块 / 20 条 US（P0: 14）
├── 03-prototype.html      5 个页面 / 可演示
└── 04-plan.md             22 个任务 / 5 周交付

下一步：
- 在 PR 中合并 specs/ddd-asset-platform/
- 按 04-plan.md 的 T-001 开始执行
- 任一环节需迭代时，直接调用对应 skill（如 /vf-prototype）
```

最终 meta.yaml：

```yaml
feature: ddd-asset-platform
title: 内部平台，沉淀 DDD 资产并提供实施指导
created_at: 2026-05-13
current_stage: done
stages:
  clarify:   { status: done, file: 01-clarify.md }
  spec:      { status: done, file: 02-prd.md }
  prototype: { status: done, file: 03-prototype.html }
  plan:      { status: done, file: 04-plan.md }
history:
  - { at: '2026-05-13T10:00', stage: clarify, action: complete }
  - { at: '2026-05-13T11:30', stage: spec, action: complete }
  - { at: '2026-05-13T14:00', stage: prototype, action: complete }
  - { at: '2026-05-13T14:30', stage: prototype, action: rerun, reason: 'Tab 顺序调整' }
  - { at: '2026-05-13T15:00', stage: prototype, action: complete }
  - { at: '2026-05-13T16:30', stage: plan, action: complete }
```

---

## 8. 常见使用模式

### 8.1 多人协作

- 架构师 A 跑完 clarify + spec，提 PR `feature/ddd-asset-platform-design`
- 团队 review 02-prd.md 后合并
- 设计师 B 拉分支，跑 `/vf-prototype`，提新 PR
- 后端架构师 C 接着跑 `/vf-plan`

### 8.2 跳过环节

需求很清晰且已有 PRD，直接：

```
/vf-prototype
```

skill 会自检 `02-prd.md` 是否存在，存在就直接用。

### 8.3 迭代某环节

PRD 写完了，但用户提了新场景：

```
/vf-spec
```

skill 检测到 `02-prd.md` 已存在，询问"补充还是重写"，做增量。
同时提示是否要联动更新下游产物（prototype 和 plan）。

### 8.4 团队规范升级

公司决定从 AntD 切换到 Arco Design：

1. 修改 `vibeflow.config.md` 的 `ui_library: ArcoDesign`
2. 重跑想更新的 feature 的 `/vf-prototype` 和 `/vf-plan`
3. 旧产物自动备份到 `_history/`

### 8.5 引入外部 skill

如果以后社区有更好的"原型生成 skill"（如基于 Figma MCP），可以：

1. 把新 skill 放到 `.claude/skills/external-prototype/`
2. 在该需求里直接调用 `/external-prototype`
3. vibe-flow 的产物结构不变，下游 `/vf-plan` 仍能正常读取

> 框架本身不绑死任何环节实现，只约定**产物文件名和位置**。

---

## 9. 团队 onboard 速查

新成员上手 vibe-flow，按这个清单：

- [ ] 看本文档（5-10 分钟）
- [ ] 浏览 `vibeflow.config.md`，了解团队规范
- [ ] 翻一个已完成的 `specs/<some-feature>/`，看 4 个产物长啥样
- [ ] 用一个真实小需求跑一遍 `/vibeflow`
- [ ] 如有困惑，看对应 skill 的 `SKILL.md`（在 `.claude/skills/vf-*/`）

---

## 10. 框架边界

vibe-flow **不做**这些事：

- ❌ 不写实际业务代码（那是 plan 之后的事，可以接 cursor / claude code 等工具继续）
- ❌ 不做项目管理（任务列表生成后，导入 Jira/Linear 由人决定）
- ❌ 不做实时协作（产物是文件，靠 Git 协作）
- ❌ 不绑死技术栈（智能选型 + config 可覆盖）

vibe-flow **做**这些事：

- ✅ 把"模糊需求 → 可分配任务"的设计过程标准化
- ✅ 让团队规范以"轻量配置"方式生效
- ✅ 每个环节都有人在回路，避免黑盒
- ✅ 产物结构化，便于 review、迭代、复用
