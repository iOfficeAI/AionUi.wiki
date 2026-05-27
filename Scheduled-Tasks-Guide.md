# ⏰ AionUi Scheduled Tasks Guide

This guide explains how to use AionUi's **Scheduled Tasks** page to run AI tasks on a schedule — daily check-ins, weekly reports, periodic data pulls, recurring reminders.

**[English](Scheduled-Tasks-Guide)** | [简体中文](Scheduled-Tasks-Guide-Chinese)

---

## 🎯 What it does

A scheduled task fires a predefined prompt against a chosen Agent + assistant on a cron schedule. When it fires, AionUi can either:

- **Open a new conversation** with the result, or
- **Append the result into an existing conversation** so context keeps building.

You manage tasks from the **Scheduled** page in the left sidebar — no chat command needed.

---

## 🚀 Create a task

1. Click the **Scheduled** entry in the left sidebar (or press the keep-awake/list page entry)
2. Click **Create Task**
3. Fill in the form:

| Field | Description |
|-------|-------------|
| **Task name** | Display name shown in the list |
| **Agent + model** | Which backend Agent and model to run (Built-in Aion CLI, Claude Code, Codex, …) |
| **Assistant** | Which assistant persona to use |
| **Workspace folder** | Optional working directory |
| **Frequency** | Manual / Hourly / Daily / Weekdays / Weekly / Custom (cron) |
| **Time** | When to run (for daily/weekly/weekdays) |
| **Weekday** | For weekly tasks |
| **Cron expression** | Direct cron when frequency = Custom |
| **Execution mode** | `new_conversation` (start fresh each run) or `existing` (continue an existing conversation) |
| **Prompt** | The message to send to the assistant when triggered |

4. Click **Save**. The task appears in the list with a status tag and the next-run time.

> 💡 You can edit any task later by clicking it to open the detail page.

---

## ⏰ Cron expression reference

AionUi uses **standard 5-field cron** (no seconds field):

```
┌───────── minute (0–59)
│ ┌─────── hour (0–23)
│ │ ┌───── day of month (1–31)
│ │ │ ┌─── month (1–12)
│ │ │ │ ┌─ day of week (0–6 or SUN–SAT)
│ │ │ │ │
* * * * *
```

### Common examples

| Expression | Meaning |
|------------|---------|
| `0 9 * * *` | Every day at 09:00 |
| `0 9 * * MON` | Every Monday at 09:00 |
| `0 9 * * MON-FRI` | Weekdays at 09:00 |
| `0 * * * *` | Every hour on the hour |
| `*/30 * * * *` | Every 30 minutes |
| `0 */2 * * *` | Every 2 hours |
| `0 0 1 * *` | 1st of every month at midnight |
| `0 18 * * FRI` | Every Friday at 18:00 |

### Special characters

- `*` — any value
- `,` — list (e.g., `1,3,5`)
- `-` — range (e.g., `MON-FRI`)
- `/` — step (e.g., `*/15`)

For most schedules you don't need to write cron — pick a frequency preset and AionUi generates it for you.

---

## 🔧 Managing tasks

In the Scheduled list:

- **Enable / Disable** — toggle the switch on the task card
- **Edit** — click the task to open detail and change schedule, prompt, or model
- **Delete** — from the detail page
- **Run now** — manually trigger from the detail page

### Keep your machine awake

Scheduled tasks only fire while AionUi is running. The list page has a **Keep Awake** toggle that prevents your system from sleeping while AionUi is open — useful for overnight runs.

---

## 💡 Use cases

### Daily summary

- **Frequency**: Daily 18:00
- **Mode**: `new_conversation`
- **Prompt**: "Summarize today's commits across the repos in my workspace and post the highlights as a Markdown brief."

### Weekly report

- **Frequency**: Weekly, Monday 08:00
- **Mode**: `existing` (continues last week's thread)
- **Prompt**: "Draft this week's progress report following last week's structure, and flag anything blocked."

### Periodic reminder

- **Frequency**: Weekdays 09:00
- **Mode**: `new_conversation`
- **Prompt**: "Remind me of the top 3 things on my plate today and ask one question that helps me prioritize."

### Recurring data pull

- **Frequency**: Hourly
- **Mode**: `existing`
- **Prompt**: "Fetch the latest metrics from the dashboard MCP and append the deltas to this conversation."

---

## ⚠️ Notes

- **AionUi must be running** for tasks to fire. The Keep Awake toggle helps but isn't a service replacement.
- **Multiple tasks per conversation** are allowed — but if you reuse one conversation for many tasks, the context can grow noisy. Prefer separate conversations per recurring job.
- **Prompts have full assistant + tools access** — which means destructive prompts will run unsupervised. Test once in a manual conversation before scheduling.

---

## 🔗 Related

- [🤖 Assistant Configuration Guide](Assistant-Configuration-Guide)
- [🔌 MCP Configuration Guide](MCP-Configuration-Guide)
- [❓ FAQ](FAQ)

---

**Need help?**
- 🐛 [Report issues](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [Community discussions](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [Full documentation](Home)

*Set it once, let it run.* ⏰
