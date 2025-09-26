# ⚙️ AionUi 大模型配置教程

本教程将详细介绍如何在 AionUi 中配置各种大语言模型，包括 Gemini、OpenAI、ModelScope、OpenRouter 等平台，以及多 API Key 轮换等高级功能。

[English](LLM-Configuration) | **[简体中文](LLM-Configuration-Chinese)**

## 🎯 配置概览

AionUi 支持多种大模型平台，每种平台都有不同的配置方式：

| 平台 | 认证方式 | 多 Key 支持 | 特殊功能 |
|------|----------|-------------|----------|
| **Gemini** | API Key / Google 登录 | ✅ | 图像生成、工具调用 |
| **OpenAI** | API Key | ✅ | 函数调用、图像生成 |
| **ModelScope** | API Key | ✅ | 中文优化 |
| **OpenRouter** | API Key | ✅ | 多模型聚合 |
| **自定义平台** | API Key | ✅ | OpenAI 兼容接口 |

---

## 🌟 方式一：Google 账号登录（推荐）

### 优势
- **无需 API Key**: 直接使用 Google 账号登录
- **自动更新**: Token 自动刷新，无需手动维护
- **安全可靠**: 使用 OAuth 2.0 标准认证
- **功能完整**: 支持所有 Gemini 功能

### 配置步骤

1. **进入 Gemini 设置**
   - 点击左侧边栏的 "设置" 图标
   - 选择 "Gemini 设置"

2. **Google 登录**
   - 点击 "Google 登录" 按钮
   - 在弹出的浏览器窗口中完成 Google 账号登录
   - 授权 AionUi 访问你的 Google 账号

![Google 登录配置截图位置 - 显示登录按钮和授权页面](assets/Images/login%20before.png)

3. **验证登录状态**
   - 登录成功后，界面会显示你的 Google 账号信息
   - 可以点击 "退出登录" 按钮切换账号

![Google 账号状态截图位置 - 显示已登录的账号信息](assets/Images/login%20setting.png)

### 常见登录问题

如果 Google 登录遇到问题，请尝试以下解决方案：

#### 1. 网络问题
- **VPN 设置**：建议将 VPN 挂在美国地区
- **代理配置**：在 Gemini 设置中填写代理地址
- **网络检查**：确保网络连接稳定，可以正常访问 Google 服务

#### 2. Cloud Project ID 问题
- **注册项目**：需要创建 Google Cloud Project，详见下方详细教程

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

---

## 🔑 方式二：API Key 配置

![LLM 配置界面截图位置 - 显示模型配置和平台选择](assets/Images/model%20setting.png)

### Gemini 平台配置

