# 向日葵AI用例

基于向日葵MCP开放能力，用户可以通过流行的AI Agent应用，如：Opencode、Claude code等对远程设备进行管理或者远程桌面、CMD等操作。但不同的AI模型由于能力的差异，以及AI的决策具有随机性，在比较复杂的设备交互上很难维持较高的一致性。

对于比较固定的操作路径，我们可以通过定义Skill，规范AI的操作，实现特定流程的自动化。

本项目提供了"远程安装飞书" `skills/feishu-install-pc` 的用例作为例子，安装Skill规范AI的操作路径后，可以有效提高自动化操作的成功率与稳定性，减少截屏交互的次数，降低Token消耗。

用户可以参照 `skills/feishu-install-pc` 的形式，把日常任务写成自己的Skill，充分开发向日葵远程控制 + AI的应用场景

## 支持的AI工具

向日葵skill支持多种主流的AI代码助手和Agent应用：

- **OpenCode** - 开源AI代码编辑器
- **Claude Code** - 基于Claude的AI代码助手  
- **OpenClaw** 🦞 - 智能AI助手工具

## Skill安装方法

### OpenCode 安装

**官方文档：** [OpenCode GitHub](https://opencode.ai/docs/zh-cn/skills/)

### Claude Code 安装

**官方文档：** [Claude Code 官网](https://claude.ai/code)

### OpenClaw 🦞 安装

**官方文档：** [OpenClaw 官网](https://openclaw.ai)
