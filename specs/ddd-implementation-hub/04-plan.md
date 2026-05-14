# 技术方案：DDD实施指导和资产管理系统

## 1. 架构总览

```
┌─────────────────────────────────────────────────┐
│                    Nginx (反向代理)               │
│              /api → 后端  |  / → 前端静态         │
├──────────────────────┬──────────────────────────┤
│   前端 (SPA)          │   后端 (NestJS)           │
│   React 18 + Vite    │   REST API               │
│   AntDesign 5        │   Prisma ORM             │
│   Zustand            │   JWT + RBAC             │
│                      │   Swagger 文档            │
├──────────────────────┴──────────────────────────┤
│              PostgreSQL + Redis                  │
│              (数据 + 缓存/会话)                   │
└─────────────────────────────────────────────────┘
```

## 2. 技术栈

| 层 | 选型 | 版本 | 理由 |
|----|------|------|------|
| 前端框架 | React | 18 | config 指定，生态成熟 |
| 构建 | Vite | 5 | 默认选择，HMR 快 |
| UI 库 | AntDesign | 5 | config 指定，B端组件丰富 |
| 状态管理 | Zustand | 4 | config 指定，轻量 |
| Markdown | marked | 12 | 轻量，CDN 引入 |
| 可视化 | ReactFlow | 11 | 节点/连线/拖拽/缩放开箱即用 |
| 后端框架 | NestJS | 10 | config 指定，DDD 模块化契合 |
| ORM | Prisma | 5 | config 指定，类型安全 |
| 数据库 | PostgreSQL | 15 | 关系型，JSON 字段可存 Markdown |
| 缓存 | Redis | 7 | 会话 + 热点数据缓存 |
| 容器化 | Docker | — | config 指定 |

## 3. 项目结构

```
ddd-hub/
├── client/                          # 前端
│   ├── public/
│   ├── src/
│   │   ├── main.tsx                 # 入口
│   │   ├── App.tsx                  # 路由 + 布局
│   │   ├── store.ts                 # Zustand 全局 store
│   │   ├── pages/
│   │   │   ├── StepsPage.tsx        # 实施步骤速览
│   │   │   ├── AssetsPage.tsx       # DDD资产（列表+图谱双视图）
│   │   │   └── AdminPage.tsx        # 系统管理
│   │   ├── components/
│   │   │   ├── ShuttleBar.tsx       # 步骤穿梭条
│   │   │   ├── StepContent.tsx      # 步骤内容（MD渲染+4区块）
│   │   │   ├── AssetTree.tsx        # 资产层级树
│   │   │   ├── AssetGraph.tsx       # 上下文关系图（ReactFlow）
│   │   │   ├── AssetModal.tsx       # 资产录入/编辑弹窗
│   │   │   ├── RelationshipEditor.tsx  # BC关系编辑器
│   │   │   ├── StepTable.tsx        # 步骤管理表格
│   │   │   └── UserTable.tsx        # 用户管理表格
│   │   ├── hooks/
│   │   │   ├── useAssets.ts         # 资产 CRUD hooks
│   │   │   ├── useSteps.ts          # 步骤 hooks
│   │   │   └── useAuth.ts           # 认证状态 hook
│   │   └── api/
│   │       └── client.ts            # axios 封装
│   ├── vite.config.ts
│   └── package.json
├── server/                          # 后端
│   ├── src/
│   │   ├── main.ts                  # 引导
│   │   ├── app.module.ts            # 根模块
│   │   ├── prisma/
│   │   │   └── schema.prisma        # 数据模型
│   │   ├── auth/
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.guard.ts        # JWT + RBAC 守卫
│   │   │   └── sso.strategy.ts      # SSO 对接策略
│   │   ├── steps/
│   │   │   ├── steps.module.ts
│   │   │   ├── steps.controller.ts
│   │   │   └── steps.service.ts
│   │   ├── assets/                  # 6种资产共享此模块
│   │   │   ├── assets.module.ts
│   │   │   ├── assets.controller.ts
│   │   │   ├── assets.service.ts
│   │   │   └── dto/                 # 各资产类型 DTO
│   │   ├── relationships/
│   │   │   ├── relationships.module.ts
│   │   │   ├── relationships.controller.ts
│   │   │   └── relationships.service.ts
│   │   └── users/
│   │       ├── users.module.ts
│   │       ├── users.controller.ts
│   │       └── users.service.ts
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml               # PG + Redis + App
└── vibeflow.config.md
```

