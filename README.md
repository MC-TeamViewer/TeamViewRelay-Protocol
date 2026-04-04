# TeamViewRelay-Protocol

`TeamViewRelay` 的共享协议源。

## 目录

- `proto/teamviewer/v1/teamviewer.proto`：唯一的 ProtoBuf 真相源
- `buf.yaml`：协议模块 lint / breaking 配置

## 消费方式

当前工作区内的三个消费仓库通过 `third_party/TeamViewRelay-Protocol` 指向本目录：

- `Minecraft-TeamViewer-Backend`
- `Minecraft-TeamViewer-Web-Script`
- `Minecraft_TeamViewer`

后续若拆成独立 Git 仓库，可直接将这些路径替换为真正的 Git submodule。
