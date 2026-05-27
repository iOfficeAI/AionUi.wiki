# 🔌 AionUi MCP 配置教程

欢迎来到 AionUi 的 MCP（Model Context Protocol）配置教程！本教程将详细介绍如何在 AionUi 中配置和管理 MCP 服务，让您轻松扩展 AI 助手的功能。

[English](MCP-Configuration-Guide) | **[简体中文](MCP-Configuration-Guide-Chinese)**

## 🌟 什么是 MCP？

**MCP（Model Context Protocol）** 是一个开放标准，允许 AI 助手与外部工具和服务进行安全、结构化的通信。在 AionUi 中，MCP 让您能够：

- **扩展 AI 功能**：连接各种外部工具和服务
- **统一管理**：在一个界面中管理所有 MCP 服务
- **简化配置**：支持多种添加方式，降低配置难度
- **实时监控**：自动测试连接状态，确保服务可用

### MCP 的工作原理

```
AI 助手 ←→ MCP 协议 ←→ 外部工具/服务
```

MCP 作为中间层，让 AI 助手能够：
1. **发现工具**：自动识别可用的工具和功能
2. **调用服务**：安全地执行外部操作
3. **获取结果**：接收和处理服务返回的数据

---

## 🎯 MCP 在 AionUi 中的实现

### 核心特性

| 特性 | 描述 | 优势 |
|------|------|------|
| **统一管理界面** | 在设置中集中管理所有 MCP 服务 | 操作简单，一目了然 |
| **多种添加方式** | 支持 JSON 配置和一键导入 | 灵活适应不同需求 |
| **自动连接测试** | 添加后自动验证服务可用性 | 确保配置正确 |
| **批量操作** | 一键启用/禁用多个服务 | 提高管理效率 |
| **状态监控** | 实时显示连接状态和工具列表 | 便于故障排除 |

### 支持的传输方式

AionUi 目前支持以下 MCP 传输类型：

1. **`stdio`** —— 标准输入输出（最常用，用于本地 CLI 形态的 MCP 服务）
2. **`sse`** —— Server-Sent Events（远程，需要 `url`）
3. **`http`** —— 普通 HTTP（远程，需要 `url`）
4. **`streamable_http`** —— 可流式 HTTP（远程，需要 `url`）

> 💡 `stdio` 用 `command` + `args` + `env`；远程传输（`sse` / `http` / `streamable_http`）用 `url` + 可选 `headers`。

---

## 🚀 快速开始

### 前置条件

在开始配置 MCP 之前，请确保：

- ✅ AionUi 已正确安装并运行
- ✅ 已配置至少一个 AI 模型（Gemini、OpenAI 等）
- ✅ 了解基本的 JSON 配置格式（可选）

### 访问 MCP 管理界面

1. **打开 AionUi**
2. **进入设置页面**
   - 点击左侧边栏的 "设置" 图标
3. **选择工具设置**
   - 在设置页面中选择 "工具设置"
4. **找到 MCP 管理**
   - 在工具设置页面中找到 "MCP 管理" 部分

![MCP 设置入口界面](assets/Images/mcp%20setting%20entrance.png)

---

## 📋 配置方法详解

### 方法一：通过 JSON 配置添加

这是最灵活的配置方式，适合有经验的用户：

#### 步骤 1：准备 JSON 配置

