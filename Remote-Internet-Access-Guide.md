# 🌐 AionUi Remote Internet Access Tutorial

This tutorial explains how to configure AionUi for internet access, allowing you to access your AionUi instance from anywhere on the internet.

**[English](Remote-Internet-Access-Guide)** | [简体中文](Remote-Internet-Access-Guide-Chinese)

---

<div align="center">
  <img src="assets/Images/remote-telegram.png" alt="Remote Access Illustration" width="600" />
</div>

---

> 💡 **Turn AionUi into Your 24/7 Remote Assistant**
> 
> With this tutorial, you can easily configure AionUi's remote access features to achieve:
> - 🌐 **Access from Anywhere**: Access your AionUi instance from anywhere with internet
> - 📱 **Convenient Login**: Support QR code scan for one-click login, no need to remember complex passwords
> - ⚡ **Quick Setup**: Complete configuration and start using in just 3-5 minutes
> 
> Whether accessing your home server while traveling or enabling remote collaboration for team members, it's all easy to achieve!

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
| **3. [Server Deployment](#solution-2-server-deployment)** | 24/7 operation, public access | Deploy on cloud server, access directly via public IP | [View Guide →](#solution-2-server-deployment) |

> 💡 **How to Choose?**
> - Using on same WiFi → Choose **LAN Connection**
> - Access from office to home, or mobile using cellular data → Choose **Remote Software (Tailscale)**
> - Need 24/7 operation or public internet access → Choose **Server Deployment**

> 🤖 **Or just ask your AionUi Agent.** Tailscale is the easiest path for most
> people, but it isn't the only one — and it has trade-offs (account required,
> derp routing, exit-node bandwidth, corporate networks blocking it, etc.).
> Open a conversation in AionUi and describe your environment ("I'm on a home
> network behind CGNAT", "I have a VPS with a public IP and a domain", "I want
> a private link with no third-party account", "I need HTTPS"). The agent can
> evaluate the options — Tailscale, ZeroTier, Cloudflare Tunnel, FRP, ngrok,
> reverse-proxy on a VPS, OpenVPN/WireGuard, SSH tunnel — and help you set up
> whichever one actually fits your situation. The walkthroughs below stay as
> reference.

> ⚠️ **Note**: WebUI currently supports single user (admin) only. Multiple people can access using the same admin account, but separate user accounts are not supported yet.

---

<a id="solution-comparison"></a>
## 📋 Solution Comparison

### Quick Overview

| Solution | One-Sentence Description | Who Should Use |
|:---:|:---|:---|
| **🔐 Tailscale** | Install software, log in, and you're done | People who need cross-network access |
| **🖥️ Server Deployment** | Deploy on cloud server for direct internet access | People with cloud server, need 24/7 operation or public access |

### Detailed Comparison

| Solution | Difficulty | Requirements | Use Case |
|:---:|:---:|:---|:---|
| **Tailscale** | ⭐ Very Easy | Install software | Cross-network access, personal use |
| **Server Deployment** | ⭐⭐ Medium | Cloud server | 24/7 operation, public internet access |

---

<a id="solution-1-tailscale-most-recommended"></a>
## 🔐 Solution 1: Using Tailscale

### When to Use?

- Want to access AionUi at home from office
- Want to access AionUi at home from phone (using cellular data)
- Need cross-network access

---

### How to Use?

<video width="100%" controls>
  <source src="assets/video/1月26日(1).mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

> 💡 **Video Tutorial**: The video above demonstrates the complete configuration process. If the video cannot play, please refer to the text steps below.

#### Step 1: Start WebUI in AionUi Interface

On the computer running AionUi, open the AionUi application and start the WebUI service from the interface:

1. Open the AionUi application
2. Click **"WebUI"** in the left menu
3. In the WebUI settings page:
   - Toggle on **"Enable WebUI"** switch
   - Toggle on **"Allow LAN Access"** switch
4. After starting successfully, the interface will display:
   - Access URL (e.g., `http://192.168.2.XXX:25808`)
   - Login information (username and password)

<div align="center">
  <img src="assets/Images/remote-webuisetting1.png" alt="AionUi WebUI Settings" width="600" />
</div>

> 💡 **Tip**: If you prefer using the command line, you can also start with `--webui --remote` parameter (see "Alternative: Command Line Start" below).

#### Step 2: Install and Log in to Tailscale on the Computer Running AionUi

1. Visit download page: **https://tailscale.com/download**
2. Download and install Tailscale desktop version
3. Open Tailscale and log in with your account (register if you don't have an account)

<div align="center">
  <img src="assets/Images/remote-tail-download.png" alt="Tailscale Download Page" width="600" />
</div>

#### Step 3: Get Tailscale IP and Combine Access URL

After successful login, Tailscale will assign a virtual IP address to your device (typically in the format `100.x.x.x`).

In the Tailscale client interface, you can see the IP address assigned to the current device:

<div align="center">
  <img src="assets/Images/remote-tail-desktop.png" alt="Tailscale IP Address Display" width="600" />
</div>

**Combine Access URL**:
- Copy the Tailscale IP address (e.g., `100.XX.5.123`)
- Add port number `:25808` after it
- Complete access URL format: `http://100.XX.5.123:25808`

> ⚠️ **Important**:
> - **Use the Tailscale IP address of the device where you want to run AionUi**
> - **Access URL format**: `http://Tailscale-IP-Address:25808`
> - **Example**: If the Tailscale IP is `100.XX.5.123`, then the access URL is `http://100.XX.5.123:25808`

> 💡 **Tip**: You can also run `tailscale ip` in the command line to view the IP address.

#### Step 4: Install and Log in to Tailscale on Remote Device (Mobile)

On the device you want to access AionUi from (using mobile phone as example), you need to complete the following:

| Step | Instructions |
|:---:|:---|
| **1. Install Tailscale** | Search for "Tailscale" in your phone's app store and download<br>Or visit **https://tailscale.com/download** to download mobile version |
| **2. Log in to Tailscale** | Open Tailscale app<br>Log in with the **same account as in Step 2**<br>Make sure it shows as "Connected" |

<div align="center">
  <img src="assets/Images/remote-tail-login-1.png" alt="Mobile Tailscale Login" width="300" />
</div>

#### Step 5: Access AionUi in Remote Device Browser

1. **Open Browser**: Open your phone browser (Safari, Chrome, etc.)

2. **Enter Access URL**: Enter the access URL you combined in Step 3:

   ```
   http://100.XX.5.123:25808
   ```
   
   Replace `100.XX.5.123` with the actual Tailscale IP address you got in Step 3.

3. **View Login Page**: After entering the address, you'll see the AionUi login page

   <div align="center">
     <img src="assets/Images/remote-tail-login-page.jpg" alt="AionUi Login Page" width="300" />
   </div>

4. **Login**: There are two login methods

   **Method 1: QR Code Scan One-Click Login (Recommended)** ⭐
   
   - On the login page, scan the QR code with your phone to log in instantly without entering a password
   - More convenient and faster, recommended to use this method
   
   <div align="center">
     <img src="assets/Images/scan qr code.png" alt="Scan QR Code to Login" width="300" />
   </div>
   
   **Method 2: Username and Password Login**
   
   - Username: `admin`
   - Password: initial password shown in Step 1 WebUI settings
   
   <div align="center">
     <img src="assets/Images/remote-cheak-password.png" alt="Check Password" width="300" />
   </div>

5. **Enter Chat Interface**: After successful login, you'll enter the AionUi chat interface. Now you can use AionUi on your phone

   <div align="center">
     <img src="assets/Images/remote-tail-talk-homepage.jpg" alt="AionUi Chat Interface" width="300" />
   </div>

6. **Start Conversation**: After starting a conversation, you can begin chatting with AionUi

   <div align="center">
     <img src="assets/Images/remote-tail-talk-chatdetail.jpg" alt="AionUi Conversation Interface" width="300" />
   </div>

> 💡 **Tips**:
> - If you can't access, check if Tailscale on both devices shows as "Connected"
> - Make sure "Allow LAN Access" is enabled on the device running AionUi
> - On first access, the browser may show a security warning, which is normal - click "Continue" to proceed

---

### Alternative: Command Line Start

If you prefer using the command line to start WebUI, you can use the following commands on the computer running AionUi:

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

After starting successfully, the terminal will display the access URL and initial password.

---

### Common Commands

- Get IP: `tailscale ip`
- Check device status: `tailscale status`

---

<a id="solution-2-server-deployment"></a>
## 🖥️ Solution 2: Server Deployment

If you have a cloud server (e.g., AWS, Alibaba Cloud, Tencent Cloud, etc.), you can deploy AionUi directly on the server for public internet access.

### When to Use?

- Need 24/7 operation
- Need stable public internet access
- Have cloud server resources
- Want to access from anywhere via public IP

> ⚠️ **Note**: WebUI currently supports single user (admin) only. Multiple people can access using the same admin account, but separate user accounts are not supported yet.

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
- ✅ **Stable and Reliable**: Cloud servers typically have better network and stability
- ✅ **Public Network Access**: Access your AionUi instance directly via public IP or domain
- ✅ **Remote Access**: Access your AionUi instance from anywhere

> ⚠️ **Note**: WebUI currently supports single user (admin) only. Multi-user functionality is under development.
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

