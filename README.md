# DS Harness Remote · AiCode

AiCode 插件，用于连接同账号的 DSH 主机：浏览远端工作区、新建远程会话与工作区、查看历史并继续对话。

- 作者：arsnyeon（AiCode 适配）、liguobao（原作者）
- 上游项目：https://github.com/liguobao/ds-harness-remote
- 本仓库只发布构建产物（发行版 ZIP），**不包含源码**。

## 安装

1. 在下方 Releases 下载最新的 `arsnyeon.ds-harness-remote_<版本>.zip`。
2. 打开 AiCode「设置 → 插件 → ＋」，导入该 ZIP。
3. 在插件面板登录 DSH 账户并连接主机。

本地容器需要 Node.js 22.13 或更高版本。

## 主要功能

- 连接同账号的 DSH 主机（局域网直连 / 点对点 / TURN / 中继）
- 浏览远端工作区与会话，读取历史、发送消息、停止轮次
- 新建远程工作区：可浏览主机目录或手动输入绝对路径
- 当前会话的模型、思考强度、对话预设与对话权限
- 将远端工作区与会话同步到 AiCode 原生侧栏

## 发行版

每个 Release 附带安装包 ZIP 与其 SHA-256 校验值。安装包内已包含运行所需的打包产物、许可证与第三方声明。

## 许可

MIT。上游版权归 liguobao 所有，AiCode 适配由 arsnyeon 维护。