MCP 服务的 JSON 配置遵循[标准 `mcpServers` 协议](https://modelcontextprotocol.io/)。示例：

**stdio（本地 CLI 服务）**

```json
{
  "mcpServers": {
    "filesystem": {
      "description": "本地文件系统访问",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/Documents"],
      "env": {
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

**远程（sse / http / streamable_http）**

```json
{
  "mcpServers": {
    "my-remote-server": {
      "description": "远程 MCP 服务",
      "type": "streamable_http",
      "url": "https://example.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

#### 步骤 2：添加服务

1. **点击添加按钮**
   - 在 MCP 管理界面点击 "添加 MCP 服务" 按钮
   - 选择 "通过 JSON 添加"

2. **输入配置**
   - 在弹出的对话框中粘贴 JSON 配置
   - 点击 "确认" 按钮

3. **自动测试**
   - AionUi 会自动测试连接
   - 成功连接的服务会显示绿色勾号

![JSON 配置添加界面](assets/Images/mcp%20import%20from%20JSON.png)

### 方法二：从 CLI 一键导入

如果您已经在 CLI 工具中配置了 MCP，可以使用一键导入功能：

#### 步骤 1：选择 CLI 工具

1. **点击添加按钮**
   - 在 MCP 管理界面点击 "添加 MCP 服务" 按钮
   - 选择 "从 CLI 导入"

2. **选择 CLI**
   - 在下拉菜单中选择想从哪个 CLI Agent 导入 MCP 配置 —— 下拉列出所有 AionUi 已检测到的 Agent（内置 Aion CLI、Claude Code、Qwen Code、Codex、Gemini CLI、Cursor 等）

#### 步骤 2：导入配置

1. **点击导入按钮**
   - 选择 CLI 后，点击 "从 CLI 导入" 按钮
   - AionUi 会自动读取 CLI 的 MCP 配置

2. **确认导入**
   - 查看导入的服务列表
   - 点击 "保存" 完成导入

![CLI 一键导入界面](assets/Images/MCP%20import%20form%20CLI.png)

---

## ⚙️ 服务管理

### 查看服务状态

在 MCP 管理界面中，每个服务都会显示：

- **服务名称**：MCP 服务的标识
- **连接状态**：
  - ✅ **已连接**：服务正常运行
  - ❌ **连接失败**：服务不可用
  - 🔄 **测试中**：正在测试连接
  - ⚪ **未连接**：服务未启动
- **工具列表**：点击展开查看可用工具

### 管理操作

#### 启用/禁用服务

1. **切换开关**
   - 点击服务右侧的开关按钮
   - 启用后，AionUi 会把该服务同步到本机已检测到的所有 CLI Agent

2. **查看同步状态**
   - 启用成功后，已成功同步的 CLI Agent 图标会显示在服务名称旁

#### 测试连接

1. **手动测试**
   - 点击服务右侧的刷新按钮
   - 重新测试服务连接状态

2. **查看结果**
   - 测试完成后会更新状态图标
   - 失败时会显示错误信息

#### 编辑服务

1. **进入编辑模式**
   - 点击服务右侧的编辑按钮
   - 修改服务配置

2. **保存更改**
   - 修改完成后点击保存
   - 系统会自动重新测试连接

#### 删除服务

1. **确认删除**
   - 点击服务右侧的删除按钮
   - 在确认对话框中点击 "确认"

2. **清理同步**
   - 删除后会自动从所有 CLI 工具中移除
   - 确保配置的一致性

---

## 🛠️ 使用示例

### 示例 1：文件管理工具

配置文件系统 MCP 服务后，您可以：

```
用户：帮我整理一下桌面上的文件
AI：我来帮您整理桌面文件。让我先查看一下桌面上的文件...

[调用 filesystem MCP]
- 扫描桌面目录
- 按文件类型分类
- 创建整理后的文件夹结构
- 移动文件到对应文件夹

整理完成！我已经将桌面文件按类型分类整理好了。
```

### 示例 2：浏览器自动化

配置 Chrome DevTools MCP 后，您可以：

```
用户：帮我打开 GitHub 并搜索 AionUi 项目
AI：我来帮您打开 GitHub 并搜索 AionUi 项目。

[调用 chrome-devtools MCP]
- 打开 Chrome 浏览器
- 导航到 GitHub.com
- 在搜索框中输入 "AionUi"
- 执行搜索操作

搜索完成！我已经为您打开了 GitHub 并搜索了 AionUi 项目。
```

### 示例 3：Git 操作

配置 Git MCP 服务后，您可以：

```
用户：帮我查看当前项目的提交历史
AI：我来帮您查看项目的提交历史。

[调用 git MCP]
- 连接到 Git 仓库
- 获取提交历史记录
- 格式化输出提交信息

提交历史：
commit abc123 - 修复登录功能 (2024-01-15)
commit def456 - 添加用户管理模块 (2024-01-14)
commit ghi789 - 初始化项目 (2024-01-13)
```

### 示例 4：内存管理

配置内存 MCP 服务后，您可以：

```
用户：帮我记住这个重要信息：项目截止日期是下周五
AI：我来帮您记住这个重要信息。

[调用 memory MCP]
- 存储重要信息到内存
- 设置提醒标签
- 确认保存成功

信息已保存！我已经记住了"项目截止日期是下周五"这个重要信息。
```

---

## 🔧 故障排除

### 常见问题及解决方案

#### 1. 服务连接失败

**问题**：MCP 服务显示红色叉号，无法连接

**可能原因**：
- 命令路径不正确
- 依赖包未安装
- 网络连接问题
- 权限不足

**解决方案**：
1. **检查命令**：确认 `command` 和 `args` 配置正确
2. **安装依赖**：运行 `npm install -g 包名` 安装所需包
3. **检查网络**：确保网络连接正常
4. **权限检查**：确保有足够的系统权限

#### 2. 工具列表为空

**问题**：服务连接成功，但工具列表为空

**可能原因**：
- MCP 服务未正确实现工具接口
- 服务版本不兼容
- 配置参数缺失

**解决方案**：
1. **检查服务**：确认 MCP 服务实现正确
2. **更新版本**：使用最新版本的服务
3. **完善配置**：添加必要的环境变量

#### 3. CLI 同步失败

**问题**：服务在 AionUi 中正常，但 CLI 工具无法使用

**可能原因**：
- CLI 工具版本过旧
- 配置格式不兼容
- CLI 工具未正确安装

**解决方案**：
1. **更新 CLI**：升级到最新版本
2. **重新同步**：禁用后重新启用服务
3. **检查安装**：确认 CLI 工具正确安装

---

## 🔗 相关资源

### 官方文档

- **[MCP 官方规范](https://modelcontextprotocol.io/)** - MCP 协议的官方文档
- **[AionUi GitHub](https://github.com/iOfficeAI/AionUi)** - AionUi 项目主页
- **[MCP 服务器列表](https://github.com/modelcontextprotocol/servers)** - 官方 MCP 服务器

### 社区资源

- **[GitHub 讨论](https://github.com/iOfficeAI/AionUi/discussions)** - 社区讨论和问题反馈
- **[问题报告](https://github.com/iOfficeAI/AionUi/issues)** - 报告 Bug 和功能请求
- **[更新日志](https://github.com/iOfficeAI/AionUi/releases)** - 查看最新版本和更新

### 学习资源

- **[快速开始指南](Getting-Started-Chinese)** - AionUi 基础配置
- **[大模型配置](LLM-Configuration-Chinese)** - AI 模型配置教程
- **[多Agent模式配置](ACP-Setup-Chinese)** - CLI 工具集成教程
- **[常见问题](FAQ-Chinese)** - 问题解答和故障排除

---

**开始您的 MCP 之旅，让 AI 助手变得更加强大！** 🚀
