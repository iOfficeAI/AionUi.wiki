# AionUi Wiki

欢迎来到 AionUi Wiki —— 安装、配置和使用 AionUi 的全面指南。AionUi 是一个 **AI Agent 与你在电脑上协同工作的 Cowork 应用**。

[English](Home) | **[简体中文](Home-Chinese)**

## 🌟 什么是 AionUi？

AionUi 是一个**免费开源的 Cowork 应用，内置 AI Agent** —— 一个让 AI Agent 在你电脑上与你协同工作的桌面应用：读写文件、编写代码、浏览网页、生成图像、自动化任务。AionUi 内置完整的 AI Agent 引擎，安装即用 —— 无需安装 CLI 工具，无需复杂配置。

**核心定位：**
- 🆓 **免费开源** —— Apache 2.0，完整开源的 Cowork 平台
- 🚀 **内置 Agent | 零配置** —— 安装后立即可用
- ⚙️ **自动化任务执行** —— Agent 可在你的批准下执行多步任务、运行脚本和工具
- 📁 **文件系统操作** —— 完整的文件访问能力，端到端的工作流自动化
- 🌐 **跨平台** —— macOS、Windows、Linux 全平台支持

### 核心功能

**🚀 内置 Agent —— 安装即用，零配置**
- **无需安装 CLI 工具** —— Agent 引擎已内置
- **无需复杂配置** —— 粘贴任何 API Key 即可开始
- **完整的 Agent 能力** —— 文件读写、网络搜索、图像生成、MCP（Model Context Protocol）工具
- **20+ 开箱即用的助手** —— Cowork、PPT Creator、Word Creator、Excel Creator、Morph PPT 3D、Pitch Deck Creator、Dashboard Creator、Academic Paper Writer、Financial Model Creator、UI/UX Pro Max、3D Game 等

