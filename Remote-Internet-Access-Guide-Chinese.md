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

## 📋 方案对比

### 简单来说

| 方案 | 一句话说明 | 适合谁 |
|:---:|:---|:---|
| **🔐 Tailscale** | 安装软件，登录账号，就能用 | **所有人（最推荐）** |
| **🔄 反向代理** | 需要域名，配置 Nginx，比较麻烦 | 有域名，会配置服务器的人 |
| **🔌 端口转发** | 需要公网 IP，在路由器上设置 | 有公网 IP，会设置路由器的人 |
| **🌐 内网穿透** | 需要一台有公网 IP 的服务器 | 有 VPS 服务器的人 |

### 💡 Tailscale 和其他方案的区别

**Tailscale：**
- 装个软件就行，不要钱，不需要服务器
- 设备之间直接连，速度快

**其他方案（内网穿透）：**
- 需要自己买服务器，还要配置，比较麻烦
- 数据要经过服务器中转，可能慢一点

### 详细对比

| 方案 | 难不难？ | 安全吗？ | 需要什么？ | 推荐度 |
|:---:|:---:|:---:|:---|:---:|
| **Tailscale** | ⭐ 很简单 | ⭐⭐⭐⭐⭐ 很安全 | 只需要安装软件 | ⭐⭐⭐⭐⭐ |
| **反向代理** | ⭐⭐⭐ 有点难 | ⭐⭐⭐⭐⭐ 很安全 | 需要域名和服务器 | ⭐⭐⭐⭐ |
| **端口转发** | ⭐⭐ 中等 | ⭐⭐⭐ 一般 | 需要公网 IP | ⭐⭐⭐ |
| **内网穿透** | ⭐⭐ 中等 | ⭐⭐⭐⭐ 较安全 | 需要 VPS 服务器 | ⭐⭐⭐ |

---

## 📑 快速导航

