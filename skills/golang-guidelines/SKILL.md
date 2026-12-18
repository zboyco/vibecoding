---
name: golang-guidelines
description: Go 开发中的包用法确认、生成文件边界和 gopls 使用规则。涉及 Go 符号引用、重命名、跨文件依赖、包 API 或诊断时按需使用。
---

# Go 开发约束

## 包用法与语言服务

- 查询第三方包时先确认项目实际使用的版本及 `go.work`、`replace`、vendor 的影响。优先使用 `godoc` 的 `get_doc` 或 `go doc` 确认签名和行为。仅为查文档或定位源码时，不执行 `go get` 或 `go mod tidy`。
- 需要 Go 语言服务时，按 [gopls 工具选择](references/gopls.md) 确认模块和工具。未确认目标模块存在 `go.mod` 时禁止调用任何 `gopls` MCP 工具。
- 修改后按项目约定执行必要的生成命令、`gofmt` 和相关包测试。跨包改动按影响范围扩大验证，必要时在对应模块运行 `go test ./...`。

## 文件修改边界

- 不修改任何以 `_generated.go` 结尾的文件。
- 将改动集中在可维护的手写代码文件中。