**📄 OfficeCLI 集成 —— PPT、Word、Excel**
- AionUi 内置的 [**OfficeCLI**](https://github.com/iOfficeAI/OfficeCli) 驱动办公助手
- **PPT** —— 可编辑的 Morph `.pptx`，幻灯片间平滑过渡
- **Word** —— 生产可用的 `.docx`，适合论文、报告和可编辑文档
- **Excel** —— `.xlsx` / `.xlsm` / `.csv`，支持公式与图表

**🤝 多 Agent 模式 —— 已有 CLI Agent？接进来**
- AionUi 自动检测已安装的 CLI Agent，通过 ACP（Agent Client Protocol）接入，与内置 Agent 一起协作
- 已支持：**Claude Code、Codex、Qwen Code、Kiro、Hermes Agent、Snow CLI、Cursor Agent、OpenClaw、OpenCode、Factory Droid、GitHub Copilot、Qoder、Mistral Vibe、Nano Bot、CodeBuddy、iFlow CLI、Goose、Augment Code、Kimi CLI、Gemini CLI** 等
- **统一界面** —— 一个 Cowork 平台管理所有 AI Agent

**🌐 WebUI 模式与远程访问**
- 基于浏览器的访问，支持远程连接、二维码登录和 24/7 远程助手
- 跨网络访问、局域网访问、服务器部署

**📱 Channels 集成**
- 连接 **Telegram、Lark（飞书）、钉钉、微信、企业微信**，从聊天软件直接和 AionUi 助手对话

**🎨 AI 图像生成与编辑**
- 由 Gemini 2.5 Flash Image Preview（以及其他兼容模型）驱动的图像生成、编辑和识别

**⏰ 定时任务（Cron）**
- 定时重复执行任务，支持 24/7 无人值守自动化

**📁 文件管理与操作**
- 批量重命名、自动整理、智能分类、文件合并
- 完整的文件系统操作能力，实现工作流自动化

**💬 多任务处理**
- 多个并行会话，独立记忆 —— 任务不混淆

**🔑 多 API Key 轮询服务**
- 多 Key 自动轮换，智能错误恢复，高可用

---

## 📚 [配置与使用教程](Configuration-Guides-Chinese)

| 教程 | 描述 | 难度 | 时间 |
|------|------|------|------|
| [快速入门指南](Getting-Started-Chinese) | 新用户从这里开始 —— 下载、安装、首次配置 | 初级 | 5 分钟 |
| [大模型配置](LLM-Configuration-Chinese) | 添加 Gemini、OpenAI、Anthropic、ModelScope、OpenRouter、DeepSeek 等的 API Key | 中级 | 10-15 分钟 |
| [多 Agent 模式配置](ACP-Setup-Chinese) | 通过 ACP 接入外部 CLI Agent（Claude Code、Codex、Qwen Code 等） | 高级 | 15-20 分钟 |
| [图像生成配置](AionUi-Image-Generation-Tool-Model-Configuration-Guide-Chinese) | 配置 AI 图像生成功能和模型 | 中级 | 5-10 分钟 |
| [助手配置](Assistant-Configuration-Guide-Chinese) | 创建自定义助手，配置 Rules 和 Skills | 高级 | 10-15 分钟 |
| [MCP 配置](MCP-Configuration-Guide-Chinese) | 配置 Model Context Protocol 服务，扩展 Agent 能力 | 高级 | 10-15 分钟 |
| [WebUI 配置](WebUI-Configuration-Guide-Chinese) | 浏览器 WebUI 模式实现远程访问 | 中级 | 5-10 分钟 |
| [远程互联网访问](Remote-Internet-Access-Guide-Chinese) | 在任何地方访问你的 AionUi —— 手机、浏览器、IM 应用 | 中级 | 10-15 分钟 |
| [钉钉机器人设置](DingTalk-Bot-Setup-Guide-Chinese) | 把钉钉接入 AionUi 助手 | 中级 | 10-15 分钟 |
| [定时任务](Scheduled-Tasks-Guide-Chinese) | Cron 风格定时调度，24/7 无人值守 | 中级 | 5-10 分钟 |
| [AI 助手与 Skills 生态](AI-Assistants-Ecosystem-Guide-Chinese) | 发现、安装、分享助手与 Skills | 中级 | 10 分钟 |
| [预览面板](Preview-Panel-Guide-Chinese) | Office 文档、Markdown、代码与媒体的内联预览 | 初级 | 5 分钟 |
| [常见问题](FAQ-Chinese) | 常见问题、解决方案与故障排查 | - | - |

---

## 🎯 [应用案例库](Use-Cases-Overview-Chinese)

| 案例 | 描述 | 适用场景 |
|------|------|----------|
| [文件管理](File-Management-Chinese) | 智能文件整理、批量处理、重复文件清理 | 日常文件管理 |
| [Excel 智能处理 (Coming Soon)](Excel-Smart-Processing-Chinese) | 自动数据填充、智能查询、图表制作 | 数据处理分析 |
| [智能信息搜集 (Coming Soon)](Smart-Information-Gathering-Chinese) | 信息搜索记录、数据提取、多源整合 | 信息收集整理 |
| [本地知识库应用 (Coming Soon)](Local-Knowledge-Base-Application-Chinese) | 风格学习、文档提取、知识问答 | 知识管理 |
| [AI 学习助手 (Coming Soon)](AI-Learning-Assistant-Chinese) | 技术问题解决、概念解释、学习指导 | 学习辅助 |
| [写作与内容创作 (Coming Soon)](Writing-Content-Creation-Chinese) | 邮件起草、报告大纲、内容润色 | 内容创作 |

---

## 🤝 加入社区

发现了使用 AionUi 的新方法？与大家分享！我们很乐意让你为这个不断增长的 AI 用例集合做出贡献。

### 如何贡献
- 提交包含新用例的 Pull Request
- 你将自动被添加为贡献者

### 分享想法
- 通过 GitHub Issues 报告错误或建议功能
- 与社区分享你的技巧和窍门

### 一起成长
- 帮助他人发现 AI 能做什么
- 共建终极 AI 用例库

---

## 🔗 快速链接

- **配置教程**: [配置与使用](Configuration-Guides-Chinese)
- **应用案例**: [应用案例库](Use-Cases-Overview-Chinese)
- **社区**: [GitHub 讨论](https://github.com/iOfficeAI/AionUi/discussions)
- **问题反馈**: [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- **更新**: [GitHub 发布](https://github.com/iOfficeAI/AionUi/releases)

---

*这个 Wiki 随着每一次贡献而成长。加入我们，一起让每个人都能用上 AI！*
