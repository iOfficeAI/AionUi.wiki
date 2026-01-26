# 🌐 AionUi WebUI 配置教程

本教程详细介绍如何在 WebUI 模式下配置和使用 AionUi，实现基于浏览器的访问和远程连接本地 AI 助手。

[English](WebUI-Configuration-Guide) | **[简体中文](WebUI-Configuration-Guide-Chinese)**

---

## 🎯 WebUI 模式简介

WebUI 模式让您通过浏览器访问 AionUi，支持任意浏览器、远程访问、安全登录和服务器部署。

**配置流程（4 步）：**

1. **启动 WebUI** → 选择平台，运行启动命令
2. **首次登录** → 浏览器打开 `http://localhost:25808`，创建账号
3. **远程访问**（可选）→ 同一网络用 `--remote`，跨网络用 Tailscale
4. **服务器部署**（可选）→ macOS 用 LaunchAgent，Linux 用 systemd

**使用场景：**
- 🏠 **仅本地使用**：步骤 1 → 步骤 2
- 📱 **局域网访问**：步骤 1 → 步骤 2 → 步骤 3（同一网络）
- 🌐 **跨网络访问**：步骤 1 → 步骤 2 → 步骤 3（Tailscale）
- 🖥️ **服务器部署**：步骤 1 → 步骤 2 → 步骤 4

---

<a id="commands"></a>
## 📋 快速命令参考

在开始之前，这里是各平台启动 WebUI 的常用命令：

| 平台 | 本地访问 | 网络访问（局域网） |
|------|---------|-------------------|
| **Windows** | `AionUi.exe --webui` | `AionUi.exe --webui --remote` |
| **macOS** | `/Applications/AionUi.app/Contents/MacOS/AionUi --webui` | `/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote` |
| **Linux** | `AionUi --webui` | `AionUi --webui --remote` |
| **Android** | `AionUi --no-sandbox --webui` | `AionUi --no-sandbox --webui --remote` |

> **提示**：如果命令找不到，请使用完整路径（见下方各平台详细说明）。Linux root 用户和 Android 需要添加 `--no-sandbox` 参数。

---

## 📑 快速导航

