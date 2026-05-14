# B 端管理后台默认技术栈推荐

> 当 `vibeflow.config.md` 未指定技术栈时使用。可被 config 或用户确认时覆盖。

| 维度 | 默认推荐 | 换栈触发信号 |
|------|--------|--------|
| 前端框架 | React 18 + TypeScript + Vite | 团队 Vue 历史 → Vue 3 + TS |
| UI 库 | AntDesign 5 | config 指定 / 偏极简 → TailwindUI |
| 状态管理 | Zustand | 复杂全局态 → Redux Toolkit |
| 数据请求 | React Query + axios | — |
| 路由 | React Router v6 | — |
| 后端语言 | TypeScript (NestJS) | 团队 Java → Spring Boot；团队 Go → Gin |
| ORM | Prisma | Java → MyBatis-Plus；Go → GORM |
| 数据库 | PostgreSQL | 已有 MySQL 集群 → MySQL |
| 缓存 | Redis | 简单场景可省 |
| 鉴权 | JWT + RBAC | 复杂场景 → OAuth2 + Casbin |
| 部署 | Docker + 公司既有 CI/CD | — |
| 日志/监控 | 跟随公司基础设施 | — |
| 可视化 | ECharts | 偏复杂图形 → AntV |