## 4. 数据库模型 (Prisma)

```prisma
enum Role { ARCHITECT  DEV  MANAGER  ADMIN }
enum RelType { U  D  ACL  SK  PS  CS }

model User {
  id        Int      @id @default(autoincrement())
  userId    String   @unique   // 工号 (SSO)
  userName  String
  role      Role     @default(DEV)
  lastLogin DateTime?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model ImplementationStep {
  id          Int    @id @default(autoincrement())
  title       String @unique
  sortOrder   Int    @map("sort_order")
  approach    String @db.Text   // Markdown
  outputs     String @db.Text   // Markdown
  goldenCases String? @db.Text  // Markdown
  faq         String? @db.Text  // Markdown
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model BoundedContext {
  id             Int    @id @default(autoincrement())
  name           String @unique
  description    String
  responsibility String
  team           String?
  remark         String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  aggregateRoots AggregateRoot[]
  entities       Entity[]
  valueObjects   ValueObject[]
  domainObjects  DomainObject[]
  domainServices DomainService[]
  sourceRels     ContextRelationship[] @relation("source")
  targetRels     ContextRelationship[] @relation("target")
}

model AggregateRoot {
  id                Int            @id @default(autoincrement())
  name              String
  description       String
  boundedContextId  Int            @map("bounded_context_id")
  boundedContext    BoundedContext @relation(fields: [boundedContextId], references: [id], onDelete: Cascade)
  remark            String?
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt

  entities     Entity[]
  valueObjects ValueObject[]
}

model Entity {
  id                Int            @id @default(autoincrement())
  name              String
  description       String
  boundedContextId  Int            @map("bounded_context_id")
  boundedContext    BoundedContext @relation(fields: [boundedContextId], references: [id], onDelete: Cascade)
  aggregateRootId   Int?           @map("aggregate_root_id")
  aggregateRoot     AggregateRoot? @relation(fields: [aggregateRootId], references: [id], onDelete: Cascade)
  remark            String?
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt
}

model ValueObject {
  id                Int            @id @default(autoincrement())
  name              String
  description       String
  boundedContextId  Int            @map("bounded_context_id")
  boundedContext    BoundedContext @relation(fields: [boundedContextId], references: [id], onDelete: Cascade)
  aggregateRootId   Int?           @map("aggregate_root_id")
  aggregateRoot     AggregateRoot? @relation(fields: [aggregateRootId], references: [id], onDelete: Cascade)
  remark            String?
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt
}

model DomainObject {
  id               Int            @id @default(autoincrement())
  name             String
  description      String
  boundedContextId Int            @map("bounded_context_id")
  boundedContext   BoundedContext @relation(fields: [boundedContextId], references: [id], onDelete: Cascade)
  remark           String?
  createdAt        DateTime       @default(now())
  updatedAt        DateTime       @updatedAt
}

model DomainService {
  id               Int            @id @default(autoincrement())
  name             String
  description      String
  boundedContextId Int            @map("bounded_context_id")
  boundedContext   BoundedContext @relation(fields: [boundedContextId], references: [id], onDelete: Cascade)
  remark           String?
  createdAt        DateTime       @default(now())
  updatedAt        DateTime       @updatedAt
}

model ContextRelationship {
  id               Int            @id @default(autoincrement())
  sourceId         Int            @map("source_context_id")
  source           BoundedContext @relation("source", fields: [sourceId], references: [id], onDelete: Cascade)
  targetId         Int            @map("target_context_id")
  target           BoundedContext @relation("target", fields: [targetId], references: [id], onDelete: Cascade)
  type             RelType
  description      String?
  createdAt        DateTime       @default(now())
  updatedAt        DateTime       @updatedAt
}
```

