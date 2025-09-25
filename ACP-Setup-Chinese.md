# 🤖 AionUi 多Agent模式配置教程

本教程将详细介绍如何在 AionUi 中配置和使用多Agent模式，包括 Claude Code、Qwen Code、CodeX、iFlow CLI 等外部 CLI 工具的集成。这些外部工具通过 ACP（Agent Communication Protocol）协议接入，实现统一的界面管理。

[English](ACP-Setup) | **[简体中文](ACP-Setup-Chinese)**

## 🎯 多Agent模式概览

多Agent模式是 AionUi 的核心功能之一，让你可以在统一的界面中使用不同的 AI 代理。这些外部 CLI 工具通过 ACP（Agent Communication Protocol）协议接入，具有以下特点：

- **统一界面管理**：所有代理都在同一个界面中操作
- **独立功能**：每个代理保持其原有的功能和特性
- **协议标准化**：通过 ACP 协议实现标准化的通信
- **灵活扩展**：支持接入更多符合 ACP 协议的 CLI 工具

### 重要说明

**多Agent模式 vs 内置 Gemini CLI**：
- **内置 Gemini CLI**：AionUi 中已内置，用户下载后默认使用的就是 Gemini CLI，支持所有配置功能
- **多Agent模式**：外部 CLI 工具，需要用户自己下载安装后，AionUi 才能识别并接入，目前功能相对简单
- **未来趋势**：未来将逐步开发一些能统一两者能力的功能，比如 MCP 统一管理

**选择建议**：
- **新用户**：建议先使用内置 Gemini CLI 模式，体验完整功能
- **专业用户**：如需特定 CLI 工具，可配置多Agent模式

> 💡 **详细对比**：下方表格提供了两种模式的详细对比，帮助您做出最佳选择。

### 支持的外部 Agent

| 代理 | CLI 命令 | 认证要求 | 状态 |
|------|----------|----------|------|
| **Claude Code** | `claude` | ✅ | ✅ 已支持 |
| **Qwen Code** | `qwen` | ✅ | ✅ 已支持 |
| **CodeX** | `codex` | ✅ | ✅ 已支持 |
| **iFlow CLI** | `iflow` | ✅ | ✅ 已支持 |
| **Gemini CLI** | 内置在 AionUi 中 | ✅ | ✅ 默认启用 |

### 多Agent模式 vs Gemini CLI 模式

| 特性 | Gemini CLI 模式 | 多Agent模式 |
|------|-----------------|--------------|
| **技术架构** | AionUi 内置 Agent，基于 Google Gemini CLI 改造 | 通过 ACP 协议集成外部 CLI 工具 |
| **功能完整性** | 完整功能（图像生成、工具调度、多 API Key 轮换等） | 目前相对简单，主要通过 GUI 管理对话和工作空间 |
| **安装要求** | **AionUi 内置，用户下载后默认使用** | **需要用户自己下载安装，AionUi 识别后接入** |
| **配置集成** | 直接享受 AionUi 的所有配置功能 | 目前无法直接使用 AionUi 的 LLM 配置、图像生成等内置功能 |
| **未来发展** | 功能相对固定 | 未来将逐步开发统一管理功能，如 MCP 统一管理等 |
| **适用场景** | 日常使用、完整 AI 功能体验 | 专业用户、特定 CLI 工具需求 |

---

## 🚀 第一步：安装 CLI 工具

在配置多Agent模式之前，你需要先安装相应的 CLI 工具。

### Claude Code 安装

1. **安装 Claude CLI**
   ```bash
   # 使用 npm 全局安装
   npm install -g @anthropic-ai/claude-code
   ```

2. **验证安装**
   ```bash
   claude --version
   ```

3. **认证配置**
   ```bash
   # 登录 Claude 账号
   claude login
   ```

