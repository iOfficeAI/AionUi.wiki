# 🤖 Slack Bot Setup Guide

This guide covers how to create and configure a Slack app to connect with AionUi, enabling AI assistant interactions through Slack.

**[English](Slack-Bot-Setup-Guide)** | [简体中文](Slack-Bot-Setup-Guide-Chinese)

## 🎯 Overview

AionUi connects to Slack over **Socket Mode** (a WebSocket connection), so you don't need a public URL, reverse proxy, or webhook endpoint — everything runs from your local AionUi. This guide will walk you through:

1. Creating a Slack app and generating tokens
2. Configuring credentials in AionUi
3. Authorizing users and starting conversations

---

## 📋 Prerequisites

- A Slack workspace where you can install apps
- AionUi application installed (with the Slack channel)
- Basic understanding of Slack apps

> ⚠️ **Note**: Enterprise / managed workspaces usually require admin approval. When you click **Install**, Slack shows *"submitted for approval"* and you won't get a Bot Token until an admin approves it. For a first run, create a free **personal workspace** where you are the owner — installs are instant, with no approval queue.

---

## 🚀 Step-by-Step Setup

### Step 1: Create the Slack App

1. **Create a new app**
   - Go to [Slack API: Your Apps](https://api.slack.com/apps)
   - Click **Create New App** → **Blank app**
   - Name it (e.g. `AionUi`) and pick your target workspace

   ![Create New App](assets/Images/slack-1.png)

---

### Step 2: Enable Socket Mode & Generate the App-Level Token

> 💡 **Tip**: Socket Mode routes events over a WebSocket, so no public Request URL is needed.

1. **Confirm Socket Mode is on**
   - Open **Settings → Socket Mode**
   - Make sure **Enable Socket Mode** is on (it is often on by default)

   ![Enable Socket Mode](assets/Images/slack-2-1.png)

2. **Generate the App-Level Token**
   - Open **Settings → Basic Information → App-Level Tokens → Generate Token and Scopes**
   - Enter a **Token Name** (e.g. `aionui-socket`)
   - Click **Add Scope** and add **`connections:write`**
   - Click **Generate**, then **Copy** the token (it starts with `xapp-`)
   - ⚠️ **Important**: This `xapp-` token is the **App-Level Token** in the AionUi form

   ![Generate the App-Level Token](assets/Images/slack-2-2.png)

---

### Step 3: Add Bot Token Scopes

1. **Open scopes**
   - Go to **Features → OAuth & Permissions → Scopes → Bot Token Scopes**

2. **Add these scopes**

   | Scope | Purpose |
   | --- | --- |
   | `chat:write` | Send and edit messages |
   | `app_mentions:read` | Receive `@mentions` in channels |
   | `im:history` | Read direct messages |
   | `im:read` | Access DM channels |
   | `users:read` | Resolve display names (optional) |

   ![Bot Token Scopes](assets/Images/slack-3.png)

---

### Step 4: Subscribe to Events

1. **Enable events**
   - Go to **Features → Event Subscriptions** and turn **Enable Events** on
   - Under Socket Mode, no Request URL is needed

2. **Subscribe to bot events**
   - Add `app_mention`
   - Add `message.im`
   - ⚠️ **Important**: Subscribe to only these two. AionUi ignores non-mention channel messages, so `message.channels` gains nothing and won't reach your assistant.

   ![Event Subscriptions](assets/Images/slack-4.png)

---

### Step 5: Install and Copy the Bot Token

1. **Install to workspace**
   - Go to **Settings → Install App → Install to Workspace** and authorize

   ![Install App](assets/Images/slack-5-1.png)

2. **Copy the Bot Token**
   - Copy the **Bot User OAuth Token** (it starts with `xoxb-`)
   - ⚠️ **Important**: This `xoxb-` token is the **Bot Token** in the AionUi form

   ![Bot User OAuth Token](assets/Images/slack-5-2.png)

---

### Step 6: Configure AionUi

1. **Open the Slack channel**
   - Launch AionUi and go to **Settings → Remote → Channels**
   - Find the **Slack** card and expand it

2. **Enter credentials**
   - **Bot Token**: paste the `xoxb-` token
   - **App-Level Token**: paste the `xapp-` token
   - Click **Test** — on success you'll see *Connected! Bot: @your-bot* and the channel auto-enables (Socket Mode connects)

3. **Configure assistant and model**
   - Select the **Assistant** for Slack conversations
   - Choose the **default model** if applicable

   ![AionUi Slack Configuration](assets/Images/slack-6.png)

---

### Step 7: Authorize Users and Chat

1. **Message the bot in Slack**
   - **DM the bot** or **`@mention`** it in a channel
   - The first message triggers a pairing request

   ![Message the bot](assets/Images/slack-7-1.png)

2. **Approve the pairing request**
   - In AionUi, go back to **Settings → Remote → Channels → Slack**
   - Find the **Pending Pairings** section and click **Approve** to authorize the user

   ![Approve pairing](assets/Images/slack-7-2.png)

3. **Start chatting**
   - Send another message — the assistant replies, streaming and updating in place

   ![Chat in Slack](assets/Images/slack-7-3.png)

---

## 🔧 Troubleshooting

### Test / Connection Issues

**Problem**: Test fails with "Missing Slack app-level token"
- **Solution**:
  - Update to the current build — the App-Level Token is only required when enabling (opening Socket Mode); **Test** validates only the Bot Token

**Problem**: Cannot connect / "invalid auth"
- **Solution**:
  - Verify the Bot Token (`xoxb-`) is correct
  - Confirm the app is installed with the scopes from Step 3

### Installation Issues

**Problem**: Install shows "submitted for approval"
- **Solution**:
  - Your workspace requires an admin to approve the app; ask a workspace admin, or use a personal free workspace for testing

### Message Not Received

**Problem**: The bot doesn't respond to messages
- **Solution**:
  - Confirm Socket Mode is enabled and `app_mention` + `message.im` are subscribed
  - Confirm the app is installed and the channel is enabled and connected in AionUi
  - Confirm the user has been approved in AionUi (Pending Pairings → Approve)

---

## 📚 Additional Resources

- **Behavior**: responds to **DMs and `@mentions` only** (plain channel messages are ignored). Replies stream via in-place edits; an `@mention` inside a thread replies in that thread.
- **Not supported yet**: Block Kit buttons, file / attachment upload, streaming replies inside a thread, and multiple Slack workspaces per AionUi instance.
- [Slack API: Your Apps](https://api.slack.com/apps)
- [Slack Socket Mode](https://api.slack.com/apis/socket-mode)
- [AionUi Configuration Guides](Configuration-Guides)
- [AionUi FAQ](FAQ)

---

## 🔗 Quick Links

- [🚀 Getting Started](Getting-Started)
- [⚙️ LLM Configuration](LLM-Configuration)
- [🤖 DingTalk Bot Setup Guide](DingTalk-Bot-Setup-Guide)
- [💻 WebUI Configuration](WebUI-Configuration-Guide)
- [❓ FAQ](FAQ)

---

*Need help? Check the [FAQ](FAQ) or open an issue on [GitHub](https://github.com/iOfficeAI/AionUi/issues).*