| [📋 命令参考](#commands) | [🚀 快速开始](#quick-start) | [🔐 认证设置](#auth) | [🔐 Tailscale](#tailscale) | [🌍 远程访问](#remote) |
|:---:|:---:|:---:|:---:|:---:|
| [🌐 远程外网连接](#internet-access) | [🖥️ 服务器部署](#server) | [🔑 密码管理](#password) | [🛠️ 故障排除](#troubleshooting) | [📝 命令行选项](#cli) |
| [💡 最佳实践](#best-practices) |

---

<a id="quick-start"></a>
## 🚀 快速开始

### 第一步：启动 WebUI 模式

---

### 🪟 Windows

**打开命令提示符或 PowerShell，运行：**

```cmd
AionUi.exe --webui
```

如果命令找不到，使用完整路径：

```cmd
"C:\Program Files\AionUi\AionUi.exe" --webui
```

---

### 🍎 macOS

**打开终端，运行：**

```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --webui
```

---

### 🐧 Linux

**打开终端，运行：**

**桌面环境（非 root 用户）：**

本地访问：

```bash
AionUi --webui
```

网络访问（局域网）：

```bash
AionUi --webui --remote
```

**Root 用户：**

如果使用 root 用户，需要添加 `--no-sandbox` 参数：

```bash
sudo AionUi --webui --no-sandbox
sudo AionUi --webui --remote --no-sandbox
```

**其他启动方式：**

- 使用完整路径：`/usr/bin/AionUi --webui`
- 使用 AppImage：`./AionUi-*.AppImage --webui`

---

<details>
<summary><strong>📱 Android (Termux)</strong></summary>

> **社区贡献**：特别感谢 [@Manamama](https://github.com/Manamama) 创建本指南！  
> **原始教程**：[通过 Termux + Proot Ubuntu 在 Android 上运行 AionUi WebUI](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)  
> **相关问题**：[#217 - Android 支持讨论](https://github.com/iOfficeAI/AionUi/issues/217)

> ⚠️ **重要提示**： 
> - Electron 桌面模式在 Android 上**不支持**，仅支持 WebUI 模式
> - 从 [F-Droid](https://f-droid.org/en/packages/com.termux/) 安装 Termux（Google Play 版本已过时）
> - 要求：约 5 GB 可用存储空间，网络连接，Android 7.0+

**步骤 1：安装 Termux 和 Proot**

打开 Termux，执行：

```bash
pkg update -y
pkg install proot-distro -y
proot-distro install ubuntu
proot-distro login ubuntu
```

**步骤 2：安装系统依赖**

```bash
apt update
apt install -y wget libgtk-3-0 libnss3 libasound2 libgbm1 libxshmfence1 ca-certificates
```

**步骤 3：下载并安装 AionUi**

```bash
wget https://github.com/iOfficeAI/AionUi/releases/download/v1.5.2/AionUi_1.5.2_arm64.deb
apt install -y ./AionUi_*.deb
which AionUi
```

**步骤 4：启动 AionUi**

- **本地访问**：`AionUi --no-sandbox --webui`
- **网络访问**：`AionUi --no-sandbox --webui --remote`

> 💡 **快速启动**（从 Termux 主 shell）：
> ```bash
> proot-distro login ubuntu -- bash -c "AionUi --no-sandbox --webui --remote"
> ```

**步骤 5：访问 WebUI**

在浏览器中打开 `http://localhost:25808`

<details>
<summary><strong>📋 附加信息</strong></summary>

**预期警告（可安全忽略）：**

```
[WARNING] Could not connect to session bus...
[ERROR] Failed to connect to the bus...
[WARNING] Multiple instances of the app detected...
```

这些错误与 D-Bus 和 X server 相关，WebUI 模式不需要这些。

**性能提示：**

- 使用轻量级浏览器（Chrome 或 Firefox Focus）
- 关闭后台应用释放 RAM
- 使用 WiFi 而非移动数据
- 保持设备充电

**故障排除：**

- **端口被占用**：添加 `--port 8080` 标志
- **权限被拒绝**：运行 `chmod +x /opt/AionUi/aionui`
- **内存不足**：关闭其他应用
- **无法访问**：检查 AionUi 是否运行，清除浏览器缓存

**需要帮助？**  
查看[完整详细教程](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)或在 [GitHub Issue #217](https://github.com/iOfficeAI/AionUi/issues/217) 报告问题

</details>

</details>

---

### 第二步：访问 Web 界面

启动后，您会看到类似输出：

```
🚀 WebUI started / WebUI 已启动: http://localhost:25808
```

只需在浏览器中打开此 URL。应用程序启动时会自动打开默认浏览器。

---

### 第三步：首次登录

首次启动时，您会看到初始凭证：

<img src="assets/Images/webui-account.png" alt="首次登录凭证显示" width="600" />

```
========================================
  ✅ Default admin user created!
========================================
  
  Username: admin
  Password: [随机密码]
  
  🌐 Access URL: http://localhost:25808
  
========================================
```

**重要**：请立即复制密码 - 您需要它来登录！

---

<a id="auth"></a>
## 🔐 认证设置

### 默认凭证

AionUi 首次在 WebUI 模式下启动时，会自动创建默认管理员用户：

- **用户名**：`admin`
- **密码**：随机生成的 12 位密码（在控制台显示）

### 安全功能

- **速率限制**：登录尝试受到速率限制（15 分钟内 5 次尝试）
- **密码哈希**：使用 bcrypt 对密码进行哈希处理
- **会话令牌**：使用 JWT 令牌进行安全会话管理
- **Cookie 保护**：使用 HttpOnly 和 SameSite Cookie 防止 CSRF 攻击

### 添加多个用户

您可以通过 WebUI 添加更多用户：

1. 以 admin 身份登录
2. 导航到用户设置
3. 添加具有自定义凭证的新用户

---

<a id="tailscale"></a>
## 🔐 使用 Tailscale 跨网络访问（推荐）

> **适用场景**：不在同一网络也能访问（如：公司电脑访问家里服务器，或手机用流量访问）

Tailscale 是最简单、最安全的跨网络访问方案，无需配置路由器或公网 IP。

### 快速开始

1. **在服务器和客户端设备安装 Tailscale**
   - 访问 [tailscale.com/download](https://tailscale.com/download) 下载客户端
   - 支持 Windows、macOS、Linux、iOS、Android

2. **登录同一 Tailscale 账号**
   - 首次使用会引导注册账号
   - 所有设备使用同一账号登录

3. **启动 AionUi 并启用远程访问**
   ```bash
   AionUi --webui --remote
   ```

4. **获取 Tailscale 虚拟 IP 并访问**
   ```bash
   tailscale ip  # 查看虚拟 IP（通常是 100.x.x.x）
   ```
   在浏览器中访问：`http://100.x.x.x:25808`

### 为什么推荐 Tailscale？

- ✅ **零配置**：无需配置路由器或公网 IP
- ✅ **高安全性**：端到端加密，基于 WireGuard
- ✅ **简单易用**：安装即用，无需技术背景
- ✅ **跨平台**：支持所有主流操作系统
- ✅ **免费**：个人使用完全免费

### 📖 详细教程

完整的 Tailscale 配置步骤、高级设置和故障排除，请查看：

👉 **[🌐 远程外网连接完整教程](Remote-Internet-Access-Guide-Chinese#方案一使用-tailscale最推荐)**

该教程包含：
- 🔐 **Tailscale 详细配置**：各平台安装步骤和配置说明
- 🎯 **高级功能**：子网路由、设备命名等
- 🛠️ **故障排除**：常见问题和解决方案
- 🔄 **其他方案**：反向代理、端口转发、内网穿透等备选方案

---

<a id="remote"></a>
## 🌍 远程访问配置

> **适用场景**：同一 WiFi/局域网内的设备访问（如：手机和电脑连同一个 WiFi）

### 步骤 1：启用远程访问

在启动命令中添加 `--remote` 标志：

- **Windows**: `AionUi.exe --webui --remote`
- **macOS**: `/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote`
- **Linux**: `AionUi --webui --remote`（root 用户需添加 `--no-sandbox`）
- **Android**: `AionUi --no-sandbox --webui --remote`

### 步骤 2：获取访问地址

启动后，AionUi 会显示网络访问地址：

```
🚀 Network access / 网络访问: http://192.168.1.100:25808
```

> 💡 **提示**：如果未显示，Windows 运行 `ipconfig`，macOS/Linux 运行 `ifconfig` 查看 IP 地址。

### 步骤 3：从其他设备访问

在其他设备（手机、平板等）的浏览器中打开显示的地址，使用您的凭证登录即可。

⚠️ **注意**：仅在受信任的网络上使用远程模式。

---

<a id="internet-access"></a>
## 🌐 远程外网连接教程

> **适用场景**：从互联网任何地方访问您的 AionUi 实例（如：出差时访问家里的服务器，或让团队成员远程访问）

通过配置公网访问，您可以从任何有网络的地方访问您的 AionUi。本教程介绍几种常见的外网连接方案。

### 快速概览

**简单来说：**

- **🔐 Tailscale（最推荐）**：安装软件就能用，最简单、最安全
- **🔄 反向代理**：需要域名，配置较复杂，但支持 HTTPS
- **🔌 端口转发**：需要公网 IP，在路由器上设置
- **🌐 内网穿透**：需要 VPS 服务器，适合没有公网 IP 的情况

**详细对比：**

| 方案 | 难不难？ | 安全吗？ | 需要什么？ | 推荐度 |
|:---:|:---:|:---:|:---|:---:|
| **Tailscale** | ⭐ 很简单 | ⭐⭐⭐⭐⭐ 很安全 | 只需要安装软件 | ⭐⭐⭐⭐⭐ |
| **反向代理** | ⭐⭐⭐ 有点难 | ⭐⭐⭐⭐⭐ 很安全 | 需要域名和服务器 | ⭐⭐⭐⭐ |
| **端口转发** | ⭐⭐ 中等 | ⭐⭐⭐ 一般 | 需要公网 IP | ⭐⭐⭐ |
| **内网穿透** | ⭐⭐ 中等 | ⭐⭐⭐⭐ 较安全 | 需要 VPS 服务器 | ⭐⭐⭐ |

### 📖 详细教程

完整的配置步骤、安全建议和故障排除指南，请查看：

👉 **[🌐 远程外网连接完整教程](Remote-Internet-Access-Guide-Chinese)**

该教程包含：
- 🔐 **Tailscale 配置（最推荐）**：零配置、高安全性的跨网络访问方案
- 🔄 **反向代理配置**：Nginx 和 Caddy 详细配置步骤（含 SSL/HTTPS）
- 🔌 **端口转发设置**：路由器配置和公网 IP 访问
- 🌐 **内网穿透方案**：frp、Ngrok、Cloudflare Tunnel 等工具使用
- 🔒 **安全最佳实践**：HTTPS、防火墙、密码管理等
- 🛠️ **故障排除指南**：常见问题和解决方案

---

<a id="server"></a>
## 🖥️ 服务器部署

> **适用场景**：在服务器上 24/7 运行，支持远程访问和自动重启

### 🍎 macOS - LaunchAgent 后台运行

**步骤 1：创建配置文件**

创建 `~/Library/LaunchAgents/com.aionui.webui.plist`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.aionui.webui</string>
  <key>ProgramArguments</key>
  <array>
    <string>/Applications/AionUi.app/Contents/MacOS/AionUi</string>
    <string>--webui</string>
    <string>--remote</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
</dict>
</plist>
```

**步骤 2：启动服务**

```bash
launchctl load ~/Library/LaunchAgents/com.aionui.webui.plist
launchctl start com.aionui.webui
```

### 🐧 Linux - systemd（推荐）

**步骤 1：创建服务文件**

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

**步骤 2：添加配置**

```ini
[Unit]
Description=AionUi WebUI Service
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME
ExecStart=/usr/bin/AionUi --webui --remote
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

> 💡 **提示**：将 `YOUR_USERNAME` 和 `/usr/bin/AionUi` 替换为实际值。

**步骤 3：启用并启动**

```bash
sudo systemctl daemon-reload
sudo systemctl enable aionui-webui.service
sudo systemctl start aionui-webui.service
sudo systemctl status aionui-webui.service
```

**常用管理命令：**

- 查看日志：`sudo journalctl -u aionui-webui.service -f`
- 重启服务：`sudo systemctl restart aionui-webui.service`
- 停止服务：`sudo systemctl stop aionui-webui.service`

**步骤 4：获取访问地址**

查看日志中的访问地址，或运行：

```bash
sudo journalctl -u aionui-webui.service | grep "WebUI"
```

> 💡 **自定义端口**：在 `[Service]` 中添加 `Environment="AIONUI_PORT=8080"`，然后重启服务。

---

<a id="password"></a>
## 🔑 密码管理

### 重置管理员密码

> 💡 **提示**：目前 WebUI 暂不支持在界面中自定义修改密码。如需修改密码，请使用 `--resetpass` 命令重置为新的随机密码。

如果您忘记管理员密码或需要修改密码，可以在终端运行 `--resetpass` 命令：

**各平台命令：**

- **Windows**: `AionUi.exe --resetpass`（或 `AionUi.exe --resetpass username` 指定用户）
- **macOS**: `/Applications/AionUi.app/Contents/MacOS/AionUi --resetpass`（或指定用户）
- **Linux**: `AionUi --resetpass`（或 `AionUi --resetpass username` 指定用户）

> **提示**：如果命令找不到，请使用完整路径（参考上方"快速开始"部分的路径）。

**运行 `--resetpass` 时会发生什么：**

1. 连接到数据库
2. 找到指定的用户（默认：`admin`）
3. 生成新的随机 12 位密码
4. 更新数据库中的密码哈希
5. 轮换 JWT 密钥（使所有先前的令牌无效）
6. 在终端显示新密码

**运行 `--resetpass` 后：**

1. 从终端复制新密码
2. 刷新浏览器（Cmd+R 或 Ctrl+R）
3. 您将被重定向到登录页面
4. 使用终端中显示的新密码登录

---

<a id="troubleshooting"></a>
## 🛠️ 故障排除

### 端口已被占用

如果端口 25808 已被占用，AionUi 将自动尝试下一个可用端口。请检查控制台输出以了解实际端口号。

### 无法从浏览器访问

1. **检查应用程序是否成功启动**
   - 在控制台中查找 "Server started on port XXXX" 消息

2. **尝试不同的浏览器**
   - Chrome、Firefox、Safari 或 Edge

3. **清除浏览器缓存**
   - 按 `Ctrl+Shift+Delete`（Windows/Linux）或 `Cmd+Shift+Delete`（macOS）

### 防火墙阻止访问

**Windows:**

```cmd
# 允许通过 Windows 防火墙
netsh advfirewall firewall add rule name="AionUi WebUI" dir=in action=allow protocol=TCP localport=3000
```

**Linux (UFW):**

```bash
sudo ufw allow 3000/tcp
```

**macOS:**
- 转到 **系统偏好设置** → **安全与隐私** → **防火墙** → **防火墙选项** → 添加 AionUi

### 找不到应用程序

**查找应用程序位置：**

**Windows:**

```cmd
where AionUi.exe
```

**macOS:**

```bash
mdfind -name "AionUi.app"
```

**Linux:**

```bash
which AionUi
# 或
find /usr/bin -name "AionUi" 2>/dev/null
```

### 查看日志

**Windows (PowerShell):**

```powershell
& "C:\Program Files\AionUi\AionUi.exe" --webui 2>&1 | Tee-Object -FilePath aionui.log
```

**macOS/Linux:**

```bash
AionUi --webui 2>&1 | tee aionui.log
```

---

<a id="cli"></a>
## 📝 命令行选项总结

| 选项             | 描述                     |
| ---------------- | ------------------------ |
| `--webui`        | 启动 WebUI 模式          |
| `--remote`       | 允许远程网络访问         |
| `--webui --remote` | 组合两个标志              |
| `--resetpass`    | 重置管理员密码（见上文） |

---

<a id="best-practices"></a>
## 💡 最佳实践

### 用于开发

- 使用 `--webui` 标志进行快速测试
- 仅在本地网络上启用远程访问
- 保持默认管理员密码安全

### 用于生产环境

- 使用 systemd/LaunchAgent 自动启动
- 设置防火墙规则以限制访问
- 使用 VPN 进行外部访问
- 定期更新密码
- 保持 AionUi 更新到最新版本

### 用于本地网络访问

- 确保所有设备在同一网络上
- 如果访问不起作用，请检查路由器设置
- 使用计算机的 IP 地址进行访问

---

## 🔗 相关资源

- [📖 快速开始指南](Getting-Started-Chinese) - 初始设置和配置
- [⚙️ 大模型配置](LLM-Configuration-Chinese) - 配置 AI 模型
- [🤖 多 Agent 设置](ACP-Setup-Chinese) - 集成终端 AI 代理
- [🔌 MCP 配置](MCP-Configuration-Guide-Chinese) - Model Context Protocol 设置
- [🌐 远程外网连接教程](Remote-Internet-Access-Guide-Chinese) - 配置公网访问和 HTTPS
- [❓ 常见问题](FAQ-Chinese) - 常见问题和解决方案

---

## 🌟 功能特性

### 安全性

- **HTTPS 就绪**：可以部署在带有 SSL 的反向代理后面
- **会话管理**：24 小时后自动会话超时
- **速率限制**：防止暴力破解攻击
- **CSRF 保护**：内置跨站请求伪造保护

### 数据存储

- **本地 SQLite 数据库**：所有数据存储在本地
- **无云存储**：您的对话永远不会离开您的计算机
- **隐私优先**：完全控制您的数据

### 性能

- **低资源使用**：在大多数系统上高效运行
- **WebSocket 实时**：通过 WebSocket 实时更新
- **高效流式传输**：优化的响应流式传输

---

**祝您愉快地使用 AionUi WebUI 模式！** 🚀

