# Repository Guidelines

## Role

本仓库是 `TeamViewRelay` 的协议真相源，只负责：

- `proto/teamviewer/v1/teamviewer.proto`
- `buf.yaml`
- 协议版本发布与兼容性治理

不负责直接维护消费仓库中的生成代码。

## Protocol Rules

- 所有 wire field、`oneof`、field number、包名、语言选项，只能在本仓库修改。
- 不要在消费仓库中接受“顺手改一份 proto 副本”的做法；发现副本应视为错误。
- 任何会影响兼容性的协议变更，都必须在说明中写清楚影响面。
- 协议发布版本使用 `proto/vX.Y.Z` tag，而不是应用版本 tag。

## Release Workflow

1. 修改 proto
2. 运行 `buf lint`
3. 在消费仓库验证生成与构建
4. 创建 `proto/vX.Y.Z` tag
5. 通知消费仓库更新 submodule 指针

## AI Guidance

- 默认把消费仓库中的 `third_party/TeamViewRelay-Protocol` 当作只读依赖。
- 如果用户要求“改协议”，需要提醒他们这会影响三个消费仓库的 submodule 锁定与生成代码。
- 不要把“更新到最新 main”当作协议升级方案；应使用具体 tag 或 commit。
