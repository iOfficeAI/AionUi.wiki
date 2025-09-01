# OpenRouter 接入与生图配置（Gemini 2.5 Flash Image Preview)

> 本文将引导你：
> 1) 获取并绑定 OpenRouter API Key 到 AionUi；
> 2) 在生图工具中启用免费的 Gemini 2.5 Flash Image Preview 模型，实现自由调度生图能力。

[English](OpenRouter-Setup-and-Image-Generation) | **[简体中文](OpenRouter接入与生图配置)**

---

## 一、获取 OpenRouter API Key

1. 访问 `https://openrouter.ai/`，使用 Google / GitHub / 邮箱注册并登录。
2. 打开 Keys 页面：`https://openrouter.ai/keys`。
3. 点击「Create Key」，给密钥起名（如「AionUi」），创建后复制保存（只显示一次）。

![创建 API Key 示例](assets/Images/open%20router%20create%20key.jpeg)

提示：请妥善保管你的 API Key，不要在公共场合泄露。

---

## 二、在 AionUi 绑定 OpenRouter

1. 打开 AionUi → 设置 → 大模型设置。
2. 新增模型，平台选择「OpenRouter」。
3. 将上一步复制的 API Key 粘贴进密钥输入框，保存。

![配置大模型示例](assets/Images/configure%20llm.png)

---

## 三、配置免费生图模型（Gemini 2.5 Flash Image Preview）

1. 确认已完成「二、绑定 OpenRouter」。
2. **自动配置**：当前版本的 AionUi 会自动识别你是否已配置好 OpenRouter，如果配置完成，系统会自动选择 `google/gemini-2.5-flash-image-preview:free` 并开启生图工具。
3. **手动配置**（可选）：如需手动调整，可打开 AionUi → 设置 → 工具配置 → 生图工具，在模型选择处选择：
   - 推荐选择：`google/gemini-2.5-flash-image-preview:free`
   - 若需要其他模型，可选择带有 image / image preview 能力且标注 free 的 Gemini 2.5 Flash 变体。
4. 配置完成后，AionUi 会根据对话意图自由调度生图工具调用该模型。

![设置工具大模型示例](assets/Images/set%20tool%20llm.png)

---

## 四、验证是否配置成功

- 回到聊天，选择支持工具调用的大模型（如 Gemini 2.5 pro）开启新会话。
- 输入「你有哪些工具？」应能看到包含 `image-generation` 的工具列表。
  ![工具列表示例](assets/Images/tool%20check.png)
- 尝试下发一个简单生图指令，例如：「生成一张 1024×1024 的蓝色霓虹赛博朋克城市夜景」以验证。
  ![生图测试示例](assets/Images/image%20generation%20test.png)

---

## 五、常见问题

- 没有看到免费模型？
  - 打开 `https://openrouter.ai/models` 搜索 Gemini 2.5 Flash Image / Image Preview，选择标注为 free 的条目。
- 额度或限流问题？
  - 请求频率限制：每分钟最多 20 次请求。
  - 每日请求数量限制：
    - 购买积分少于 10 美元的用户：每天最多 50 次免费模型请求。
    - 购买积分达到或超过 10 美元的用户：每天的限制提高到 1000 次请求。
  - 如果触发限流，请稍后再试，或更换其他免费/付费模型。

---

参考：
- OpenRouter 官网与 Keys 页面：`https://openrouter.ai/` `https://openrouter.ai/keys`
- 模型列表：`https://openrouter.ai/models`
