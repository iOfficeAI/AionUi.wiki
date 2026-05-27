# 🌐 AionUi 远程外网连接教程

本教程详细介绍如何配置 AionUi 的公网访问，让您可以从互联网任何地方访问您的 AionUi 实例。

[English](Remote-Internet-Access-Guide) | **[简体中文](Remote-Internet-Access-Guide-Chinese)**

---

<div align="center">
  <img src="assets/Images/remote-telegram.png" alt="远程访问示意图" width="600" />
</div>

---

> 💡 **将 AionUi 打造成您的 24/7 远程助手**
> 
> 通过本教程，您可以轻松配置 AionUi 的远程访问功能，实现：
> - 🌐 **随时随地访问**：从任何有网络的地方访问您的 AionUi 实例
> - 📱 **便捷登录**：支持扫描二维码一键登录，无需记忆复杂密码
> - ⚡ **快速配置**：3-5 分钟即可完成配置并开始使用
> 
> 无论是出差访问家里的服务器，还是让团队成员远程协作，都能轻松实现！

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
| **3. [服务器部署](#方案二服务器部署)** | 24/7 运行、公网访问 | 在云服务器上部署，直接通过公网 IP 访问 | [查看教程 →](#方案二服务器部署) |

> 💡 **如何选择？**
> - 同一 WiFi 下使用 → 选择**局域网连接**
> - 想从公司访问家里，或手机用流量访问 → 选择**远程软件（Tailscale）**
> - 需要 24/7 运行或公网访问 → 选择**服务器部署**

> 🤖 **或者，直接问问你的 AionUi Agent。** Tailscale 对大多数人来说是最省事的，
> 但它并不是唯一选项 —— 也有自己的取舍（需要账号、derp 中继路由、出口节点带宽、
> 部分公司网络会屏蔽等）。在 AionUi 里开一个会话，把你的环境告诉它（"我在家用
> 网络，运营商给的是 CGNAT 大内网"、"我有一台公网 IP 的 VPS 还有域名"、"我不
> 想依赖第三方账号，要做私有连接"、"我需要 HTTPS"），Agent 可以帮你评估各种
> 方案 —— Tailscale、ZeroTier、Cloudflare Tunnel、FRP、ngrok、VPS 上的反向
> 代理、OpenVPN/WireGuard、SSH 隧道 —— 并指导（或直接帮你）部署最贴合你情况
> 的那一种。下面的教程作为参考保留。

> ⚠️ **注意**：WebUI 目前仅支持单用户（admin）。多人可以使用同一个 admin 账号访问，但暂不支持创建多个独立用户账号。

---

## 📋 方案对比

### 简单来说

| 方案 | 一句话说明 | 适合谁 |
|:---:|:---|:---|
| **🔐 Tailscale** | 安装软件，登录账号，就能用 | 需要跨网络访问的人 |
| **🖥️ 服务器部署** | 在云服务器上部署，直接公网访问 | 有云服务器，需要 24/7 运行或公网访问的人 |

### 详细对比

| 方案 | 难不难？ | 需要什么？ | 适用场景 |
|:---:|:---:|:---|:---|
| **Tailscale** | ⭐ 很简单 | 安装软件 | 跨网络访问，个人使用 |
| **服务器部署** | ⭐⭐ 中等 | 云服务器 | 24/7 运行，公网访问 |

---

<a id="方案一使用-tailscale最推荐"></a>
## 🔐 方案一：使用 Tailscale

### 什么时候用？

- 想从公司访问家里的 AionUi
- 想用手机（用流量）访问家里的 AionUi
- 需要跨网络访问

---

### 怎么用？

<video width="100%" controls>
  <source src="assets/video/1月26日(1).mp4" type="video/mp4">
  您的浏览器不支持视频播放。
</video>

> 💡 **视频教程**：上面的视频演示了完整的配置流程。如果视频无法播放，请参考下方的文字步骤。

#### 步骤 1：在 AionUi 界面中启动 WebUI

在运行 AionUi 的电脑上，打开 AionUi 应用，在界面中启动 WebUI 服务：

1. 打开 AionUi 应用
2. 点击左侧菜单中的 **"WebUI"** 选项
3. 在 WebUI 设置页面中：
   - 打开 **"启用 WebUI"** 开关
   - 打开 **"允许局域网访问"** 开关
4. 启动成功后，界面会显示：
   - 访问地址（如：`http://192.168.2.XXX:25808`）
   - 登录信息（用户名和密码）

<div align="center">
  <img src="assets/Images/remote-webuisetting1.png" alt="AionUi WebUI 设置" width="600" />
</div>

> 💡 **提示**：如果你更喜欢使用命令行，也可以使用 `--webui --remote` 参数启动（详见下方"其他启动方式"）。

#### 步骤 2：在运行 AionUi 的电脑上安装并登录 Tailscale

1. 访问下载页面：**https://tailscale.com/download**
2. 下载并安装 Tailscale 桌面版
3. 打开 Tailscale 并登录你的账号（如果还没有账号，需要先注册）

<div align="center">
  <img src="assets/Images/remote-tail-download.png" alt="Tailscale 下载页面" width="600" />
</div>

#### 步骤 3：获取 Tailscale IP 并组合访问地址

登录成功后，Tailscale 会为你的设备分配一个虚拟 IP 地址（通常是 `100.x.x.x` 格式）。

在 Tailscale 客户端界面中，你可以看到分配给当前设备的 IP 地址：

<div align="center">
  <img src="assets/Images/remote-tail-desktop.png" alt="Tailscale 登录后显示的 IP 地址" width="600" />
</div>

**组合访问地址**：
- 复制 Tailscale IP 地址（如：`100.XX.5.123`）
- 在后面加上端口号 `:25808`
- 完整的访问地址格式：`http://100.XX.5.123:25808`

> ⚠️ **重要**：
> - **你想在哪个设备上运行 AionUi，就用那个设备的 Tailscale IP 地址**
> - **访问地址格式**：`http://Tailscale的IP地址:25808`
> - **示例**：如果 Tailscale IP 是 `100.XX.5.123`，那么访问地址就是 `http://100.XX.5.123:25808`

> 💡 **提示**：你也可以在命令行运行 `tailscale ip` 来查看 IP 地址。

#### 步骤 4：在远程设备（手机）上安装并登录 Tailscale

在要访问 AionUi 的设备上（以手机为例），需要完成以下操作：

| 步骤 | 操作说明 |
|:---:|:---|
| **1. 安装 Tailscale** | 在手机应用商店搜索 "Tailscale" 并下载安装<br>或访问 **https://tailscale.com/download** 下载手机版 |
| **2. 登录 Tailscale** | 打开 Tailscale 应用<br>使用**与步骤 2 中相同的账号**登录<br>确保显示为"已连接"状态 |

<div align="center">
  <img src="assets/Images/remote-tail-login-1.png" alt="手机登录 Tailscale" width="300" />
</div>

#### 步骤 5：在远程设备浏览器中访问 AionUi

1. **打开浏览器**：打开手机浏览器（Safari、Chrome 等）

2. **输入访问地址**：在地址栏输入步骤 3 中组合的访问地址：

   ```
   http://100.XX.5.123:25808
   ```
   
   把 `100.XX.5.123` 替换为步骤 3 中获取的实际 Tailscale IP 地址。

3. **查看登录页面**：输入地址后，会显示 AionUi 的登录页面

   <div align="center">
     <img src="assets/Images/remote-tail-login-page.jpg" alt="AionUi 登录页面" width="300" />
   </div>

4. **登录**：有两种登录方式

   **方式一：二维码扫描一键登录（推荐）** ⭐
   
   - 在登录页面使用手机扫描二维码，即可一键登录，无需输入密码
   - 更方便快捷，推荐使用此方式
   
   <div align="center">
     <img src="assets/Images/scan qr code.png" alt="扫描二维码登录" width="300" />
   </div>
   
   **方式二：用户名密码登录**
   
   - 用户名：`admin`
   - 密码：步骤 1 中 AionUi WebUI 设置界面显示的初始密码
   
   <div align="center">
     <img src="assets/Images/remote-cheak-password.png" alt="查看密码" width="300" />
   </div>

5. **进入聊天界面**：登录成功后，会进入 AionUi 的聊天界面，现在就可以在手机上使用 AionUi 了

   <div align="center">
     <img src="assets/Images/remote-tail-talk-homepage.jpg" alt="AionUi 聊天界面" width="300" />
   </div>

6. **开始对话**：发起会话后，就可以开始与 AionUi 对话了

   <div align="center">
     <img src="assets/Images/remote-tail-talk-chatdetail.jpg" alt="AionUi 会话界面" width="300" />
   </div>

> 💡 **提示**：
> - 如果无法访问，检查两台设备的 Tailscale 是否都显示为"已连接"
> - 确保运行 AionUi 的设备上已开启"允许局域网访问"选项
> - 首次访问时，浏览器可能会提示安全警告，这是正常的，点击"继续访问"即可

---

### 其他启动方式：命令行启动

如果你更喜欢使用命令行启动 WebUI，可以在运行 AionUi 的电脑上，使用以下命令：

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

启动成功后，终端会显示访问地址和初始密码。

---

### 常用命令

- 查看 IP：`tailscale ip`
- 查看设备状态：`tailscale status`

---

<a id="方案二服务器部署"></a>
## 🖥️ 方案二：服务器部署

如果您有云服务器（如阿里云、腾讯云、AWS 等），可以直接在服务器上部署 AionUi，实现公网访问。

### 什么时候用？

- 需要 24/7 运行
- 需要稳定的公网访问
- 有云服务器资源
- 希望从任何地方通过公网 IP 访问

> ⚠️ **注意**：WebUI 目前仅支持单用户（admin）。多人可以使用同一个 admin 账号访问，但暂不支持创建多个独立用户账号。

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
- ✅ **稳定可靠**：云服务器通常有更好的网络和稳定性
- ✅ **公网访问**：直接通过公网 IP 或域名访问
- ✅ **远程访问**：可以从任何地方访问您的 AionUi 实例

> ⚠️ **注意**：WebUI 目前仅支持单用户（admin）。多用户功能正在开发中。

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
