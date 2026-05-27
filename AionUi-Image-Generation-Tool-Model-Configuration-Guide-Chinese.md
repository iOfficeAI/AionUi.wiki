# 🎨 AionUi 图像生成工具 —— 模型配置指南

本指南介绍如何启用 AionUi 的图像生成工具并选择后端模型。AionUi 支持多个平台来驱动图像生成 —— 既支持 **Chat Completion 风格**（Gemini、OpenRouter），也支持 **专用 Images API**（OpenAI、Stability AI、DashScope、Together AI）。

[English](AionUi-Image-Generation-Tool-Model-Configuration-Guide) | **[简体中文](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)**

---

## 🎯 工作原理

AionUi 的图像工具支持两种 API 形态，会自动把每个平台路由到正确的适配器：

| 形态 | 使用平台 | 接口 |
|------|----------|------|
| **Chat Completion（多模态）** | Gemini、Gemini (Vertex AI)、OpenRouter、AntigravityTools | OpenAI 兼容的 `/v1/chat/completions`，返回图片片段 |
| **专用 Images API** | OpenAI、Stability AI、阿里 DashScope、Together AI | `/v1/images/*`，返回 `b64_json` |

只有 AionUi **允许列表（allowlist）**认可的模型才会出现在选择器里 —— 这避免不小心选到纯文本模型。允许列表会同时校验平台（或 base URL）和模型名模式（`image`、`dall-e`、`flux`、`stable`、`sd<n>`、`wanx`、`imagen`、`banana`、`imagine` 等）。

> 💡 如果你的平台还没有任何允许列表里的图像模型，AionUi 会自动注入一个合理的默认模型（详见下方），让功能开箱即用。

---

## 🚀 推荐路径：Gemini

最快、最便宜、最简单。

### 1. 获取 Gemini API Key

1. 访问 <https://aistudio.google.com/>
2. 用 Google 账号登录
3. 创建新的 API Key

### 2. 在 AionUi 添加 Gemini

1. **设置 → 模型 → 添加模型**
2. 选择 **Gemini**
3. 粘贴 API Key，保存

![配置大模型示例](assets/Images/configure%20llm.png)

### 3. 启用图像工具

1. **设置 → 工具 → 图像生成**
2. 打开开关
3. 在模型下拉里选 `gemini-2.5-flash-image-preview`（如果 Gemini 没配其他图像模型，会自动注入这个）
4. 保存

![设置工具大模型示例](assets/Images/set%20tool%20llm.png)

---

## 🌐 OpenRouter

OpenRouter 聚合了多家图像生成模型。大部分需要付费；AionUi 会自动加上一个免费的 Gemini 选项作为兜底。

### 1. 获取 OpenRouter Key

1. 在 <https://openrouter.ai/> 登录
2. 在 <https://openrouter.ai/keys> 创建 Key，复制保存（只显示一次）

![创建 OpenRouter API Key 示例](assets/Images/open%20router%20create%20key.jpeg)

### 2. 在 AionUi 添加 OpenRouter

1. **设置 → 模型 → 添加模型**
2. 选 **OpenRouter**，粘 Key，保存

### 3. 选图像模型

1. **设置 → 工具 → 图像生成**
2. 在下拉里选任意允许列表中的 OpenRouter 模型
3. 默认兜底：`google/gemini-2.5-flash-image-preview`（免费）

> 💸 OpenRouter 上除 Gemini 外的图像模型大都付费，下单前请在 OpenRouter 上确认价格。

---

## 🔌 其他支持的平台

操作方式一样：先在 **设置 → 模型** 添加平台，再到 **设置 → 工具 → 图像生成** 选模型。

| 平台 | API 形态 | 模型名识别模式 | 备注 |
|------|----------|----------------|------|
| **Gemini** | Chat | `*-image-*`、`gemini-*image*` | 默认：`gemini-2.5-flash-image-preview` |
| **Gemini (Vertex AI)** | Chat | 同 Gemini | 企业版 |
| **OpenRouter** | Chat | `image`、`dall-e`、`flux`、`stable` 等 | 默认：`google/gemini-2.5-flash-image-preview` |
| **AntigravityTools** | Chat | 支持图像的模型 | 默认：`gemini-3-pro-image-1x1` |
| **OpenAI** | Images API | `gpt-image-*`、`dall-e-*` | 需 Images API 权限 |
| **Stability AI** | Images API | `stable-*`、`sd<n>`、`ultra`、`core` | 需 Stability Key |
| **阿里 DashScope** | Images API | `wanx-*`、`image-*` | 需 DashScope Key |
| **Together AI** | Images API | `flux-*` | 需 Together Key |

---

## ✅ 验证配置

1. 用任意支持工具调用的模型开一个会话
2. 输入"你有哪些工具？" —— 工具列表中应出现 `image-generation`

   ![工具列表示例](assets/Images/tool%20check.png)

3. 试一句生图指令，例如：

   > 生成一张 1024×1024 的蓝色霓虹赛博朋克城市夜景

   ![生图测试示例](assets/Images/image%20generation%20test.png)

---

## ❓ 常见问题

### Q：哪个模型免费体验最好？
**A**：`gemini-2.5-flash-image-preview` —— 速度快，有 Gemini API Key 即可免费用，质量也不错。

### Q：我加了模型但选择器里没看到？
**A**：AionUi 只列出允许列表里的图像模型。可能是模型名不匹配模式（`image`、`flux`、`dall-e`、`stable`、`sd<n>`、`wanx` 等），或者平台/base URL 不在识别范围。可以把模型名改得带上识别关键词，或换用上方支持的平台。

### Q：工具列表里没有 `image-generation`？
**A**：检查（1）**设置 → 工具** 里图像生成开关是否打开，（2）模型是否已选并保存，（3）保存后是否新开了一个会话。

### Q：API Key 无效？
**A**：检查 Key 是否完整复制（无空格），平台账号是否有效，必要的额度/付费设置是否开通。

### Q：生成中途失败？
**A**：通常是网络超时、token 过期或上游平台配额不足。去对应平台后台看一下。

### Q：怎么换图像生成的模型？
**A**：**设置 → 工具 → 图像生成 → 模型** —— 下拉会列出所有已配置平台中的允许列表模型。

---

## 🔗 参考链接

- OpenRouter：<https://openrouter.ai/> · 模型列表 <https://openrouter.ai/models>
- Google AI Studio：<https://aistudio.google.com/>
- Stability AI：<https://platform.stability.ai/>
- 阿里 DashScope：<https://dashscope.console.aliyun.com/>
- Together AI：<https://www.together.ai/>

---

**需要帮助？**
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [完整文档](Home-Chinese)