1. **获取 Gemini API Key**
   - 访问 [Google AI Studio](https://aistudio.google.com/)
   - 使用 Google 账号登录
   - 在 "API Keys" 页面创建新的 API Key

2. **在 AionUi 中配置**
   - 点击左侧边栏的 "设置" 图标
   - 选择 "大模型设置"
   - 点击 "添加模型" 按钮
   - 选择平台：**Gemini**
   - 输入 API Key
   - 系统会自动获取可用的模型列表


### 自定义平台配置

1. **获取 API Key**
   - 访问对应平台的 API Key 管理页面
   - 登录账号并创建新的 API Key
   - 复制 API Key 备用

2. **在 AionUi 中配置**
   - 选择平台：**自定义平台**
   - 输入对应的 Base URL
   - 输入 API Key
   - 选择要使用的模型

**常用平台 Base URL**：
- **OpenAI**: `https://api.openai.com/v1`
- **Anthropic**: `https://api.anthropic.com/v1`
- **xAI**: `https://api.x.ai/v1`
- **DeepSeek**: `https://api.deepseek.com`
- **Moonshot**: `https://api.moonshot.cn/v1`
- **Zhipu**: `https://open.bigmodel.cn/api/paas/v4`


### ModelScope 平台配置

1. **获取 ModelScope API Key**
   - 访问 [ModelScope](https://modelscope.cn/my/myaccesstoken)
   - 登录阿里云账号
   - 创建访问令牌

2. **在 AionUi 中配置**
   - 选择平台：**ModelScope**
   - Base URL: `https://api-inference.modelscope.cn/v1`
   - 输入 ModelScope API Key
   - 选择模型（如 qwen-turbo、qwen-plus 等）


### OpenRouter 平台配置

1. **获取 OpenRouter API Key**
   - 访问 [OpenRouter](https://openrouter.ai/keys)
   - 注册 OpenRouter 账号
   - 创建 API Key

2. **在 AionUi 中配置**
   - 选择平台：**OpenRouter**
   - Base URL: `https://openrouter.ai/api/v1`
   - 输入 OpenRouter API Key
   - 选择模型（支持多种开源和商业模型）


---

## 🔄 多 API Key 轮换配置

### 功能说明
AionUi 支持多 API Key 自动轮换，提高服务可靠性和可用性：

- **自动轮换**: 当某个 API Key 遇到错误时自动切换到下一个
- **智能黑名单**: 失败的 Key 会被临时黑名单 90 秒
- **错误恢复**: 黑名单过期后自动恢复使用
- **负载均衡**: 随机选择起始 Key，分散请求压力

### 配置方法

1. **在 API Key 字段中输入多个 Key**
   ```
   sk-xxx1,sk-xxx2,sk-xxx3
   ```
   或使用换行分隔：
   ```
   sk-xxx1
   sk-xxx2
   sk-xxx3
   ```

2. **支持的平台**
   - ✅ **Gemini**: 支持多 Key 轮换
   - ✅ **OpenAI**: 支持多 Key 轮换
   - ❌ **ModelScope**: 暂不支持
   - ❌ **OpenRouter**: 暂不支持

![多 API Key 配置截图位置 - 显示多个 Key 的输入格式](assets/Images/multi-key.png)

### 轮换机制详解

1. **错误检测**
   - 检测到 401（认证失败）、429（限流）、503（服务不可用）等错误
   - 自动将当前 Key 加入黑名单

2. **自动切换**
   - 从可用 Key 列表中随机选择下一个
   - 更新环境变量，重新初始化客户端

3. **黑名单管理**
   - 失败的 Key 被黑名单 90 秒
   - 黑名单过期后自动恢复使用
   - 避免频繁切换导致的性能问题

---

## ❓ 常见问题

### Q: 如何知道配置是否成功？
**A**: 检查方法：
- 在模型列表中能看到配置的平台和模型
- 在对话界面能选择到配置的模型
- 发送消息能正常收到回复

### Q: 多 API Key 轮换不工作？
**A**: 检查要点：
- 确保 Key 格式正确（逗号或换行分隔）
- 检查平台是否支持多 Key（目前仅 Gemini 和 OpenAI 支持）
- 查看控制台日志了解轮换状态

### Q: 模型列表为空或加载失败？
**A**: 可能原因：
- API Key 无效或过期
- Base URL 配置错误
- 网络连接问题
- 平台服务暂时不可用

### Q: 如何切换不同的模型？
**A**: 切换方法：
- 在开始新对话时选择不同的模型
- 当前对话过程中暂时不支持切换模型
- 系统会记住你的选择偏好

### Q: 配置的模型在对话中看不到？
**A**: 检查配置：
- 确保模型支持 `function_calling` 能力
- 重新保存配置并重启应用

---

## 📚 相关文档

- **快速入门**: [快速入门指南](Getting-Started-Chinese)
- **图像生成配置**: [图像生成配置指南](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)
- **多Agent模式配置**: [多Agent模式配置](ACP-Setup-Chinese)
- **常见问题**: [常见问题](FAQ-Chinese)

---

**需要帮助？**
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [完整文档](Home-Chinese)

*配置完成后，你就可以享受多平台、多模型的 AI 体验了！*
