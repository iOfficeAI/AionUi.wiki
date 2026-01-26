# 🌐 AionUi Remote Internet Access Tutorial

This tutorial explains how to configure AionUi for internet access, allowing you to access your AionUi instance from anywhere on the internet.

**[English](Remote-Internet-Access-Guide)** | [简体中文](Remote-Internet-Access-Guide-Chinese)

---

## 🎯 Use Cases

- Access your home server while traveling
- Allow team members to access remotely
- Use AionUi from anywhere with internet
- Deploy on cloud server for multiple users
- Access home server from office computer
- Access from mobile phone using cellular data

---

## 🔗 AionUi's 3 Remote Connection Methods

AionUi supports three remote connection methods. Choose based on your use case:

| Connection Method | Use Case | Description | Detailed Guide |
|:---:|:---|:---|:---|
| **1. [LAN Connection](WebUI-Configuration-Guide#remote)** | Access from devices on same WiFi/LAN | Phone and computer on same WiFi, use `--remote` parameter | [View Guide →](WebUI-Configuration-Guide#remote) |
| **2. [Remote Software (Tailscale)](#solution-1-tailscale-most-recommended)** | Cross-network access (e.g., office to home) | Use VPN software like Tailscale, no public IP or server needed | [View Guide →](#solution-1-tailscale-most-recommended) |
| **3. [Server Deployment](#solution-2-server-deployment)** | Multi-user access, 24/7 operation | Deploy on cloud server, access directly via public IP | [View Guide →](#solution-2-server-deployment) |

> 💡 **How to Choose?**
> - Using on same WiFi → Choose **LAN Connection**
> - Access from office to home, or mobile using cellular data → Choose **Remote Software (Tailscale)**
> - Need multi-user access or 24/7 operation → Choose **Server Deployment**

---

<a id="solution-comparison"></a>
## 📋 Solution Comparison

### Quick Overview

| Solution | One-Sentence Description | Who Should Use |
|:---:|:---|:---|
| **🔐 Tailscale** | Install software, log in, and you're done | People who need cross-network access |
| **🖥️ Server Deployment** | Deploy on cloud server for direct internet access | People with cloud server, need multi-user access |

### 💡 Differences Between Two Solutions

**Tailscale:**
- Install software and log in to use
- Good for cross-network access (e.g., office to home)
- Good for personal use

**Server Deployment:**
- Need to purchase cloud server (e.g., AWS, Alibaba Cloud, etc.)
- After deployment, can access directly via public IP or domain
- Good for multi-user access, 24/7 operation

### Detailed Comparison

| Solution | Difficulty | Requirements | Use Case |
|:---:|:---:|:---|:---|
| **Tailscale** | ⭐ Very Easy | Install software | Cross-network access, personal use |
| **Server Deployment** | ⭐⭐ Medium | Cloud server | Multi-user access, 24/7 operation |

---

## 📑 Quick Navigation

| [📋 Solution Comparison](#solution-comparison) | [🔐 Tailscale](#solution-1-tailscale-most-recommended) | [🖥️ Server Deployment](#solution-2-server-deployment) |
|:---:|:---:|:---:|
| [🔒 Security Tips](#security-recommendations) | [🛠️ Troubleshooting](#troubleshooting) |

---

<a id="solution-1-tailscale-most-recommended"></a>
## 🔐 Solution 1: Using Tailscale

### When to Use?

- Want to access AionUi at home from office
- Want to access AionUi at home from phone (using cellular data)
- Need cross-network access

---

### How to Use?

#### Step 1: Install Tailscale

Install Tailscale on both the computer running AionUi and the device you want to access from, and log in with the same account.

Visit download page: **https://tailscale.com/download**

![Tailscale Download Page](assets/Images/remote-tail-download.png)

#### Step 2: Start AionUi

On the computer running AionUi, start with `--remote` parameter:

**Windows:**
```cmd
AionUi.exe --webui --remote
```

**Mac:**
```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote
```

**Linux:**
```bash
AionUi --webui --remote
```

#### Step 3: Get Tailscale IP and Access

On the computer running AionUi, run `tailscale ip` to get the IP address (like `100.123.45.67`), then access from other devices:

```
http://100.123.45.67:25808
```

### Common Commands

- Get IP: `tailscale ip`
- Check device status: `tailscale status`

---

<a id="solution-2-server-deployment"></a>
## 🖥️ Solution 2: Server Deployment

If you have a cloud server (e.g., AWS, Alibaba Cloud, Tencent Cloud, etc.), you can deploy AionUi directly on the server for public internet access.

### When to Use?

- Need multiple users to access simultaneously
- Need 24/7 operation
- Need stable public internet access
- Have cloud server resources

### Prerequisites

- Purchased cloud server (Linux system, Ubuntu recommended)
- Server has public IP
- AionUi installed

---

### 🐧 Linux Server Deployment (Recommended)

#### Step 1: Create systemd Service File

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

#### Step 2: Add Configuration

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

> 💡 **Tip**: Replace `YOUR_USERNAME` and `/usr/bin/AionUi` with actual values. If AionUi is not in `/usr/bin/`, use the full path.

#### Step 3: Enable and Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable aionui-webui.service
sudo systemctl start aionui-webui.service
sudo systemctl status aionui-webui.service
```

#### Step 4: Configure Firewall

Open port 25808:

```bash
# Ubuntu/Debian (ufw)
sudo ufw allow 25808/tcp
sudo ufw reload

# CentOS/RHEL (firewalld)
sudo firewall-cmd --permanent --add-port=25808/tcp
sudo firewall-cmd --reload
```

#### Step 5: Get Access Address

Check service logs for access address:

```bash
sudo journalctl -u aionui-webui.service | grep "WebUI"
```

Or directly access using server public IP: `http://Your-Server-IP:25808`

**Common Management Commands:**

- View logs: `sudo journalctl -u aionui-webui.service -f`
- Restart service: `sudo systemctl restart aionui-webui.service`
- Stop service: `sudo systemctl stop aionui-webui.service`
- Check status: `sudo systemctl status aionui-webui.service`

---

### 🍎 macOS Server Deployment

#### Step 1: Create LaunchAgent Configuration File

Create `~/Library/LaunchAgents/com.aionui.webui.plist`:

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

#### Step 2: Start Service

```bash
launchctl load ~/Library/LaunchAgents/com.aionui.webui.plist
launchctl start com.aionui.webui
```

#### Step 3: Configure Firewall

Open port 25808 in "System Settings" → "Network" → "Firewall".

---

### 💡 Server Deployment Advantages

- ✅ **24/7 Operation**: Server auto-restarts, no manual maintenance needed
- ✅ **Multi-user Access**: Supports multiple users simultaneously
- ✅ **Stable and Reliable**: Cloud servers typically have better network and stability
- ✅ **Public Internet Access**: Direct access via public IP or domain

---

<a id="security-recommendations"></a>
## 🔒 Security Recommendations

⚠️ **Important Security Tips**:

1. **Strong Passwords**: Use complex admin passwords
2. **Firewall Configuration**: Only open necessary ports (25808)
3. **Cloud Server Security Group**: Configure security group rules to restrict access source IPs (if possible)
4. **Regular Updates**: Keep AionUi and system updated
5. **Monitor Logs**: Regularly check access logs and service status
6. **Tailscale Encryption**: Using Tailscale provides built-in end-to-end encryption, no additional configuration needed

### Benefits of Using Tailscale

- Simple configuration, just install and log in
- Encrypted data transmission
- No need to configure router or server

---

<a id="troubleshooting"></a>
## 🛠️ Troubleshooting

### Tailscale Related Issues

**Q: Cannot connect to Tailscale network?**

1. Check if all devices are logged in with the same account
2. Confirm Tailscale client is running
3. Check if firewall allows Tailscale traffic
4. Try restarting Tailscale: `sudo tailscale restart`

**Q: Cannot access AionUi?**

1. Confirm AionUi is started with `--remote` flag
2. Check if Tailscale IP is correct: `tailscale ip`
3. Confirm port 25808 is not occupied
4. Try using device name instead of IP to access

**Q: How to check Tailscale connection status?**

```bash
tailscale status
```

This will show all devices and their connection status.

### Server Deployment Issues

**Q: Service cannot start?**

1. Check if AionUi path is correct: `which AionUi` or `whereis AionUi`
2. Check user permissions: Ensure the user in service file has execution permissions
3. View detailed errors: `sudo journalctl -u aionui-webui.service -n 50`

**Q: Cannot access server from internet?**

1. Check if firewall has opened port 25808
2. Check if cloud server security group rules allow port 25808
3. Confirm AionUi is started with `--remote` flag
4. Verify service is running: `sudo systemctl status aionui-webui.service`

**Q: How to check if port is open?**

```bash
# Using telnet test
telnet Your-Server-IP 25808

# Or using nc (netcat)
nc -zv Your-Server-IP 25808

# Check local port listening
sudo netstat -tlnp | grep 25808
```

**Q: Service auto-restart failed?**

1. Check logs for specific errors: `sudo journalctl -u aionui-webui.service`
2. Confirm AionUi executable path is correct
3. Check disk space: `df -h`
4. Check memory usage: `free -h`

---

## 🔗 Related Resources

- [🌐 WebUI Configuration Guide](WebUI-Configuration-Guide) - WebUI basic configuration
- [🔐 Tailscale Cross-Network Access](WebUI-Configuration-Guide#tailscale) - Using Tailscale for access
- [🌍 LAN Remote Access](WebUI-Configuration-Guide#remote) - Remote access within same network
- [🖥️ Server Deployment](WebUI-Configuration-Guide#server) - Server deployment guide
- [Tailscale Official Documentation](https://tailscale.com/kb/) - Tailscale detailed documentation

---

**Happy configuring remote internet access!** 🚀

