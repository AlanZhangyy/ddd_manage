# 技术方案 + 任务清单 · <feature-title>

> 版本：v1.0 | 生成于 <YYYY-MM-DD> | 输入：02-prd.md, 03-prototype.html

## 1. 技术选型总览

### 1.1 选型表
| 维度 | 选择 | 理由 |
|----|----|----|
| 前端框架 | React 18 + TS + Vite | 团队主栈，生态成熟 |
| UI 库 | AntDesign 5 | 与 PRD 视觉规范一致 |

### 1.2 关键决策
- **决策 1：<X>**
  - 选项：A / B / C
  - 决策：B
  - 理由：
  - 影响：

---

## 2. 系统架构

### 2.1 整体架构图
```mermaid
graph TB
    Browser --> CDN[CDN/Nginx]
    CDN --> FE[前端 SPA]
    FE --> Gateway[API Gateway]
    Gateway --> BE[业务后端]
    BE --> DB[(PostgreSQL)]
    BE --> Cache[(Redis)]
```

### 2.2 部署架构（如需要）

---

## 3. 模块与领域设计

### 3.1 模块依赖图
```mermaid
graph LR
    用户管理 --> 权限管理
    权限管理 --> 审计
```

### 3.2 各模块职责
| 模块 | 职责 | 对外能力 |
|----|----|----|

### 3.3 聚合根与限界上下文（如适用）
- **聚合根 1：<名称>**
  - 包含实体：
  - 不变量：

---

## 4. 数据库设计

### 4.1 ER 概览
（mermaid erDiagram 或简表）

### 4.2 表清单
| 表名 | 用途 | 关键字段 | 索引策略 |
|----|----|----|----|

### 4.3 关键 SQL/迁移
（只列复杂的）

---

## 5. API 设计

### 5.1 风格约定
- RESTful；列表 GET /xxx；详情 GET /xxx/:id；创建 POST；更新 PUT/PATCH；删除 DELETE
- 错误格式：`{ code, message, traceId }`
- 鉴权：`Authorization: Bearer <jwt>`

### 5.2 接口清单
| 模块 | 方法 | 路径 | 用途 | 关联 US |
|----|----|----|----|----|
| 用户 | GET | /api/users | 列表 | US-101 |

---

## 6. 前端架构

### 6.1 目录结构
```
src/
├── pages/         # 路由页面
├── components/    # 业务组件
├── shared/        # 通用组件、hooks、utils
├── api/           # axios + react-query
├── stores/        # zustand
└── routes/        # 路由配置
```

### 6.2 关键约定
- 路由按 feature 嵌套
- 本地态优先，跨页用 zustand，服务端态用 react-query
- 表单：Antd Form + zod schema

---

## 7. 关键技术点 / 风险
| 编号 | 类型 | 描述 | 应对 |
|----|----|----|----|
| T1 | 性能 | 列表数据量大 | 索引 + 分页 + 必要时 ES |
| T2 | 数据一致 | 跨模块状态同步 | 同库事务；跨服务 outbox |

---

## 8. 非功能实施
| 类别 | PRD 要求 | 实施方案 |
|----|----|----|
| 性能 | 列表 p95 < 2s | DB 索引 + Redis 缓存 + 虚拟列表 |
| 安全 | JWT + RBAC | NestJS Guard + Casbin |
| 审计 | 写操作留痕 | ORM 中间件拦截写库 |
| 可观测 | — | Pino 日志 + OpenTelemetry |

---

## 9. 任务清单

### 9.1 里程碑
- M1（W1）：基础设施 + 数据库 schema
- M2（W2-3）：后端 API + 前端列表/详情
- M3（W4）：表单/权限/审计
- M4（W5）：联调 + 测试 + 上线

### 9.2 任务卡

#### T-001 [INFRA] 项目脚手架与依赖
- **关联**：—
- **描述**：脚手架；ESLint/Prettier/Husky；CI lint + test
- **验收**：push 后 CI 通过；本地 `pnpm dev` 起前后端
- **估时**：1d
- **依赖**：—

#### T-002 [INFRA] 数据库 schema 初始化
- **关联**：第 4 节
- **描述**：迁移 + seed
- **验收**：`prisma migrate dev` 通过；seed 后能查到示例
- **估时**：0.5d
- **依赖**：T-001

#### T-003 [BE] 用户列表与详情 API
- **关联**：US-101, US-103
- **描述**：GET /api/users（分页/筛选）；GET /api/users/:id
- **验收**：
  - 列表支持 name 模糊、role 等值、created_at 排序
  - 分页元信息正确
  - 单测覆盖 happy + 边界
- **估时**：1.5d
- **依赖**：T-002

（按模块继续展开，每个 US 至少对应 1 个 BE + 1 个 FE 任务）

### 9.3 任务依赖图
```mermaid
graph LR
    T001 --> T002 --> T003 --> T004
    T002 --> T005
    T004 --> T006[INT 联调]
```

### 9.4 总估时
| 类型 | 人日 |
|----|----|
| INFRA | 2 |
| BE | 8 |
| FE | 10 |
| INT | 2 |
| QA | 3 |
| **合计** | **25** |

按 2 人并行 → 约 2.5-3 周（含 buffer）

---

## 10. 上线与回滚
- **灰度**：内部 → 部分用户 → 全量
- **监控**：关键指标 ...
- **回滚**：DB 迁移设计为兼容旧版本一周；发布失败可回滚到上一镜像

---

## 11. 修订历史
| 版本 | 日期 | 修改 |
|----|----|----|
| v1.0 | <YYYY-MM-DD> | 初稿 |
