# 🌐 AionUi WebUI 配置教程

本教程详细介绍如何在 WebUI 模式下配置和使用 AionUi，实现基于浏览器的访问和远程连接本地 AI 助手。

[English](WebUI-Configuration-Guide) | **[简体中文](WebUI-Configuration-Guide-Chinese)**

## 🎯 什么是 WebUI 模式？

WebUI 模式将 AionUi 转换为可通过浏览器访问的应用，允许您：

- **任意浏览器访问**：通过 Chrome、Firefox、Safari、Edge 或任何现代浏览器使用 AionUi
- **远程控制您的 AI 助手**：从网络中的任何设备访问 AionUi！无论您是在手机上、平板电脑上，还是另一台电脑上，只需打开浏览器即可连接到在主机上运行的 AionUi 实例
- **需要安全登录**：您的 AI 对话和数据受到用户认证保护。您需要创建登录账号和密码才能访问 WebUI 模式，确保只有授权用户可以使用您的 AI 助手
- **也适用于服务器**：非常适合在 Linux 服务器上无桌面环境运行 AionUi。您的 AI 助手现在可以在服务器上 24/7 运行，您可以从任何地方远程访问它
- **智能网络检测**：系统自动检测并显示最佳网络地址供您连接。在服务器上，它显示您的公网 IP；在本地机器上，它显示您的局域网地址
- **数据安全存储**：所有对话、设置和配置都安全地存储在本地 SQLite 数据库中。您的数据永远不会离开您的机器，除非您选择共享它

默认访问地址：`http://localhost:25808`（端口可能不同）

---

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

或者使用 open 命令：

```bash
open -a AionUi --args --webui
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

### 📱 Android (Termux)

> **社区贡献**：特别感谢 [@Manamama](https://github.com/Manamama) 创建本指南！  
> **原始教程**：[通过 Termux + Proot Ubuntu 在 Android 上运行 AionUi WebUI](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)  
> **相关问题**：[#217 - Android 支持讨论](https://github.com/iOfficeAI/AionUi/issues/217)

**打开 Termux，按照以下步骤操作：**

**重要提示**： 
- Electron 桌面模式在 Android 上**不支持**。只能通过 Termux + Proot Linux 环境使用 WebUI 模式。
- 从 [F-Droid](https://f-droid.org/en/packages/com.termux/) 安装 Termux（Google Play 版本已过时，不推荐）。
- 要求：约 5 GB 可用存储空间，网络连接，Android 7.0+（已在 Android 14 测试）。

**1. 安装 Termux 和 Proot：**

```bash
pkg update -y
pkg install proot-distro -y
proot-distro install ubuntu
proot-distro login ubuntu
```

**2. 安装系统依赖：**

```bash
apt update
apt install -y wget libgtk-3-0 libnss3 libasound2 libgbm1 libxshmfence1 ca-certificates
```

**3. 下载并安装 AionUi：**

```bash
wget https://github.com/iOfficeAI/AionUi/releases/download/v1.5.2/AionUi_1.5.2_arm64.deb
apt install -y ./AionUi_*.deb
which AionUi
```

**4. 启动 AionUi：**

本地访问：

```bash
AionUi --no-sandbox --webui
```

网络访问（局域网）：

```bash
AionUi --no-sandbox --webui --remote
```

**注意**：在 Termux/proot 环境中必须使用 `--no-sandbox` 标志。

**一行命令快速启动**（从 Termux 主 shell）：

```bash
proot-distro login ubuntu -- bash -c "AionUi --no-sandbox --webui --remote"
```

**5. 访问 WebUI：**

打开浏览器并导航到：

```
http://localhost:25808
```

---

**附加信息：**

**预期警告（可安全忽略）：**

您可能会看到这些警告 - 这是正常的，不会影响 WebUI 功能：

```
[WARNING] Could not connect to session bus...
[ERROR] Failed to connect to the bus...
[WARNING] Multiple instances of the app detected...
```

这些错误与 D-Bus 和 X server 相关，WebUI 模式不需要这些。

**性能提示：**

1. **使用轻量级浏览器** - 推荐 Chrome 或 Firefox Focus
2. **关闭后台应用** - 释放 RAM 以获得更好的性能
3. **使用 WiFi** - 比移动数据更稳定，适合远程访问
4. **保持设备充电** - 运行 AionUi 会消耗电量

**测试环境：**

- **设备**：Android 14
- **Termux 版本**：0.118.0
- **AionUi 版本**：1.5.2
- **Proot-distro**：Ubuntu（最新版）

**故障排除：**

- **端口已被占用**：添加 `--port 8080` 标志使用不同端口
- **权限被拒绝**：运行 `chmod +x /opt/AionUi/aionui`
- **内存不足**：关闭其他应用以释放 RAM
- **无法从浏览器访问**：检查 AionUi 是否正在运行，尝试清除浏览器缓存

**需要帮助？**  
查看[完整详细教程](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)或在 [GitHub Issue #217](https://github.com/iOfficeAI/AionUi/issues/217) 报告问题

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

## 🌍 远程访问配置

### 启用远程访问

要从网络中的其他设备访问 AionUi，请在启动命令中添加 `--remote` 标志。

**各平台命令：**

- **Windows**: `AionUi.exe --webui --remote`（或使用完整路径）
- **macOS**: `/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote`
- **Linux**: `AionUi --webui --remote`（root 用户需添加 `--no-sandbox`）
- **Android**: `AionUi --no-sandbox --webui --remote`

### 查找您的 IP 地址

启用远程模式后，AionUi 将显示本地和网络访问 URL：

```
🚀 Local access / 本地访问: http://localhost:25808
🚀 Network access / 网络访问: http://192.168.1.100:25808
```

#### 查找您的 IP 地址

**Windows:**

```cmd
ipconfig
```

在活动网络适配器下查找 "IPv4 Address"。

**macOS/Linux:**

```bash
ifconfig
# 或
ip addr show
```

查找 `inet` 地址（例如 `192.168.1.100`）。

### 从其他设备访问

启用远程模式后，您可以从本地网络中的任何设备访问 AionUi：

1. 记下服务器的 IP 地址和端口
2. 在手机、平板电脑或另一台电脑上，打开浏览器
3. 导航到 `http://您的IP地址:25808`
4. 使用您的凭证登录

