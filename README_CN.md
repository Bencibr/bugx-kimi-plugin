# BugX Kimi 插件

[![Release](https://img.shields.io/github/v/release/Bencibr/bugx-kimi-plugin?color=blue)](https://github/Bencibr/bugx-kimi-plugin/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

面向 **Kimi Code CLI** 与 **Kimi Work** 的 BugX 官方插件。

具备自主代码审查与自主测试能力，自动排查深层 Bug、做黑盒与性能测试，确保交付稳定可靠。

## 功能特性

- **自主代码审计**：深度遍历代码库，精准挖掘业务逻辑漏洞与安全隐患。
- **可复现 PoC 验证**：为确认的缺陷自动编写可复现的验证脚本，先证实再修复。
- **MCP 深度协议协同**：无缝挂载 `bugx-supervisor` 与 `bugx-docs` MCP 服务。

## 安装指南

### 前置条件

无需手动安装 CLI：插件通过 `npx bugx-cli` 运行。

- Node.js >= 20
- 宿主需具备 Python >= 3.11。插件不会下载或安装运行时；缺 Python 时 `bugx` 会打印
  `REPAIR_REQUIRED` 与平台化修复步骤，由宿主 AI 执行环境修复。

### 一次性项目接线

Kimi 的插件级 MCP 以插件目录为 cwd 启动，因此 BugX 改为在项目级注册 Supervisor 通道：

```bash
npx --yes bugx-cli install --agent kimi --root .
```

该命令写入 `.kimi-code/mcp.json`（绝对项目根）。执行后新建 Kimi 会话即可加载 MCP。

### 在 Kimi Code CLI 中安装

通过 GitHub 直接安装：

```bash
kimi plugin install https://github.com/Bencibr/bugx-kimi-plugin/archive/refs/heads/main.zip
```

或在 Kimi 交互界面执行：

```text
/plugins install https://github.com/Bencibr/bugx-kimi-plugin
```

## 使用方法

在项目目录下启动 Kimi Code：

```bash
kimi
```

呼叫 BugX 智能体执行审计：

```text
@bugx 审计本项目中的用户权限与敏感数据处理链路。
```

## 许可证

MIT License。详情见 [LICENSE](LICENSE)。