> 📖 **官方文档**: [Claude Code GitHub](https://github.com/anthropics/claude-code)


### Qwen Code 安装

1. **安装 Qwen CLI**
   ```bash
   # 使用 npm 全局安装
   npm install -g @qwen-code/qwen-code
   ```

2. **验证安装**
   ```bash
   qwen --version
   ```

3. **认证配置**
   ```bash
   # 登录 Qwen 账号
   qwen login
   ```

> 📖 **官方文档**: [Qwen Code GitHub](https://github.com/QwenLM/qwen-code)


### CodeX 安装

1. **安装 CodeX CLI**
   ```bash
   # 使用 npm 全局安装
   npm install -g @openai/codex
   ```

2. **验证安装**
   ```bash
   # 检查版本
   codex --version
   ```

3. **认证配置**
   ```bash
   # 登录 OpenAI 账号
   codex login
   ```

> 📖 **官方文档**: [OpenAI Codex CLI](https://developers.openai.com/codex/cli/)


### iFlow CLI 安装

1. **安装 iFlow CLI**
   ```bash
   # 使用 npm 全局安装
   npm install -g @iflow-ai/iflow-cli
   ```

2. **验证安装**
   ```bash
   iflow --version
   ```

3. **认证配置**
   ```bash
   # 登录 iFlow 账号
   iflow login
   ```

> 📖 **官方文档**: [iFlow CLI GitHub](https://github.com/iflow-ai/iflow-cli)


---

## 💬 第二步：使用多Agent模式

### 创建多Agent对话

1. **选择代理**
   - 在欢迎界面选择要使用的外部 Agent
   - 系统会显示检测到的可用代理（通过 ACP 协议接入）

2. **创建对话**
   - 输入消息内容
   - 选择工作目录（可选）
   - 点击发送开始对话

![ACP 对话创建截图位置 - 显示代理选择和对话创建](assets/Images/ACP.png)

### 对话特性

1. **实时连接状态**
   - 显示代理连接状态
   - 自动重连机制
   - 连接错误提示

2. **权限管理**
   - CLI 工具会请求文件操作权限
   - 在 AionUi 中确认或拒绝权限请求
   - 支持一次性或永久授权

3. **工具调用**
   - 支持 CLI 工具的原生功能
   - 文件读写操作
   - 代码执行和调试

---


## ❓ 常见问题

### Q: 多Agent模式和 Gemini CLI 模式有什么区别？
**A**: 主要区别：
- **Gemini CLI 模式**: AionUi 内置的核心功能，用户下载后默认使用，支持图像生成、工具调度等完整功能
- **多Agent模式**: 需要用户自己安装外部 CLI 工具，AionUi 通过 ACP 协议识别后接入，目前功能相对简单，未来将开发 MCP 设置功能来增强集成

### Q: 什么时候选择多Agent模式？
**A**: 选择建议：
- **日常使用**: 推荐 Gemini CLI 模式，功能最完整，开箱即用
- **专业需求**: 如果需要特定 CLI 工具的功能（如 Claude Code、Qwen Code 等），可以选择多Agent模式
- **未来规划**: MCP 功能将让多Agent模式享受更多统一功能

### Q: 如何知道多Agent模式是否正常工作？
**A**: 检查方法：
- 在欢迎界面能看到代理选项
- 创建对话时能正常连接
- 发送消息能收到回复
- 权限请求能正常显示

### Q: 多Agent模式支持哪些功能？
**A**: 当前功能：
- 基本的对话功能
- 文件操作权限管理
- CLI 工具的原生功能
- 工作目录管理

## 🔧 故障排除

### Q: 多Agent模式检测不到？
**A**: 检查步骤：

1. **确认 CLI 工具已正确安装**
   ```bash
   # macOS/Linux
   which claude
   which qwen
   which iflow
   
   # Windows
   where claude
   where qwen
   where iflow
   ```

2. **验证 CLI 在系统 PATH 中**
   - 确保 CLI 工具在系统环境变量 PATH 中
   - 重启终端或命令行窗口

3. **检查 CLI 工具版本**
   ```bash
   claude --version
   qwen --version
   iflow --version
   ```

4. **重启 AionUi 重新检测**
   - AionUi 启动时会自动扫描系统 PATH
   - 检测已安装的外部 CLI 工具
   - 在欢迎界面显示可用的多Agent选项

### Q: 认证失败？
**A**: 解决方案：
1. 在终端中运行 `claude login` 或 `qwen login`
2. 完成 CLI 工具的认证流程
3. 重启 AionUi 重新连接

### Q: 连接超时？
**A**: 可能原因：
1. 网络连接问题
2. CLI 工具服务不可用
3. 防火墙阻止连接
4. CLI 工具版本过旧

### Q: 权限请求不显示？
**A**: 检查配置：
1. 确认多Agent模式已正确连接
2. 检查 AionUi 权限设置
3. 重启对话重新建立连接

---

## 📚 相关文档

- **快速入门**: [快速入门](Getting-Started-Chinese)
- **大模型配置**: [大模型配置](LLM-Configuration-Chinese)
- **图像生成配置**: [图像生成配置指南](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)
- **常见问题**: [常见问题](FAQ-Chinese)

---

**需要帮助？**
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [完整文档](Home-Chinese)

*ACP 代理让你在 AionUi 中享受多种 AI 工具的强大功能！*