### 安全考虑

⚠️ **重要**：远程模式允许网络访问。请考虑以下事项：

- **在受信任的网络上使用**：仅在您信任的网络上启用远程模式
- **防火墙规则**：根据需要设置防火墙规则
- **VPN 访问**：对于外部访问，使用 VPN 连接到您的网络

---

## 🖥️ 服务器部署

AionUi WebUI 非常适合在服务器上 24/7 运行，特别适合 Linux 服务器无桌面环境的场景。您可以从任何地方通过浏览器访问您的 AI 助手。

### 为什么使用服务器部署？

- **24/7 持续运行**：无需本地机器保持开启
- **远程访问**：从任何设备访问您的 AI 助手
- **节省资源**：服务器可共享给团队使用
- **自动化管理**：系统自动重启，保持服务稳定

### macOS - 使用 LaunchAgent 后台运行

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

加载并启动服务：

```bash
launchctl load ~/Library/LaunchAgents/com.aionui.webui.plist
launchctl start com.aionui.webui
```

### 🐧 Linux - 使用 systemd（推荐）

这是 Linux 服务器部署的推荐方式。

#### 1. 创建服务配置文件

使用文本编辑器创建服务文件：

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

#### 2. 添加以下配置内容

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

**重要**：请将 `YOUR_USERNAME` 替换为您的实际用户名，将 `/usr/bin/AionUi` 替换为 AionUi 的实际安装路径。

#### 3. 启用并启动服务

```bash
# 重新加载 systemd 配置
sudo systemctl daemon-reload

# 设置开机自启
sudo systemctl enable aionui-webui.service

# 启动服务
sudo systemctl start aionui-webui.service

# 检查服务状态
sudo systemctl status aionui-webui.service
```

#### 4. 管理服务

**查看日志：**

```bash
sudo journalctl -u aionui-webui.service -f
```

**停止服务：**

```bash
sudo systemctl stop aionui-webui.service
```

**重启服务：**

```bash
sudo systemctl restart aionui-webui.service
```

**禁用开机自启：**

```bash
sudo systemctl disable aionui-webui.service
```

#### 5. 查找访问地址

服务启动后，终端会显示访问地址。您也可以通过日志查看：

```bash
sudo journalctl -u aionui-webui.service | grep "WebUI"
```

您应该会看到类似这样的输出：

```
🚀 Local access / 本地访问: http://localhost:25808
🚀 Network access / 网络访问: http://YOUR_SERVER_IP:25808
```

使用网络访问地址即可从其他设备访问您的 AI 助手。

### 自定义端口配置（systemd 方式）

如果服务器上 25808 端口已被占用，可以修改为其他端口。

编辑服务文件：

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

在 `ExecStart` 前添加环境变量：

```ini
[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME
Environment="AIONUI_PORT=8080"
ExecStart=/usr/bin/AionUi --webui --remote
Restart=on-failure
RestartSec=10
```

重启服务：

```bash
sudo systemctl daemon-reload
sudo systemctl restart aionui-webui.service
```

---

## 🔑 密码管理

### 重置管理员密码

如果您忘记管理员密码，可以在终端运行 `--resetpass` 命令：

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

## 📝 命令行选项总结

| 选项             | 描述                     |
| ---------------- | ------------------------ |
| `--webui`        | 启动 WebUI 模式          |
| `--remote`       | 允许远程网络访问         |
| `--webui --remote` | 组合两个标志              |
| `--resetpass`    | 重置管理员密码（见上文） |

---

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

