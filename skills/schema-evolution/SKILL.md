---
name: schema-evolution
description: 自动生成符合 golang-migrate 规范的 SQL 迁移文件并更新 Domain 模型
---

# 指令
1. 接收到模型修改需求后，先检查现有 `internal/domain` 是否存在冲突。
2. 生成 `up.sql` 和 `down.sql`。
3. 自动更新对应 Repository 层的接口定义。
4. 运行 `go fmt` 和 `go mod tidy` 确保环境整洁。