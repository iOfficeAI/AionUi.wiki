# 🌐 Remote Agent Configuration Guide

This guide covers how to configure and use Remote Agents in AionUi — connect to remote AI agent services via WebSocket without installing any CLI tools locally.

**[English](Remote-Agent-Guide)** | [简体中文](Remote-Agent-Guide-Chinese)

## 🎯 Remote Agent Overview

Remote Agent is a feature that allows you to connect AionUi to **remote AI agent services** running on other machines (servers, cloud instances, office PCs, etc.) via WebSocket. Unlike the Multi-Agent Mode which requires local CLI tool installation, Remote Agent connects over the network — no local setup needed.

### Key Features

- **Zero Local Installation** — Connect to remote agent services directly, no CLI tools to install
- **Secure Connection** — Ed25519 device identity + Bearer Token authentication
- **Device Pairing** — OpenClaw Gateway's pairing approval mechanism for secure device registration
- **Full Agent Capabilities** — Text chat, thinking display, tool calls, and permission management
- **Session Persistence** — Resume conversations across reconnections
- **Multiple Instances** — Connect to multiple remote agents on different servers simultaneously

### Remote Agent vs Multi-Agent Mode vs Built-in Agent

| Feature | Built-in Agent | Multi-Agent Mode (ACP) | Remote Agent |
|---------|---------------|----------------------|--------------|
| **Installation** | Built into AionUi | Requires local CLI tools | No local installation needed |
| **Connection** | Local | Local process (stdin/stdout) | WebSocket over network |
| **Use Case** | Daily use | Professional users with CLI tools | Access agents on remote servers |
| **Protocol** | Internal | ACP (Agent Client Protocol) | OpenClaw Gateway Protocol |
| **Setup Difficulty** | None | Intermediate | Easy |

### Supported Protocols

| Protocol | Status | Description |
|----------|--------|-------------|
| **OpenClaw Gateway** | ✅ Supported | WebSocket-based, full agent capabilities |
| **ZeroClaw** | 🚧 Planned | Coming in future release |
| **ACP over Network** | 🚧 Planned | Coming in future release |

> 💡 **Tip**: Currently only the OpenClaw Gateway protocol is supported. You need a remote machine running an OpenClaw Gateway server to connect to.

---

## 🚀 Prerequisites

Before configuring a Remote Agent, ensure you have:

1. **AionUi** installed and running (v1.x or later with Remote Agent support)
2. **A remote OpenClaw Gateway** running on another machine, accessible over the network
3. **Connection details**:
   - Gateway WebSocket URL (e.g. `wss://your-server.example.com:18789`)
   - Authentication token (if required by the Gateway)

