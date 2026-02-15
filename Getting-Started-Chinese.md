# 🚀 AionUi 快速入门指南

欢迎使用 AionUi - **免费开源的 Claude Cowork 替代方案**！本指南将帮助你在 5 分钟内完成安装、配置并开始使用 AionUi。AionUi 提供多 Agent 协作、自动化任务执行、工作流自动化和文件系统操作 - 全部集成在统一图形界面中。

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

## 🎯 第二步：首次启动配置

### 启动应用
安装完成后，启动 AionUi。首次启动时会看到欢迎界面：

![欢迎界面截图位置 - 显示主界面和模型选择](assets/Images/hello%20screen.png)

### 选择 AI 代理模式
您看到的默认界面就是 Gemini CLI 模式，这是 AionUi 的内置 Agent（用户下载后默认使用）。AionUi 还支持多Agent模式，包括外部 CLI 工具（需要用户自己下载安装），详细了解请参考 [多Agent模式配置教程](ACP-Setup-Chinese)。

---

## ⚙️ 第三步：配置认证信息

### 方式一：Google 账号登录（推荐）

1. **进入设置页面**
   - 点击左侧边栏的 "设置" 图标

2. **配置 Google 认证**
   - 在 "Gemini 设置" 页面
       - **网络代理设置**（如有需要）：
         - 如果有网络代理，建议将 VPN 挂在美国
         - 在代理设置中填入代理地址
       - 点击 "Google 登录" 按钮
       - 在弹出的浏览器窗口中完成 Google 账号登录
       - 登录成功后，界面会显示你的 Google 账号

   **💡 登录问题解决**：
   - **网络问题**：确保 VPN 挂在美国，填写代理地址
   - **Project ID 问题**：需要创建 Google Cloud Project，详见下方详细教程

![Google 登录配置截图位置 - 显示登录按钮和账号信息](assets/Images/login%20setting.png)

### 📋 Google Cloud Project ID 创建详细教程

如果遇到 Project ID 问题，请按照以下步骤创建 Google Cloud Project：

#### 步骤 1：访问 Google Cloud Console
1. 打开浏览器，访问 [Google Cloud Console](https://console.cloud.google.com/)
2. 使用你的 Google 账号登录

#### 步骤 2：创建新项目
1. 在页面顶部，点击项目选择器（显示当前项目名称的下拉菜单）
2. 点击 **"新建项目"** 按钮
3. 填写项目信息：
   - **项目名称**：输入一个描述性的名称（如 "AionUi-Gemini-Project"）
   - **组织**：选择你的组织（如果有）
   - **位置**：选择项目位置
4. 点击 **"创建"** 按钮

#### 步骤 3：获取 Project ID
1. 项目创建完成后，在项目选择器中可以看到新创建的项目
2. 点击项目名称进入项目详情页
3. 在项目信息卡片中，找到 **"项目 ID"**（格式类似：`my-project-123456`）
4. 复制这个 Project ID

#### 步骤 4：在 AionUi 中配置
1. 返回 AionUi 的 Gemini 设置页面
2. 在 Project ID 输入框中粘贴刚才复制的 Project ID
3. 点击保存配置

#### 步骤 5：启用必要的 API（可选）
为了确保功能完整，建议启用以下 API：
1. 在 Google Cloud Console 中，点击左侧菜单的 **"API 和服务"** > **"库"**
2. 搜索并启用：
   - **Generative Language API**
   - **AI Platform API**
   - **Vertex AI API**

**参考文档**：[Gemini CLI 认证文档](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/authentication.md#workspace-gca)

### 方式二：API Key 配置

如果你更喜欢使用 API Key，可以配置多个平台：

1. **进入模型设置**
   - 点击左侧边栏的 "设置" 图标
   - 选择 "大模型设置"

2. **添加平台**
   - 点击 "添加模型" 按钮
   - 选择平台类型（Gemini、OpenAI、ModelScope、OpenRouter 等）
   - 输入 API Key 和配置信息

![模型配置截图位置 - 显示平台选择和 API Key 输入](assets/Images/llm%20setting.png)

**详细配置方法**：查看 [大模型配置教程](LLM-Configuration-Chinese) 了解各平台的详细配置步骤。

---

## 💬 第四步：开始第一次对话

### 创建新对话
1. **返回主界面**
   - 点击左侧边栏的 "聊天" 图标

2. **选择模型**
   - 在输入框左下方选择要使用的 AI 模型
   - 如果是 Google 登录，会显示 "Gemini Google Auth" 选项

3. **输入消息**
   - 在输入框中输入你的问题或需求
   - 可以上传文件或选择工作目录
   
![对话界面截图位置 - 显示输入框、模型选择和发送按钮](assets/gifs/file-management/file-organization.gif)

### 示例对话
试试这些简单的对话：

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

## 🔧 第五步：基本功能体验

### 文件上传
- **拖拽上传**: 直接将文件拖拽到输入框
- **点击上传**: 点击 "+" 按钮选择文件或文件夹
- **支持格式**: 文本文件、图片、代码文件等

### 多会话管理
- **创建新会话**: 点击 "新建对话" 按钮
- **切换会话**: 在左侧会话列表中点击不同会话

### 工作目录关联
- **关联工作目录**: 点击输入框中的 "+" 号，在下拉选项中选择"打开文件夹"
- **工作空间显示**: 关联后会在会话右侧显示"workspace"区域，呈现目录树
- **文件选择**: 可以快速查看和选择文件至对话框
- **会话期间锁定**: 工作目录关联后，会话期间不允许修改

---

## ❓ 常见问题

### Q: 启动后看不到任何模型？
**A**: 请确保已完成认证配置：
- 使用 Google 登录，或
- 在 "大模型设置" 中添加至少一个平台的 API Key

### Q: 图像生成功能不工作？
**A**: 检查以下配置：
- 在 "工具配置" 中启用了图像生成
- 选择了支持图像生成的模型
- 参考 [图像生成配置指南](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)

### Q: 如何切换不同的 AI 模型？
**A**: 暂不支持模型切换，切换到各个 Agent 会自动使用它的默认模型：
- Gemini CLI 模式：使用配置的默认模型
- 多Agent模式：在欢迎页面选择不同的代理，每个代理使用其默认模型

### Q: 对话历史保存在哪里？
**A**: 所有对话都保存在本地：
- **macOS**: `~/Library/Application Support/AionUi/`
- **Windows**: `%APPDATA%/AionUi/`
- **Linux**: `~/.config/AionUi/`

---

## 🎉 恭喜！

你已经成功完成了 AionUi 的基本配置！现在可以：

- ✅ 使用 Gemini CLI 模式进行日常 AI 对话
- ✅ 上传文件让 AI 帮你分析处理
- ✅ 使用图像生成功能创建图片
- ✅ 管理多个对话会话

## 📚 下一步

- **深入学习**: 查看 [大模型配置教程](LLM-Configuration-Chinese)
- **高级功能**: 了解 [多Agent模式配置](ACP-Setup-Chinese)
- **实用案例**: 浏览 [应用案例库](Use-Cases-Overview-Chinese)
- **问题解决**: 参考 [常见问题解答](FAQ-Chinese)

---

**需要帮助？** 
- 📖 [完整文档](Home-Chinese)
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)

*让 AI 成为你的工作助手，让每一天都更轻松、更高效！*
