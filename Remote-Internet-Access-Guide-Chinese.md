# 🌐 AionUi 远程外网连接教程

本教程详细介绍如何配置 AionUi 的公网访问，让您可以从互联网任何地方访问您的 AionUi 实例。

[English](Remote-Internet-Access-Guide) | **[简体中文](Remote-Internet-Access-Guide-Chinese)**

---

## 🎯 适用场景

- 出差时访问家里的服务器
- 让团队成员远程访问
- 从任何有网络的地方使用 AionUi
- 部署在云服务器上供多人使用
- 公司电脑访问家里服务器
- 手机用流量访问

---

## 🔗 AionUi 的 3 种远程连接方式

AionUi 支持三种远程连接方式，根据您的使用场景选择：

| 连接方式 | 适用场景 | 说明 | 详细教程 |
|:---:|:---|:---|:---|
| **1. [局域网连接](WebUI-Configuration-Guide-Chinese#remote)** | 同一 WiFi/局域网内的设备访问 | 手机和电脑连同一个 WiFi，使用 `--remote` 参数即可 | [查看教程 →](WebUI-Configuration-Guide-Chinese#remote) |
| **2. [远程软件（Tailscale）](#方案一使用-tailscale最推荐)** | 跨网络访问（如公司访问家里） | 使用 Tailscale 等 VPN 软件，无需公网 IP 和服务器 | [查看教程 →](#方案一使用-tailscale最推荐) |
| **3. [服务器部署](#方案二服务器部署)** | 多人使用、24/7 运行 | 在云服务器上部署，直接通过公网 IP 访问 | [查看教程 →](#方案二服务器部署) |

> 💡 **如何选择？**
> - 同一 WiFi 下使用 → 选择**局域网连接**
> - 想从公司访问家里，或手机用流量访问 → 选择**远程软件（Tailscale）**
> - 需要多人使用或 24/7 运行 → 选择**服务器部署**

---

## 📋 方案对比

### 简单来说

| 方案 | 一句话说明 | 适合谁 |
|:---:|:---|:---|
| **🔐 Tailscale** | 安装软件，登录账号，就能用 | 需要跨网络访问的人 |
| **🖥️ 服务器部署** | 在云服务器上部署，直接公网访问 | 有云服务器，需要多人使用的人 |

### 💡 两种方案的区别

**Tailscale：**
- 安装软件，登录账号即可使用
- 适合跨网络访问（如公司访问家里）
- 适合个人使用

**服务器部署：**
- 需要购买云服务器（如阿里云、腾讯云等）
- 部署后可以直接通过公网 IP 或域名访问
- 适合多人使用，24/7 运行

### 详细对比

| 方案 | 难不难？ | 需要什么？ | 适用场景 |
|:---:|:---:|:---|:---|
| **Tailscale** | ⭐ 很简单 | 安装软件 | 跨网络访问，个人使用 |
| **服务器部署** | ⭐⭐ 中等 | 云服务器 | 多人使用，24/7 运行 |

---

## 📑 快速导航

| [📋 方案对比](#方案对比) | [🔐 Tailscale](#方案一使用-tailscale最推荐) | [🖥️ 服务器部署](#方案二服务器部署) |
|:---:|:---:|:---:|
| [🔒 安全建议](#安全建议) | [🛠️ 故障排除](#故障排除) |

---

<a id="方案一使用-tailscale最推荐"></a>
## 🔐 方案一：使用 Tailscale

### 什么时候用？

- 想从公司访问家里的 AionUi
- 想用手机（用流量）访问家里的 AionUi
- 需要跨网络访问

---

### 怎么用？

#### 步骤 1：安装 Tailscale

在运行 AionUi 的电脑和要访问的设备上，都安装 Tailscale 并登录同一个账号。

访问下载页面：**https://tailscale.com/download**

![Tailscale 下载页面](assets/Images/remote-tail-download.png)

#### 步骤 2：启动 AionUi

在运行 AionUi 的电脑上，使用 `--remote` 参数启动：

**Windows：**
```cmd
AionUi.exe --webui --remote
```

**Mac：**
```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote
```

**Linux：**
```bash
AionUi --webui --remote
```

#### 步骤 3：获取 Tailscale IP 并访问

在运行 AionUi 的电脑上，运行 `tailscale ip` 获取 IP 地址（类似 `100.123.45.67`），然后在其他设备上访问：

```
http://100.123.45.67:25808
```

### 常用命令

- 查看 IP：`tailscale ip`
- 查看设备状态：`tailscale status`

---

<a id="方案二服务器部署"></a>
## 🖥️ 方案二：服务器部署

如果您有云服务器（如阿里云、腾讯云、AWS 等），可以直接在服务器上部署 AionUi，实现公网访问。

### 什么时候用？

- 需要多人同时使用
- 需要 24/7 运行
- 需要稳定的公网访问
- 有云服务器资源

### 前置要求

- 已购买云服务器（Linux 系统，推荐 Ubuntu）
- 服务器有公网 IP
- 已安装 AionUi

---

### 🐧 Linux 服务器部署（推荐）

#### 步骤 1：创建 systemd 服务文件

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

#### 步骤 2：添加配置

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

> 💡 **提示**：将 `YOUR_USERNAME` 和 `/usr/bin/AionUi` 替换为实际值。如果 AionUi 不在 `/usr/bin/`，请使用完整路径。

#### 步骤 3：启用并启动服务

```bash
sudo systemctl daemon-reload
sudo systemctl enable aionui-webui.service
sudo systemctl start aionui-webui.service
sudo systemctl status aionui-webui.service
```

#### 步骤 4：配置防火墙

开放端口 25808：

```bash
# Ubuntu/Debian (ufw)
sudo ufw allow 25808/tcp
sudo ufw reload

# CentOS/RHEL (firewalld)
sudo firewall-cmd --permanent --add-port=25808/tcp
sudo firewall-cmd --reload
```

#### 步骤 5：获取访问地址

查看服务日志获取访问地址：

```bash
sudo journalctl -u aionui-webui.service | grep "WebUI"
```

或者直接使用服务器公网 IP 访问：`http://您的服务器IP:25808`

**常用管理命令：**

- 查看日志：`sudo journalctl -u aionui-webui.service -f`
- 重启服务：`sudo systemctl restart aionui-webui.service`
- 停止服务：`sudo systemctl stop aionui-webui.service`
- 查看状态：`sudo systemctl status aionui-webui.service`

---

### 🍎 macOS 服务器部署

#### 步骤 1：创建 LaunchAgent 配置文件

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

#### 步骤 2：启动服务

```bash
launchctl load ~/Library/LaunchAgents/com.aionui.webui.plist
launchctl start com.aionui.webui
```

#### 步骤 3：配置防火墙

在"系统设置" → "网络" → "防火墙"中开放端口 25808。

---

### 💡 服务器部署的优势

- ✅ **24/7 运行**：服务器自动重启，无需手动维护
- ✅ **多人访问**：支持多个用户同时使用
- ✅ **稳定可靠**：云服务器通常有更好的网络和稳定性
- ✅ **公网访问**：直接通过公网 IP 或域名访问

---

<a id="安全建议"></a>
## 🔒 安全建议

⚠️ **重要安全提示**：

1. **使用强密码**：使用复杂的管理员密码
2. **防火墙配置**：仅开放必要端口（25808）
3. **云服务器安全组**：配置安全组规则，限制访问来源 IP（如果可能）
4. **定期更新**：保持 AionUi 和系统更新
5. **监控日志**：定期检查访问日志和服务状态
6. **Tailscale 加密**：使用 Tailscale 时自带端到端加密，无需额外配置

### 使用 Tailscale 的好处

- 配置简单，安装软件登录即可
- 数据加密传输
- 不需要额外配置路由器或服务器

---

<a id="故障排除"></a>
## 🛠️ 故障排除

### Tailscale 相关问题

**Q: 无法连接到 Tailscale 网络？**

1. 检查所有设备是否使用同一账号登录
2. 确认 Tailscale 客户端正在运行
3. 检查防火墙是否允许 Tailscale 流量
4. 尝试重启 Tailscale：`sudo tailscale restart`

**Q: 无法访问 AionUi？**

1. 确认 AionUi 以 `--remote` 模式启动
2. 检查 Tailscale IP 是否正确：`tailscale ip`
3. 确认端口 25808 未被占用
4. 尝试使用设备名称而非 IP 访问

**Q: 如何查看 Tailscale 连接状态？**

```bash
tailscale status
```

这会显示所有设备及其连接状态。

### 服务器部署相关问题

**Q: 服务无法启动？**

1. 检查 AionUi 路径是否正确：`which AionUi` 或 `whereis AionUi`
2. 检查用户权限：确保服务文件中的用户有执行权限
3. 查看详细错误：`sudo journalctl -u aionui-webui.service -n 50`

**Q: 无法从外网访问服务器？**

1. 检查防火墙是否开放端口 25808
2. 检查云服务器安全组规则是否允许 25808 端口
3. 确认 AionUi 以 `--remote` 模式启动
4. 验证服务是否正在运行：`sudo systemctl status aionui-webui.service`

**Q: 如何检查端口是否开放？**

```bash
# 使用 telnet 测试
telnet 您的服务器IP 25808

# 或使用 nc (netcat)
nc -zv 您的服务器IP 25808

# 检查本地端口监听
sudo netstat -tlnp | grep 25808
```

**Q: 服务自动重启失败？**

1. 检查日志查看具体错误：`sudo journalctl -u aionui-webui.service`
2. 确认 AionUi 可执行文件路径正确
3. 检查磁盘空间：`df -h`
4. 检查内存使用：`free -h`

---

## 🔗 相关资源

- [🌐 WebUI 配置指南](WebUI-Configuration-Guide-Chinese) - WebUI 基础配置
- [🔐 Tailscale 跨网络访问](WebUI-Configuration-Guide-Chinese#tailscale) - 使用 Tailscale 访问
- [🌍 局域网远程访问](WebUI-Configuration-Guide-Chinese#remote) - 同一网络内的远程访问
- [🖥️ 服务器部署](WebUI-Configuration-Guide-Chinese#server) - 服务器部署指南
- [Tailscale 官方文档](https://tailscale.com/kb/) - Tailscale 详细文档

---

**祝您成功配置远程外网访问！** 🚀
