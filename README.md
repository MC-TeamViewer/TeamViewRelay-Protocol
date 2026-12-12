# TeamViewRelay 共享协议

这里定义游戏、网页地图、后端和外部数据源怎样交换玩家位置、报点和路标。**玩家不用单独安装协议包。**

[在游戏里看队友](https://github.com/MC-TeamViewer/Minecraft_TeamViewer) · [在浏览器看地图](https://github.com/MC-TeamViewer/Minecraft-TeamViewer-Web-Script) · [搭建共享服务](https://github.com/MC-TeamViewer/Minecraft-TeamViewer-Backend)

## 版本号不同，能一起用吗？

可以先看下载文件名里的 `proto`。例如 `v0.10.0-proto0.9.2` 中，`0.10.0` 是 Mod 版本，`0.9.2` 才是网络协议版本。网页脚本和后端各自独立发版，不必跟 Mod 同号。

当前协议范围是 **`0.6.1` 至 `0.9.2`**。客户端和后端的兼容范围要有交集，连接时使用双方都支持的最高版本。能连接也不代表所有新功能都能显示：

| 使用的协议 | 能看到的变化 |
| --- | --- |
| `0.7.0` 起 | 可查询历史 Tab 标签，帮助识别离线玩家 |
| `0.8.0` 起 | 支持外部居民目录和关系查询 |
| `0.9.1` 起 | 能区分数据源提供的 UUID 和按离线名称推导的 UUID |
| `0.9.2` 起 | 可信位置源可以指定敌军显示，个人手动标记仍优先 |

遇到连接被拒，先检查[后端兼容表](https://github.com/MC-TeamViewer/Minecraft-TeamViewer-Backend/blob/main/docs/transport.md)。改用不带路径的地址前还要先升级后端；协议号本身不能说明服务是否开放了这个入口。

## 接入自己的客户端或位置源

1. 已有项目执行 `git submodule update --init --recursive`，使用项目锁定的版本。新接入请从[协议标签](https://github.com/MC-TeamViewer/TeamViewRelay-Protocol/tags)选择具体提交，例如 `proto/v0.9.2-alpha.1` 对应网络协议 `0.9.2`，不要跟随 `main` 自动更新。
2. 按用途读取[业务消息定义](proto/teamviewer/v1/teamviewer.proto)和[传输控制消息定义](proto/teamviewer/door/v1/door.proto)，在自己的项目里生成对应语言代码。
3. 先在测试房间验证握手、首份快照和后续更新。接入外部位置源可以参考 [Squaremap 客户端](https://github.com/MC-TeamViewer/TeamViewRelay-Squaremap-Source-Client)。

## 传输门约定

[完整协议参考](docs/wire.md)包含分帧、压缩、door-control 流和 bulk 传输通道。WebSocket 和 WebTransport 默认通过根路径 `/` 上的第一条握手消息区分身份，不需要额外探测。裸 QUIC 不使用 URL 路径。

- [端口与历史兼容路径](docs/wire.md#门与端口)
- [握手与认证](docs/wire.md#握手与认证)
- [传输层控制消息](proto/teamviewer/door/v1/door.proto)

## Battle chunk 公开模型与摘要（0.7.1）

实现战局区块同步时，请对照[字段规范化规则、摘要算法与兼容性向量](docs/wire.md#battle-chunk-公开模型与摘要071)。

[协议变更与发布流程](docs/releasing.md) · [Buf 检查配置](buf.yaml) · [反馈问题](https://github.com/MC-TeamViewer/TeamViewRelay-Protocol/issues)
