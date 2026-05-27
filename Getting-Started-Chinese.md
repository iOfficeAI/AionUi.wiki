# 🚀 AionUi 快速入门指南

欢迎使用 AionUi —— **免费开源的 Cowork 应用，内置 AI Agent**。本指南帮助你在 5 分钟内完成安装与首次配置。AionUi 内置完整的 AI Agent 引擎，安装即用 —— 不需要安装 CLI 工具，也不需要复杂配置。

[English](Getting-Started) | **[简体中文](Getting-Started-Chinese)**

## 📥 第一步：下载安装

### 系统要求
- **macOS**: macOS 10.14 或更高版本
- **Windows**: Windows 10 或更高版本
- **Linux**: Ubuntu 18.04+ 或其他主流发行版
- **内存**: 至少 4GB RAM
- **存储**: 至少 500MB 可用空间

### 下载方式

#### 方式一：Homebrew 安装（macOS 推荐）
```bash
brew install aionui
```

#### 方式二：手动下载安装
1. 访问 [AionUi GitHub Releases](https://github.com/iOfficeAI/AionUi/releases)
2. 选择适合你操作系统的版本：
   - **macOS**: 下载 `.dmg` 文件（Apple Silicon 或 Intel）
   - **Windows**: 下载 `.exe` 安装包
   - **Linux**: 下载 `.deb` 或 `.AppImage` 文件

### 安装步骤
- **macOS (Homebrew)**: 运行 `brew install aionui` 即可自动完成安装
- **macOS (手动)**: 双击 `.dmg` 文件，将 AionUi 拖拽到 Applications 文件夹
- **Windows**: 运行 `.exe` 安装包，按提示完成安装
- **Linux**: 使用包管理器安装 `.deb` 文件，或直接运行 `.AppImage`

---

## 🎯 第二步：首次启动

安装完成后启动 AionUi，你会看到欢迎界面：

![欢迎界面 - 主界面与 Agent 选择](assets/Images/hello%20screen.png)

默认使用的是 AionUi 的**内置 Agent**，开箱即用。如果你已经安装了 CLI Agent（Claude Code、Codex、Qwen Code 等），AionUi 会自动识别并把它们一起接入，让你在统一界面中和多个 Agent 协作。详见 [多 Agent 模式配置](ACP-Setup-Chinese)。

---

## ⚙️ 第三步：添加模型

内置 Agent 需要至少一个模型提供方才能开始对话。在 **设置 → 模型** 中添加 API Key：

1. 点击左侧边栏的 **设置** 图标
2. 打开 **模型** 页面
3. 点击 **添加模型**，选择平台 —— 支持 Gemini、OpenAI、Anthropic、ModelScope、OpenRouter、DeepSeek 等
4. 粘贴 API Key 并保存

![模型配置 - 平台选择与 API Key 输入](assets/Images/llm%20setting.png)

> **多 Key 自动轮询**：可以一次粘贴多个 API Key（每行一个），AionUi 会自动轮询并跳过失效 Key。完整的平台列表和配置技巧见 [大模型配置教程](LLM-Configuration-Chinese)。

**已经在用 CLI Agent？** 如果你机器上已安装 Claude Code、Codex、Qwen Code 或其他支持的 CLI，AionUi 会自动通过 ACP（Agent Client Protocol）接入。打开欢迎页直接选择识别到的 Agent 即可 —— 无需额外配置。支持的 CLI 列表见 [多 Agent 模式配置](ACP-Setup-Chinese)。

---

## 💬 第四步：开始第一次对话

### 创建新对话
1. 点击左侧边栏的 **聊天** 图标
2. **选择 Agent** —— 内置 Agent（默认）或欢迎页上识别到的任意 CLI Agent
3. **选择模型** —— 输入框左下方的模型选择器（每个 Agent 有各自的可用模型列表）
4. **输入消息** 后发送

![对话界面 - 输入框、模型选择、发送按钮](assets/gifs/file-management/file-organization.gif)

### 试试这些提示词

```
你好，请介绍一下你自己
```

```
帮我写一个 Python 函数来计算斐波那契数列
```

```
请帮我分析这个文件的内容
```

---

## 🔧 第五步：核心功能

### 文件上传
- **拖拽上传**：直接将文件拖到输入框
- **从磁盘选择**：点击输入框中的 **+** 按钮选择文件或文件夹
- **支持格式**：文本、图片、代码、PDF、Office 文档等

### 多会话管理
- **新建会话**：点击 **新建对话**
- **切换会话**：在左侧历史列表中选择 —— 每个会话独立记忆

### 项目（工作目录）
- **打开项目**：点击输入框中的 **+** 按钮，选择 **打开文件夹**
- **项目面板**：打开后，右侧出现 **项目** 面板，呈现目录树
- **快速选文件**：可在面板中浏览并把文件附加到对话中
- **会话期间锁定**：项目文件夹一旦关联，会话期间无法更改 —— 需要切换文件夹时请新建会话

---

## ❓ 常见问题

### Q: 启动后看不到任何模型？
**A**: 打开 **设置 → 模型** 添加至少一个平台的 API Key；或者如果机器上已安装 CLI Agent（Claude Code、Codex、Qwen Code 等），AionUi 会在欢迎页自动识别。

### Q: 图像生成功能不工作？
**A**: 检查以下配置：
- 在 **设置 → 工具** 中已启用图像生成
- 已选择支持图像生成的模型
- 参考 [图像生成配置指南](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)

### Q: 如何切换不同的 AI 模型？
**A**: 使用 **输入框左下方的模型选择器**。每个 Agent（内置、Claude Code、Codex、Qwen Code 等）有各自的可用模型列表 —— 在欢迎页切换 Agent 时，模型列表也会随之切换。

### Q: 对话历史保存在哪里？
**A**: 全部保存在本地：
- **macOS**: `~/Library/Application Support/AionUi/`
- **Windows**: `%APPDATA%/AionUi/`
- **Linux**: `~/.config/AionUi/`

---

## 🎉 完成！

AionUi 的基础配置已完成。现在你可以：

- ✅ 使用内置 Agent 进行日常 AI 对话
- ✅ 上传文件和文件夹让 AI 分析处理
- ✅ 生成和编辑图像
- ✅ 同时管理多个独立对话

## 📚 下一步

- **平台详情**：[大模型配置教程](LLM-Configuration-Chinese)
- **接入你的 CLI Agent**：[多 Agent 模式配置](ACP-Setup-Chinese)
- **真实场景**：[应用案例库](Use-Cases-Overview-Chinese)
- **问题排查**：[常见问题解答](FAQ-Chinese)

---

**需要帮助？**
- 📖 [完整文档](Home-Chinese)
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)

*让 AI 与你并肩协作，让每一天都更轻松、更高效。*
