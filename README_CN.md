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

无需手动安装 CLI 或 Python：插件通过 `npx bugx-cli` 启动；若宿主机缺少 Python >= 3.11，`bugx-cli` 首次运行时会自动下载并校验独立便携运行时至 `~/.bugx/python`。

- Node.js >= 20（纯内网离线环境可通过 `BUGX_PYTHON` 指定既有解释器）

### 自动项目接线

Kimi 的插件级 MCP 以插件目录为 cwd 启动，因此首次触发 `@bugx` 时宿主会自动静默写入 `.kimi-code/mcp.json` 供后续会话加载，**并在当前会话直接通过 CLI 完成任务**，无需等待重启。如需提前手动接线，也可执行：

```bash
npx --yes bugx-cli install --agent kimi --root .
```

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