## 5. 前端路由与组件树

```
/                          → 重定向到 /steps
/steps                     → StepsPage
                              ├── ShuttleBar       (横向穿梭条)
                              └── StepContent × 4  (四区块 MD 渲染)

/assets                    → AssetsPage
                              ├── ViewToggle       (列表/图谱切换)
                              ├── SearchFilter     (搜索 + 类型筛选)
                              ├── [列表] AssetTree
                              │     └── AssetRow (递归，含展开/折叠)
                              ├── [图谱] AssetGraph (ReactFlow)
                              │     ├── ContextNode
                              │     ├── RelationshipEdge
                              │     └── ContextTooltip (hover 浮窗)
                              └── AssetModal        (录入/编辑弹窗)
                                    └── RelationshipEditor (BC 专属)

/admin                     → AdminPage (仅 ADMIN)
                              ├── StepTable
                              │     ├── DragSortRow
                              │     └── StepEditModal
                              └── UserTable
                                    └── RoleEditPopover
```

## 6. 关键实现决策

### 6.1 前后端分层
- 前端：纯 SPA，构建产物为静态文件，Nginx 直接 serve
- 后端：`/api/*` 反向代理到 NestJS，SSO 回调走 `/api/auth/*`

### 6.2 SSO 对接
- 行内 SSO 通常为 OIDC 或 CAS 协议
- 在 `sso.strategy.ts` 中适配行内协议
- 首次登录时自动创建 User 记当（默认角色 DEV）
- 管理员在「系统管理」中修改角色
- 鉴权走 JWT（SSO 认证通过后，本系统签发短期 JWT + refresh）

### 6.3 级联删除
- 利用 Prisma schema 中的 `onDelete: Cascade`
- 删除 BoundedContext → 自动级联删除 AggregateRoot、Entity、ValueObject、DomainObject、DomainService、ContextRelationship
- 删除 AggregateRoot → 级联删除其下 Entity、ValueObject（只有当 `aggregateRootId` 匹配时）

### 6.4 图谱可视化
- **ReactFlow** 承担节点/连线/拖拽/缩放
- 每次 BC 增删或关系变更时，重新计算节点和边数据
- 节点悬停浮窗用绝对定位 `<div>` 覆在 ReactFlow 容器上

### 6.5 Markdown 渲染安全
- 步骤内容仅管理员可编辑，普通人无 XSS 风险
- 若面向公网，需要 DOMPurify 过滤 marked 输出

### 6.6 审计日志
- NestJS 全局拦截器，记录：
  - 资产变更（CREATE/UPDATE/DELETE + 实体类型 + ID）
  - 步骤编辑
  - 用户角色变更
- 存入 `audit_log` 表或用 winston 输出到文件

## 7. 实施顺序

| 阶段 | 内容 | 预计产出 |
|------|------|---------|
| **S1 · 骨架** | 项目初始化、Docker Compose、Prisma migrate、SSO 对接 | 可启动的全栈骨架 |
| **S2 · 步骤速览** | 步骤 CRUD API + StepsPage + AdminPage 步骤管理 | 步骤速览可访问 |
| **S3 · 资产列表** | 6 种资产 CRUD API + AssetTree + AssetModal + 级联删除 | 列表视图可录入和浏览 |
| **S4 · 资产图谱** | 关系 CRUD API + ReactFlow 图谱 + 悬停浮窗 | 双视图完整可用 |
| **S5 · 权限收尾** | RBAC 守卫、菜单显隐、操作权限校验、审计日志 | 全功能闭环 |

## 8. 风险与备注

| 风险 | 应对 |
|------|------|
| SSO 协议不明确 | S1 阶段先做 mock SSO，预留策略接口 |
| ReactFlow 节点过多性能 | 节点 > 50 时启用虚拟化 + 聚合展示 |
| 步骤 Markdown 内容过长 | 后端存储用 `TEXT` 类型（无长度限制），前端分区块渲染 |
| 数据库迁移 | Prisma Migrate 自动管理，首次初始化用 seed 写入 4 个默认步骤 |
