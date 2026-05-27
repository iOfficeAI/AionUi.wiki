# 🎨 AionUi Image Generation Tool — Model Configuration Guide

This guide shows how to enable AionUi's image generation tool and pick a backend model. AionUi can drive image generation through several platforms — both **chat-completion-style** (Gemini, OpenRouter) and **dedicated images APIs** (OpenAI, Stability AI, DashScope, Together AI).

**[English](AionUi-Image-Generation-Tool-Model-Configuration-Guide)** | [简体中文](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese)

---

## 🎯 How it works

AionUi's image tool supports two API shapes and routes each provider to the right adapter automatically:

| Shape | Used by | Endpoint |
|-------|---------|----------|
| **Chat Completion (multimodal)** | Gemini, Gemini (Vertex AI), OpenRouter, AntigravityTools | OpenAI-compatible `/v1/chat/completions` returning image parts |
| **Dedicated Images API** | OpenAI, Stability AI, Alibaba DashScope, Together AI | `/v1/images/*` returning `b64_json` |

Only models that AionUi's **allowlist** recognizes will appear in the picker — this prevents accidentally selecting a text-only model. The allowlist matches both the platform (or base URL) and the model name pattern (`image`, `dall-e`, `flux`, `stable`, `sd<n>`, `wanx`, `imagen`, `banana`, `imagine`, etc.).

> 💡 If your platform has no allowlisted image model yet, AionUi auto-injects a sensible default (see below) so the feature still works out of the box.

---

## 🚀 Recommended path: Gemini

The fastest, cheapest, and easiest setup.

### 1. Get a Gemini API Key

1. Visit <https://aistudio.google.com/>
2. Sign in with your Google account
3. Create a new API Key

### 2. Add Gemini to AionUi

1. **Settings → Models → Add Model**
2. Select **Gemini**
3. Paste your API Key, save

![Configure LLM example](assets/Images/configure%20llm.png)

### 3. Enable the image tool

1. **Settings → Tools → Image Generation**
2. Toggle on
3. From the model dropdown pick `gemini-2.5-flash-image-preview` (auto-injected if Gemini has no other image model in your config)
4. Save

![Set tool LLM example](assets/Images/set%20tool%20llm.png)

---

## 🌐 OpenRouter

OpenRouter aggregates many image-gen models. Most are paid; AionUi auto-adds a free Gemini option as a fallback.

### 1. Get an OpenRouter key

1. Sign in at <https://openrouter.ai/>
2. Create a key at <https://openrouter.ai/keys> — copy it (shown only once)

![Create OpenRouter API Key](assets/Images/open%20router%20create%20key.jpeg)

### 2. Add OpenRouter to AionUi

1. **Settings → Models → Add Model**
2. Select **OpenRouter**, paste the key, save

### 3. Pick an image model

1. **Settings → Tools → Image Generation**
2. Pick any allowlisted OpenRouter model in the dropdown
3. Default fallback: `google/gemini-2.5-flash-image-preview` (free)

> 💸 Most non-Gemini OpenRouter image models are paid — check pricing on OpenRouter before committing.

---

## 🔌 Other supported platforms

These work the same way: add the platform under **Settings → Models**, then pick an allowlisted model in **Settings → Tools → Image Generation**.

| Platform | API shape | Recognized model patterns | Notes |
|----------|-----------|---------------------------|-------|
| **Gemini** | Chat | `*-image-*`, `gemini-*image*` | Default: `gemini-2.5-flash-image-preview` |
| **Gemini (Vertex AI)** | Chat | same as Gemini | Enterprise variant |
| **OpenRouter** | Chat | `image`, `dall-e`, `flux`, `stable`, etc. | Default: `google/gemini-2.5-flash-image-preview` |
| **AntigravityTools** | Chat | image-capable models | Default: `gemini-3-pro-image-1x1` |
| **OpenAI** | Images API | `gpt-image-*`, `dall-e-*` | Requires images-API access |
| **Stability AI** | Images API | `stable-*`, `sd<n>`, `ultra`, `core` | Requires Stability key |
| **Alibaba DashScope** | Images API | `wanx-*`, `image-*` | Requires DashScope key |
| **Together AI** | Images API | `flux-*` | Requires Together key |

---

## ✅ Verify the setup

1. Open a conversation with any tool-capable model
2. Ask "what tools do you have?" — `image-generation` should appear in the list

   ![Tool list example](assets/Images/tool%20check.png)

3. Try a generation prompt, e.g.:

   > Generate a 1024×1024 blue neon cyberpunk city nightscape

   ![Image generation test](assets/Images/image%20generation%20test.png)

---

## ❓ FAQ

### Q: Which model gives the best free experience?
**A:** `gemini-2.5-flash-image-preview` — fast, free with a Gemini API key, decent quality.

### Q: I added a model but it doesn't show up in the picker.
**A:** AionUi only lists allowlisted image models. Either the model name doesn't match the pattern (e.g., `image`, `flux`, `dall-e`, `stable`, `sd<n>`, `wanx`) or the platform/base URL isn't recognized. Rename the model entry to include a recognized keyword, or use one of the supported platforms above.

### Q: Tool list doesn't show `image-generation`.
**A:** Make sure (1) image generation is toggled on in **Settings → Tools**, (2) a model is selected and saved, (3) you start a fresh conversation after saving.

### Q: API key invalid?
**A:** Check the key is copied without whitespace and that the corresponding platform account is active and has billing/quota set up where required.

### Q: Generation failed mid-request?
**A:** Usually a network timeout, expired token, or quota exhaustion on the upstream platform. Check the platform's dashboard.

### Q: How do I switch models for image gen?
**A:** **Settings → Tools → Image Generation → Model** — dropdown lists every allowlisted model from your configured platforms.

---

## 🔗 References

- OpenRouter: <https://openrouter.ai/> · models <https://openrouter.ai/models>
- Google AI Studio: <https://aistudio.google.com/>
- Stability AI: <https://platform.stability.ai/>
- Alibaba DashScope: <https://dashscope.console.aliyun.com/>
- Together AI: <https://www.together.ai/>

---

**Need Help?**
- 🐛 [Report Issues](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [Community Discussions](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [Complete Documentation](Home)