> 📖 **Setting up an OpenClaw Gateway**: Refer to the [OpenClaw documentation](https://github.com/openclaw/openclaw) for instructions on deploying a Gateway server.

---

## ⚙️ Step 1: Open Remote Agent Settings

1. Open **AionUi**
2. Click the **Settings** icon (gear icon) in the sidebar
3. Navigate to **Agents** tab
4. Click the **Remote Agents** tab at the top

You will see the Remote Agent management panel. If no remote agents are configured yet, you'll see an empty state with a prompt to connect your first agent.

<!-- ![Remote Agent Settings](assets/Images/remote-agent-settings.png) -->

---

## ➕ Step 2: Add a Remote Agent

1. Click the **"Add"** button (or **"Connect your first Agent"** if it's your first time)
2. Fill in the configuration form:

### Configuration Fields

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | Yes | A friendly name for this agent (e.g. "Office Server Agent") |
| **Avatar** | No | Click the emoji to pick a custom avatar (default: 🤖) |
| **URL** | Yes | The WebSocket URL of the remote Gateway (e.g. `wss://server.example.com:18789`) |
| **Authentication** | Yes | Choose `None` or `Bearer Token` |
| **Token** | If auth = Bearer | The authentication token provided by the Gateway admin |
| **Description** | No | Optional notes about this agent |
| **Allow Insecure Connection** | No | Enable to skip TLS certificate verification (for self-signed certificates) |

### URL Format

- Preferred format: `wss://hostname:port` (secure WebSocket)
- Also accepted: `ws://hostname:port` (insecure WebSocket)
- If you enter a URL without a protocol prefix, `wss://` is automatically prepended

### Test Connection

Before saving, you can click **"Test Connection"** to verify that the WebSocket URL is reachable:

- ✅ **Connection successful** — The URL is reachable and the WebSocket handshake succeeded
- ❌ **Connection failed** — Check the URL, network connectivity, and firewall rules

> ⚠️ **Note**: "Test Connection" only checks network connectivity. It does **not** perform full authentication or device pairing. The full handshake happens when you save.

---

## 🔐 Step 3: Device Pairing (OpenClaw Handshake)

When you click **"Save"**, AionUi performs a full OpenClaw Gateway handshake. This is a security process that includes:

1. **Device Identity Generation** — AionUi automatically generates a unique Ed25519 keypair for this remote agent (stored securely in the local database, separate from any local OpenClaw installation)
2. **Challenge-Response Authentication** — The Gateway sends a challenge; AionUi signs it with the device's private key
3. **Token Verification** — If configured, the Bearer Token is also sent for authentication

### Three Possible Outcomes

#### ✅ Success (Instant Approval)

If the Gateway automatically approves the device:
- Status changes to **Connected** (green badge)
- A device token is issued and saved for future connections
- The modal closes automatically
- You're ready to start chatting!

#### ⏳ Pending Approval

If the Gateway requires manual admin approval for new devices:
- The modal shows a **"Waiting for gateway approval..."** spinner
- A countdown timer starts (5 minutes maximum)
- AionUi polls the Gateway every 5 seconds

**What to do**:
1. Go to the OpenClaw Gateway admin interface on the remote server
2. Approve the pending device pairing request
3. Once approved, AionUi automatically detects it and completes the connection

If the 5-minute window expires:
- The modal shows **"Approval request expired"**
- The configuration is still saved with `pending` status
- You can retry the handshake later by editing the agent

#### ❌ Error

If the connection or authentication fails:
- An error message is displayed with details
- The configuration is saved with `error` status
- Check the URL, token, and network connectivity, then try again

---

## 💬 Step 4: Start a Conversation

Once a remote agent is connected:

1. Go to the **Home / Welcome** page
2. You'll see the remote agent listed among available agents (with its custom name and avatar)
3. Select the remote agent
4. Type your message and start chatting!

### Conversation Features

| Feature | Supported |
|---------|-----------|
| Text messages | ✅ |
| Streaming responses | ✅ |
| Thinking / reasoning display | ✅ |
| Tool calls | ✅ |
| Permission approval requests | ✅ |
| File attachments (in message) | ✅ |
| Session resume on reconnection | ✅ |

> 💡 **Tip**: Remote agent conversations work just like local agent conversations. You can have multiple conversations with the same remote agent simultaneously — each gets its own independent session.

---

## ✏️ Managing Remote Agents

### Edit a Remote Agent

1. Go to **Settings > Agents > Remote Agents**
2. Click the **Edit** (pencil) icon on the agent card
3. Modify the configuration and click **Save**
4. If you changed the URL or token, a new handshake will be performed

### Delete a Remote Agent

1. Go to **Settings > Agents > Remote Agents**
2. Click the **Delete** (minus) icon on the agent card
3. Confirm the deletion

> ⚠️ **Note**: Deleting a remote agent does not delete existing conversations. Those conversations will become inactive (unable to send new messages).

### Status Indicators

Each remote agent card shows a status badge:

| Status | Badge Color | Meaning |
|--------|-------------|---------|
| **Connected** | 🟢 Green | Successfully paired and ready to use |
| **Pending** | 🟠 Orange | Awaiting Gateway admin approval |
| **Error** | 🔴 Red | Connection or authentication failed |
| **Unknown** | ⚪ Gray | Not yet tested |

---

## 🔧 Advanced Configuration

### Allow Insecure Connection (Self-Signed Certificates)

If the remote Gateway uses a self-signed TLS certificate:

1. Edit the remote agent configuration
2. Enable **"Allow Insecure Connection"**
3. Save the configuration

> ⚠️ **Security Warning**: This skips TLS certificate verification. Only use this for trusted internal servers with self-signed certificates. Do not enable this for connections over the public internet.

### Device Identity

Each remote agent configuration has its own independent Ed25519 device identity:

- **Automatically generated** when you create a remote agent
- **Stored in the local database** (encrypted)
- **Completely independent** from any local OpenClaw CLI installation (`~/.openclaw/identity/`)
- **Not shared** between different remote agent configurations

This means:
- Adding a remote agent won't affect your local OpenClaw setup
- Each remote agent has a unique device fingerprint on the Gateway
- Deleting a remote agent removes its device identity from the local database

---

## ❓ FAQ

### Q: What is the OpenClaw Gateway?
**A**: OpenClaw Gateway is a WebSocket-based server that exposes AI agent capabilities over the network. It handles authentication, session management, and message routing. Think of it as a "remote access server" for AI agents.

### Q: Do I need to install OpenClaw locally?
**A**: **No.** Remote Agent connects directly to a remote Gateway server. You don't need any local CLI installation. The device identity is generated and managed entirely within AionUi.

### Q: Can I connect to multiple remote agents?
**A**: **Yes.** You can add as many remote agent configurations as you need, each pointing to a different Gateway server (or even the same server with different credentials).

### Q: What happens if the remote server goes offline?
**A**: The conversation will show a disconnection status. When the server comes back online, you can resume the conversation — AionUi stores the session key and will attempt to restore the previous session.

### Q: Is my authentication token stored securely?
**A**: **Yes.** All authentication tokens and device private keys are encrypted before being stored in the local SQLite database.

### Q: What's the difference between "Test Connection" and the handshake on save?
**A**: 
- **Test Connection**: A lightweight check that only verifies the WebSocket URL is reachable (opens and closes a connection). No authentication is performed.
- **Save (Handshake)**: Performs the full OpenClaw authentication protocol including device identity verification, token authentication, and device pairing.

---

## 🔧 Troubleshooting

### Connection Failed

1. **Check the URL format** — Ensure it's a valid WebSocket URL (e.g. `wss://hostname:port`)
2. **Check network connectivity** — Can you reach the server from your machine? Try `ping hostname`
3. **Check firewall rules** — Ensure the Gateway port is open and accessible
4. **Check the Gateway is running** — Verify the OpenClaw Gateway process is active on the remote server

### Authentication Failed

1. **Check the Bearer Token** — Ensure the token matches what the Gateway expects
2. **Check token expiration** — Some tokens may expire; get a fresh one from the Gateway admin
3. **Try without authentication** — If the Gateway allows unauthenticated access, set auth type to "None"

### Pairing Approval Never Completes

1. **Check the Gateway admin interface** — Look for pending device approval requests
2. **Verify the Gateway's approval mode** — Some Gateways auto-approve; others require manual approval
3. **Check the 5-minute window** — Approval requests expire after 5 minutes. If expired, re-edit and save the agent to trigger a new handshake

### TLS Certificate Errors

1. **Self-signed certificates** — Enable "Allow Insecure Connection" in the agent settings
2. **Expired certificates** — Ask the Gateway admin to renew the TLS certificate
3. **Wrong hostname** — Ensure the URL hostname matches the certificate's CN/SAN

---

## 📚 Related Documentation

- **Quick Start**: [Getting Started](Getting-Started)
- **Multi-Agent Mode**: [ACP Setup](ACP-Setup)
- **WebUI & Remote Access**: [WebUI Configuration](WebUI-Configuration-Guide)
- **FAQ**: [FAQ](FAQ)

---

**Need Help?**
- 🐛 [Report Issues](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [Community Discussions](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [Complete Documentation](Home)

*Remote Agent lets you access powerful AI agent capabilities from anywhere — no local installation required!*
