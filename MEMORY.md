# MEMORY.md

## 技术债与选型
- **DB**: 已选定 PostgreSQL，禁止引入 NoSQL 除非总控特殊授权。
- **Auth**: 采用 JWT 方案，逻辑位于 `internal/service/auth`。
- **性能记录**: 上次压测显示 `orders` 表索引需要优化。

## 业务上下文
- [2026-03-03]: 确定了多租户隔离方案，通过中间件注入 `tenant_id`。