| [📋 方案对比](#方案对比) | [🔐 Tailscale（推荐）](#方案一使用-tailscale最推荐) | [🔄 反向代理](#方案二使用反向代理) |
|:---:|:---:|:---:|
| [🔌 端口转发](#方案三配置路由器端口转发) | [🌐 内网穿透](#方案四使用内网穿透工具) | [🔒 安全建议](#安全建议) |
| [🛠️ 故障排除](#故障排除) |

---

<a id="方案一使用-tailscale最推荐"></a>
## 🔐 方案一：使用 Tailscale（最推荐）

### 为什么推荐 Tailscale？

- ✅ **超级简单**：就像装个软件，登录账号，就能用了
- ✅ **完全免费**：个人用不要钱
- ✅ **很安全**：所有数据都是加密的
- ✅ **速度快**：设备之间直接连，不用经过中转
- ✅ **不需要服务器**：不用自己买服务器，也不用配置路由器

### Tailscale 是什么？

**简单说**：Tailscale 就像给你的所有设备（电脑、手机）连上同一个"虚拟 WiFi"。

- 不管你的设备在哪里（家里、公司、外面），只要都装了 Tailscale，它们就能互相访问
- 就像这些设备都在同一个房间里一样

**和其他方案的区别：**
- **其他方案**：需要自己买服务器，或者配置路由器，比较麻烦
- **Tailscale**：装个软件就行，什么都不用配置

### 什么时候用？

- 想在公司访问家里的电脑
- 想用手机（用流量）访问家里的服务器
- 不想折腾路由器，不想买服务器
- 想要最简单的方法

---

### 怎么用？（5 步搞定）

#### 第 1 步：在运行 AionUi 的电脑上装 Tailscale

**Windows：**
1. 打开浏览器，访问：https://tailscale.com/download
2. 下载 Windows 版本
3. 安装，然后打开 Tailscale
4. 用邮箱注册账号（如果还没有的话），然后登录

**Mac：**
1. 打开浏览器，访问：https://tailscale.com/download
2. 下载 Mac 版本
3. 安装，然后打开 Tailscale
4. 用邮箱注册账号（如果还没有的话），然后登录

**Linux：**
打开终端，复制粘贴这行命令：
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
然后按提示登录账号

**手机（Android/iOS）：**
- 去应用商店搜索 "Tailscale" 下载
- 安装后打开，用同一个账号登录

#### 第 2 步：在要访问的电脑/手机上装 Tailscale

在你想要访问 AionUi 的设备上（比如手机、另一台电脑），也按照第 1 步装 Tailscale，**用同一个账号登录**。

#### 第 3 步：启动 AionUi

在运行 AionUi 的电脑上，打开命令行（Windows 是 PowerShell，Mac/Linux 是终端），输入：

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

#### 第 4 步：查看 Tailscale 给的 IP 地址

在运行 AionUi 的电脑上，打开命令行，输入：

**Windows：**
```cmd
tailscale ip
```

**Mac/Linux：**
```bash
tailscale ip
```

会显示一个类似 `100.123.45.67` 的地址，记住这个地址。

#### 第 5 步：在浏览器里访问

在手机或另一台电脑上，打开浏览器，输入：

```
http://100.123.45.67:25808
```

把 `100.123.45.67` 换成第 4 步看到的地址。

然后就能看到 AionUi 的登录页面了！

---

### 小技巧

**查看所有连上的设备：**
在命令行输入 `tailscale status`，能看到所有用同一个账号登录的设备。

**用设备名字访问：**
如果给你的电脑起了名字（比如叫"我的电脑"），也可以用名字访问，不用记 IP 地址。

**其他功能：**
Tailscale 还有很多高级功能，但上面这些就够用了。如果以后需要，再去查文档。

---

<a id="方案二使用反向代理"></a>
## 🔄 方案二：使用反向代理

使用 Nginx 或 Caddy 作为反向代理，可以轻松配置 HTTPS 和域名访问。

### 前置要求

- 已注册域名（可选，但推荐）
- 服务器有公网 IP 或已配置内网穿透
- 已安装 Nginx 或 Caddy

### 使用 Nginx 配置

#### 步骤 1：安装 Nginx

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install nginx -y

# CentOS/RHEL
sudo yum install nginx -y

# macOS
brew install nginx
```

#### 步骤 2：配置反向代理

创建配置文件 `/etc/nginx/sites-available/aionui`（Linux）或 `/usr/local/etc/nginx/servers/aionui`（macOS）：

```nginx
server {
    listen 80;
    server_name your-domain.com;  # 替换为您的域名或 IP

    location / {
        proxy_pass http://localhost:25808;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

#### 步骤 3：启用配置并重启 Nginx

```bash
# Linux
sudo ln -s /etc/nginx/sites-available/aionui /etc/nginx/sites-enabled/
sudo nginx -t  # 测试配置
sudo systemctl restart nginx

# macOS
sudo nginx -t
sudo nginx -s reload
```

#### 步骤 4：配置 SSL（使用 Let's Encrypt）

```bash
# 安装 Certbot
sudo apt install certbot python3-certbot-nginx -y  # Ubuntu/Debian
sudo yum install certbot python3-certbot-nginx -y  # CentOS/RHEL

# 获取证书
sudo certbot --nginx -d your-domain.com

# 自动续期（已自动配置）
```

### 使用 Caddy 配置（更简单）

#### 步骤 1：安装 Caddy

```bash
# 使用官方安装脚本
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

#### 步骤 2：创建 Caddyfile

创建 `/etc/caddy/Caddyfile`：

```
your-domain.com {
    reverse_proxy localhost:25808
}
```

#### 步骤 3：启动 Caddy

```bash
sudo systemctl enable caddy
sudo systemctl start caddy
```

Caddy 会自动获取并续期 SSL 证书！

---

<a id="方案三配置路由器端口转发"></a>
## 🔌 方案三：配置路由器端口转发

如果您有公网 IP，可以通过路由器端口转发实现外网访问。

### 步骤 1：获取公网 IP

访问 [ip.sb](https://ip.sb) 或运行：

```bash
curl ifconfig.me
```

### 步骤 2：配置路由器端口转发

1. 登录路由器管理界面（通常是 `192.168.1.1` 或 `192.168.0.1`）
2. 找到"端口转发"或"虚拟服务器"功能
3. 添加规则：
   - **外部端口**：`25808`（或自定义，如 `8080`）
   - **内部 IP**：运行 AionUi 的设备 IP（如 `192.168.1.100`）
   - **内部端口**：`25808`
   - **协议**：TCP

### 步骤 3：启动 AionUi 并启用远程访问

```bash
AionUi --webui --remote
```

### 步骤 4：从外网访问

在浏览器中打开：`http://您的公网IP:25808`

⚠️ **安全提示**：
- 建议修改默认端口（使用非标准端口）
- 使用强密码
- 考虑配置防火墙仅允许特定 IP 访问
- 强烈建议使用 HTTPS（通过反向代理）

---

<a id="方案四使用内网穿透工具"></a>
## 🌐 方案四：使用内网穿透工具

如果您没有公网 IP，可以使用内网穿透工具。

### 使用 frp（推荐）

#### 步骤 1：准备服务器和客户端

- **服务器端**：有公网 IP 的 VPS
- **客户端**：运行 AionUi 的设备

#### 步骤 2：服务器端配置

下载 frp 并创建 `frps.ini`：

```ini
[common]
bind_port = 7000
```

启动服务器：

```bash
./frps -c frps.ini
```

#### 步骤 3：客户端配置

创建 `frpc.ini`：

```ini
[common]
server_addr = 您的服务器IP
server_port = 7000

[aionui]
type = tcp
local_ip = 127.0.0.1
local_port = 25808
remote_port = 25808
```

启动客户端：

```bash
./frpc -c frpc.ini
```

#### 步骤 4：访问

通过 `http://服务器IP:25808` 访问

### 使用其他内网穿透服务

- **Ngrok**：`ngrok http 25808`
- **Cloudflare Tunnel**：免费，支持 HTTPS
- **ZeroTier**：类似 Tailscale 的 VPN 方案

---

<a id="安全建议"></a>
## 🔒 安全建议

⚠️ **重要安全提示**：

1. **使用 HTTPS**：通过反向代理配置 SSL 证书，或使用 Tailscale（自带加密）
2. **强密码**：使用复杂的管理员密码
3. **防火墙配置**：仅开放必要端口
4. **IP 白名单**：如果可能，限制访问来源 IP
5. **定期更新**：保持 AionUi 和系统更新
6. **监控日志**：定期检查访问日志

### Tailscale 安全优势

- ✅ 端到端加密，无需额外配置
- ✅ 基于 WireGuard，安全性高
- ✅ 只有授权设备可以访问
- ✅ 流量不经过 Tailscale 服务器（直连）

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

### 其他方案问题

**Q: 无法从外网访问？**

1. 检查防火墙是否开放端口
2. 确认路由器端口转发配置正确
3. 验证 AionUi 是否以 `--remote` 模式启动
4. 检查 ISP 是否屏蔽了端口（某些运营商屏蔽常用端口）

**Q: 连接不稳定？**

1. 检查网络延迟和带宽
2. 考虑使用 CDN 加速
3. 优化反向代理配置

**Q: 如何检查端口是否开放？**

```bash
# 使用 telnet 测试
telnet your-domain.com 25808

# 或使用 nc (netcat)
nc -zv your-domain.com 25808
```

**Q: 如何查看 Nginx 日志？**

```bash
# 访问日志
sudo tail -f /var/log/nginx/access.log

# 错误日志
sudo tail -f /var/log/nginx/error.log
```

**Q: SSL 证书续期失败怎么办？**

```bash
# 手动续期
sudo certbot renew

# 查看证书状态
sudo certbot certificates
```

---

## 🔗 相关资源

- [🌐 WebUI 配置指南](WebUI-Configuration-Guide-Chinese) - WebUI 基础配置
- [🔐 Tailscale 跨网络访问](WebUI-Configuration-Guide-Chinese#tailscale) - 使用 Tailscale 访问
- [🌍 局域网远程访问](WebUI-Configuration-Guide-Chinese#remote) - 同一网络内的远程访问
- [🖥️ 服务器部署](WebUI-Configuration-Guide-Chinese#server) - 服务器部署指南
- [Tailscale 官方文档](https://tailscale.com/kb/) - Tailscale 详细文档

---

**祝您成功配置远程外网访问！** 🚀
