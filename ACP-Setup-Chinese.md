# 🤖 AionUi 多 Agent 模式配置教程

本教程介绍 AionUi 的多 Agent 模式 —— 如何通过 ACP（Agent Client Protocol）协议把已安装的外部 CLI Agent（Claude Code、Codex、Qwen Code、Cursor、Goose、OpenClaw 等）接入到 AionUi 的统一 Cowork 界面中。

[English](ACP-Setup) | **[简体中文](ACP-Setup-Chinese)**

## 🎯 多 Agent 模式概览

多 Agent 模式是**可选**的。AionUi 已经内置了一个完整的内置 Agent（由 **Aion CLI / `aionrs`** 提供）—— 不安装任何 CLI 也能用。多 Agent 模式适合那些已经在使用外部 CLI Agent，希望在 AionUi 的 GUI 里和内置 Agent 一起统一驱动的用户。

核心特性：

- **自动检测** —— AionUi 启动时扫描你的 `PATH`，已安装的 Agent 会自动出现
- **统一界面** —— 一个 Cowork 窗口管理所有 Agent，不用在多个终端间切换
- **ACP 协议标准化** —— 所有外部 Agent 通过 [Agent Client Protocol](https://github.com/modelcontextprotocol/agent-client-protocol) 与 AionUi 通信
- **独立能力** —— 每个外部 Agent 保留自己的模型、认证、工具和行为
- **自定义 Agent** —— 任何符合 ACP 协议的 CLI 都可以在 设置 → Agent 管理 → 自定义 Agent 中添加

### 支持的 Agent

内置 Agent（Aion CLI / `aionrs`）始终可用，无需任何安装。下表中的 Agent 在其 CLI 位于 `PATH` 时会被自动检测到：

| Agent | CLI 命令 | 备注 |
|-------|----------|------|
| **内置 Agent（Aion CLI）** | 已内置 | ✅ 默认启用，无需安装 |
| **Claude Code** | `claude` | Anthropic |
| **Codex** | `codex` | OpenAI |
| **Qwen Code** | `qwen` | 阿里通义 |
| **Gemini CLI** | `gemini` | Google |
| **Cursor Agent** | `cursor-agent` | Cursor |
| **Snow CLI** | `snow` | Snow |
| **Kiro** | `kiro` | Kiro |
| **Hermes Agent** | `hermes` | Nous Research |
| **Goose** | `goose` | Block |
| **OpenCode** | `opencode` | OpenCode |
| **OpenClaw** | `openclaw` | OpenClaw（gateway 模式）|
| **Augment Code** | `auggie` | Augment |
| **CodeBuddy** | `codebuddy` | 腾讯 |
| **Kimi CLI** | `kimi` | 月之暗面 |
| **Factory Droid** | `droid` | Factory |
| **GitHub Copilot CLI** | `copilot` | GitHub |
| **Qoder CLI** | `qoder` | Qoder |
| **Mistral Vibe** | `vibe-acp` | Mistral |
| **Nanobot** | `nanobot` | Nanobot |

> 💡 新的 ACP 兼容 CLI 在持续接入中，每次 AionUi 发布都可能扩展支持范围 —— 以欢迎页实际显示的列表为准；也可以在 **设置 → Agent 管理 → 自定义 Agent** 自己添加。

### 多 Agent 模式 vs 内置 Agent 模式

| 维度 | 内置 Agent 模式 | 多 Agent 模式 |
|------|------------------|----------------|
| **安装要求** | 无 —— 随 AionUi 一起安装 | 你自己安装外部 CLI，AionUi 自动检测 |
| **架构** | AionUi 内置的 Aion CLI 引擎 + ACP | 外部 CLI 进程，通过 ACP 协议通信 |
| **功能集成** | 完整集成：图像生成、MCP 工具、多 Key 轮换、定时任务等 | 仅 Agent 自身功能，AionUi 只提供对话/文件 UI |
| **配置方式** | 一份 AionUi 配置全部覆盖 | 每个外部 CLI 自管认证与配置 |
| **适用场景** | 日常使用，享受完整 AionUi 功能 | 已经深度使用某款 CLI 的高级用户 |

---

## 🚀 第一步：安装你想用的 CLI

AionUi 不会帮你安装外部 CLI —— 想用哪个就照着**官方文档**装哪个。由于各家的包名和安装方式经常变化，本指南刻意指向上游官方资源，而不是抄一份很快会过期的命令。

| Agent | 安装入口 |
|-------|----------|
| **Claude Code** | <https://docs.anthropic.com/claude/claude-code> |
| **Codex** | <https://developers.openai.com/codex/cli/> |
| **Qwen Code** | <https://github.com/QwenLM/qwen-code> |
| **Gemini CLI** | <https://github.com/google-gemini/gemini-cli> |
| **Cursor Agent** | <https://docs.cursor.com/> |
| **Snow CLI** | <https://snowcli.dev/> |
| **Kiro** | <https://kiro.dev/> |
| **Hermes Agent** | <https://github.com/NousResearch/hermes-agent> |
| **Goose** | <https://github.com/block/goose> |
| **OpenCode** | <https://github.com/opencode-ai/opencode> |
| **OpenClaw** | <https://github.com/openclaw/openclaw> |
| **Augment Code** | <https://www.augmentcode.com/> |
| **CodeBuddy** | <https://github.com/Tencent/CodeBuddy> |
| **Kimi CLI** | <https://platform.moonshot.cn/> |
| **Factory Droid** | <https://www.factory.ai/> |
| **GitHub Copilot CLI** | <https://docs.github.com/zh/copilot/github-copilot-in-the-cli> |
| **Qoder CLI** | <https://qoder.com/> |
| **Mistral Vibe** | <https://github.com/mistralai/vibe-acp> |
| **Nanobot** | <https://github.com/nanobot-ai/nanobot> |

> 📌 安装完成后，请确保新开一个终端能直接运行该 CLI 命令（即位于 `PATH` 中）。macOS/Linux 用 `which <command>` 验证；Windows 用 `where <command>`。

> 🔐 每个 CLI 自己处理认证 —— 通常是 `claude login`、`qwen login`、设置 API Key 环境变量或 OAuth 登录。请按官方文档执行。

---

## 💬 第二步：在 AionUi 中使用多 Agent 模式

1. **打开 AionUi** —— 已安装的 Agent 会出现在欢迎页
2. **选择一个 Agent** —— 任意被检测到的 CLI，或者内置 Agent
3. **开始对话** —— 选择项目（工作目录），输入消息，发送
4. **审批权限** —— Agent 请求文件/工具访问时，AionUi 会弹出审批（可一次性或持久授权）
5. **随时切换** —— 每个会话绑定自己的 Agent，可同时开多个会话并行使用

![ACP 对话创建截图 - 显示 Agent 选择和对话创建](assets/Images/acp.jpg)

### 添加自定义 Agent

如果你的 CLI 支持 ACP，但没有被自动检测：

1. 打开 **设置 → Agent 管理 → 自定义 Agent**
2. 点击 **添加自定义 Agent**，填写显示名、命令、参数
3. 保存 —— 它会和自动检测到的 Agent 一起出现

---

## ❓ 常见问题

### Q：用 AionUi 必须装外部 CLI 吗？
**A**：不用。内置 Agent（Aion CLI / `aionrs`）已经在 AionUi 里，开箱即用。外部 CLI 只是锦上添花。

### Q：什么时候选多 Agent 模式？
**A**：当你已经付费/已登录某个特定的 CLI Agent（比如 Claude Code、Cursor），希望在 AionUi 的 GUI 里统一驱动它们时使用。其他场景下内置 Agent 才能享受最完整的集成体验。

### Q：怎么确认检测成功了？
**A**：打开 AionUi —— 欢迎页会列出所有检测到的 Agent。如果某个没出现，先在和登录 shell 一致的终端里跑 `which <command>`（Windows 用 `where`）确认它在 `PATH` 中，然后重启 AionUi。

### Q：CLI 装了但没出现？
**A**：常见原因：

1. CLI 装在了某个只有 shell 才知道的路径（如 `~/.local/bin`、nvm、asdf），AionUi 没继承到 —— 从全新终端启动 AionUi，或把二进制放到系统级路径
2. CLI 第一次需要登录之后才会启用 ACP —— 在终端里手动跑一次完成认证
3. 太旧版的 CLI 可能还没实现 ACP —— 升级到最新版

### Q：Agent 连上了但马上断开？
**A**：先看 CLI 自己的日志，并在 AionUi 之外（即终端里）确认它能正常运行。常见原因：网络限制、token 过期、版本太旧。

### Q：多 Agent 模式还能用 AionUi 哪些功能？
**A**：AionUi 始终提供：会话历史、项目（工作目录）管理、权限审批、文件预览、Cowork 协调。图像生成、内置 MCP 工具等 AionUi 自有能力只属于内置 Agent，不会自动套用到外部 CLI 上。

---

## 📚 相关文档

- [快速入门](Getting-Started-Chinese)
- [大模型配置](LLM-Configuration-Chinese)
- [图像生成配置](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)
- [助手配置](Assistant-Configuration-Guide-Chinese)
- [常见问题](FAQ-Chinese)

---

**需要帮助？**
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [完整文档](Home-Chinese)

*多 Agent 模式让你在一个 Cowork 窗口里驱动所有 CLI Agent。*
