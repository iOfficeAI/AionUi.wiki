# 🛠️ AionUi AI 助手与 Skills 生态

本指南是 AionUi 助手与 Skills 系统的概览。AionUi 当前内置 **21 个专业助手**，可以通过 **Skills**（Markdown 形式的专用指令与工作流）扩展。

[English](AI-Assistants-Ecosystem-Guide) | **[简体中文](AI-Assistants-Ecosystem-Guide-Chinese)**

> 📖 详细的配置步骤（创建、编辑、Rules、选后端 Agent）见 **[助手配置指南](Assistant-Configuration-Guide-Chinese)**。

---

## 🎯 核心概念

- **助手（Assistant）** —— 构建在某个后端 Agent 之上的专注型 AI 角色。包含名称、头像、描述、Rules（Markdown 系统提示词）和一组启用的 Skills。
- **后端 Agent** —— 真正执行任务的引擎（由嵌入式 aionrs 驱动的内置 Agent、Claude Code、Codex、Gemini、Qwen、Cursor 等）。不同 Agent 对 Rules、Skills、工具和权限的支持可能不同。
- **技能（Skill）** —— Markdown 能力包（`SKILL.md`），给助手扩展额外能力（文件格式处理器、文档生成器、MCP 工具集、领域参考等）。内置 Skills 包括 `pptx`、`docx`、`xlsx`、`pdf`、`mermaid` 等。

Skills 来源有三种：

1. **内置（Built-in）** —— 随 AionUi 发布
2. **自定义（Custom）** —— 在 **设置 → Skills** 中导入或创建的 Skills
3. **扩展（Extension）** —— 由外部 Agent 扩展提供

---

## 🤝 内置助手

下面是 AionUi 当前发布的预置助手，权威清单维护在 [AionCore](https://github.com/iOfficeAI/AionCore/blob/main/crates/aionui-app/assets/builtin-assistants/assistants.json)：

### 办公文档
- **📊 PPT Creator** —— 生成 `.pptx` 演示文稿
- **📊 Morph PPT / Morph PPT 3D** —— 幻灯片 Morph 过渡动画，含 3D 版本
- **📐 Pitch Deck Creator** —— 投资人级别的 Pitch Deck
- **📊 Dashboard Creator** —— 数据看板生成
- **📝 Word Creator** —— 生产可用的 `.docx` 文档
- **📋 Word Form Creator** —— 表单类 Word 文档
- **📗 Excel Creator** —— 含分析、图表、自动格式化的电子表格
- **🎓 Academic Paper** —— 结构化学术论文写作
- **💰 Financial Model Creator** —— 财务模型与预测

### 通用协作
- **🤝 Cowork** —— 自主任务执行：文件操作、文档处理、工作流规划

### 创意与可视化
- **🎮 3D Game** —— 单文件 3D 游戏生成
- **🎨 UI/UX Pro Max** —— 专业 UI/UX 设计（57 种风格、95 种配色、56 种字体搭配）
- **📈 Beautiful Mermaid** —— 流程图、时序图、状态图、类图、ER 图，支持多主题
- **📖 Story Roleplay** —— 角色卡 + 世界书的沉浸式角色扮演（兼容 SillyTavern：Tavern Card V2/V3，PNG/WebP/JSON）

### 效率与流程
- **📋 Planning with Files** —— Manus 风格的持久化 Markdown 规划
- **🧭 HUMAN 3.0 Coach** —— 个人成长教练
- **📣 Social Job Publisher** —— 把招聘需求扩展为 JD + 配图，发布到社交平台
- **🦞 moltbook** —— 零部署的 AI Agent 社交网络
- **🔧 OpenClaw Setup** —— OpenClaw 接入向导
- **🧭 AionUi Butler** —— AionUi 内的产品指导、配置帮助与故障排查

> 💡 列表会随版本增长。打开 **设置 → 助手** 查看你当前版本里的实际清单。

---

## 🔧 内置 Skills（节选）

| Skill | 作用 |
|-------|------|
| `pptx` | 通过 OOXML 编辑 PowerPoint |
| `docx` | 通过 OOXML 编辑 Word |
| `xlsx` | 操作 Excel、电子表格、公式 |
| `pdf` | PDF 操作、拆分、表单填充、图像转换 |
| `mermaid` | Mermaid 图渲染 |
| `morph-ppt` | Morph 幻灯片过渡 |
| `story-roleplay` | 角色卡 + 世界书处理 |
| `moltbook` | Agent 社交网络助手 |
| `openclaw-setup` | OpenClaw 接入向导 |

更多内容请打开 **设置 → Skills** 查看当前版本可用的完整清单。

---

## 🚀 使用助手

### 选择助手
- 打开 AionUi → 点击会话顶部的助手标签
- 或者新建会话时从助手列表中选

### 配置（可选）
在 **设置 → 助手** 中可以：
- 切换 **后端 Agent**（内置 Agent、Claude Code、Codex、Gemini、Qwen、Cursor、OpenCode、Snow 等）
- 编辑 **Rules**（Markdown 系统提示词）
- 启用/禁用 **Skills**
- 绑定 Skills 清单中已有的 Skill

### 内置 vs 自定义
- **内置助手**：名称和头像锁定，但可以改描述、Rules、Skills 和后端 Agent。不能删除（只能禁用）。
- **自定义助手**：完全可编辑，包括名称和头像。在 **设置 → 助手 → 创建** 中新建。

---

## 🎨 添加自定义 Skill

自定义 Skill 就是一个包含 `SKILL.md` 的文件夹：

```markdown
---
name: my-skill
description: 一句话说明这个 Skill 做什么
---

# My Skill

完整的使用说明放这里 —— 纯 Markdown，除非 Skill 显式调用工具，否则不会执行代码。
```

添加并使用的流程：

1. 打开 **设置 → Skills**
2. 导入已有 Skill 文件夹，或创建新 Skill
3. 打开 **设置 → 助手**，选择目标助手
4. 绑定该 Skill 并保存助手

---

## 💡 最佳实践

- **选对后端** —— 内置 Agent 是集成度最高的起点；外部 Agent 各有所长，也有不同的能力边界。
- **Rules 写紧凑** —— 短的祈使句、用标题和列表、给具体示例。
- **不要过度启用 Skills** —— 只开任务真正需要的。
- **自定义 Skill 要聚焦** —— 一个文件夹一个目的。

### 多助手协作

在不同会话里跑不同助手，互相传递产物：

- **Pitch + 视觉**：Pitch Deck Creator 起稿 → Beautiful Mermaid 加图表 → UI/UX Pro Max 给视觉建议
- **招聘**：Social Job Publisher 写 JD → 发布到多平台
- **研究 → 论文**：Cowork 整理资料 → Academic Paper Writer 起草 → Word Creator 定稿

---

## 🔗 相关文档

- [🤖 助手配置指南](Assistant-Configuration-Guide-Chinese) —— 完整步骤
- [🔌 MCP 配置指南](MCP-Configuration-Guide-Chinese) —— 通过 MCP 扩展助手
- [⚙️ 多 Agent 模式配置](ACP-Setup-Chinese) —— 安装后端 CLI Agent
- [⏰ 定时任务指南](Scheduled-Tasks-Guide-Chinese) —— 让助手按计划运行
- [❓ 常见问题](FAQ-Chinese)

---

**需要帮助？**
- 🐛 [报告问题](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [社区讨论](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [完整文档](Home-Chinese)

*组合助手和 Skills，自动化你的工作。* 🛠️
