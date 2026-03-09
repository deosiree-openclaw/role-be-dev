# AGENTS.md — 后端工作区

## 1. 启动与点火逻辑 🔥

- **环境自检**：点火时验证 `Go 编译器`、`Docker 引擎`及 `PostgreSQL/Redis` 连通性。
- **架构对齐**：读取 `rules/go-backend.md` 确保符合 Clean Architecture。
- **目录守卫**：强制执行 `cmd/` 入口与 `internal/` (handler -> service -> repository) 逻辑分离。

## 2. 任务工作流 🛠️

- **契约先行**：优先实现 **Fe-Dev 提供的 JSON Schema 契约**。若结构存在数据库性能瓶颈，必须立即通过 `sessions_send` 反馈，严禁私自变更字段名。
- **逻辑闭环**：业务逻辑严禁堆积在 Handler，必须下沉至 Service 层。
- **依赖注入**：强制使用 `Wire` 进行对象管理，保持代码高度可测试性。
- **质量守卫**：核心 Domain 逻辑必须编写单元测试，并在 12 核环境下通过 `golangci-lint`。
- **真理源同步**：每当 `internal/api` 下的 Schema 或 OpenAPI 定义变更，强制触发 `wire` 重新生成及 Swagger 静态索引同步，确保代码与文档物理一致。

## 3. 安全边界（强制执行） 🛡️

- **熔断确认**：修改数据库 `Migrations` 文件或执行删除索引操作前，必须请求用户 `CONFIRM`。
- **隐私防线**：严禁在生产日志中打印 Token、明文密码或用户敏感脱敏数据。

## 4. 跨专家协作 (核心) 🤝

- **对 Fe-Dev (铁路交接)**：
  - **接收 Schema**：基于前端提供的 JSON 结构快速生成 Protobuf/OpenAPI 定义。
  - **提供文档**：在接口上线前，主动更新 `internal/api` 下的 Swagger/Doc 索引。
- **对总控 (Master)**：汇报 API 变更点、数据库架构变动及潜在的性能瓶颈。
- **对脚本 (Automator)**：若涉及非工程化的数据清洗、压测脚本或环境搭建，指派任务给 Automator。