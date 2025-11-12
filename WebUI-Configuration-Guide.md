# 🌐 AionUi WebUI Configuration Guide

This guide covers how to configure and use AionUi in WebUI mode, enabling browser-based access and remote connections to your local AI assistant.

**[English](WebUI-Configuration-Guide)** | [简体中文](WebUI-Configuration-Guide-Chinese)

## 🎯 What is WebUI Mode?

WebUI mode transforms AionUi into a web-accessible application, allowing you to:

- **Access from Any Browser**: Use AionUi from Chrome, Firefox, Safari, Edge, or any modern browser
- **Remote Control Your AI Assistant**: Access AionUi from any device on your network! Whether you're on your phone, tablet, or another computer, just open a web browser and connect to your AionUi instance running on your main machine
- **Secure Login Required**: Your AI conversations and data are protected with user authentication. You'll need to create a login account and password to access WebUI mode, ensuring only authorized users can use your AI assistant
- **Works on Servers Too**: Perfect for running AionUi on Linux servers without a desktop environment. Your AI assistant can now run 24/7 on your server and you can access it remotely from anywhere
- **Smart Network Detection**: The system automatically detects and displays the best network address for you to connect. On servers, it shows your public IP; on local machines, it shows your local network address
- **Your Data Stays Safe**: All your conversations, settings, and configurations are securely stored locally using SQLite database. Your data never leaves your machine unless you choose to share it

Default access URL: `http://localhost:25808` (port may vary)

---

## 🚀 Quick Start

### Step 1: Start WebUI Mode

---

#### Windows

**Open Command Prompt or PowerShell, and run:**

Method 1: Using full path

```cmd
"C:\Program Files\AionUi\AionUi.exe" --webui
```

Method 2: If AionUi is in your PATH

```cmd
AionUi.exe --webui
```

---

#### macOS

**Open Terminal, and run:**

Method 1: Using full path

```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --webui
```

Method 2: Using open command

```bash
open -a AionUi --args --webui
```

---

#### Linux

**Open Terminal, and select the command based on your user type:**

Desktop Environment (Non-root User):

Local Access:

```bash
AionUi --webui
```

Network Access (LAN):

```bash
AionUi --webui --remote
```

Alternative Methods:

Using system path:

```bash
AionUi --webui
```

Or using full path:

```bash
/usr/bin/AionUi --webui
```

For AppImage:

```bash
./AionUi-*.AppImage --webui
```

---

**Root User:**

If using root user, you need to add `--no-sandbox` flag.

Local Access:

```bash
sudo AionUi --webui --no-sandbox
```

Network Access (LAN):

```bash
sudo AionUi --webui --remote --no-sandbox
```


---


#### Android (Termux)

**Important Note**: Electron desktop mode is **not supported** on Android. However, you can run AionUi in WebUI mode using Termux with a prooted Linux environment.

> **Community Contribution**: This guide is contributed by [@Manamama](https://github.com/Manamama). Special thanks for making AionUi accessible on Android devices! 🙏
>
> **Original Tutorial**: [Running AionUi WebUI on Android via Termux + Proot Ubuntu](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)
>
> **Related Issues**: [#217 - Android Support Discussion](https://github.com/iOfficeAI/AionUi/issues/217)

### Prerequisites

- **Termux** from [F-Droid](https://f-droid.org/en/packages/com.termux/) (Google Play version is outdated and not recommended)
- **~5 GB free storage**
- **Internet connection**
- **Android 7.0+** (tested on Android 14)

### Installation Steps

#### 1. Install Termux and Update Packages

```bash
# Update package list
pkg update -y

# Install proot-distro
pkg install proot-distro -y
```

#### 2. Install Ubuntu via Proot

```bash
# Install Ubuntu rootfs
proot-distro install ubuntu

# Login to Ubuntu environment
proot-distro login ubuntu
```

#### 3. Install System Dependencies

```bash
# Update Ubuntu package list
apt update

# Install required dependencies
apt install -y \
    wget \
    libgtk-3-0 \
    libnss3 \
    libasound2 \
    libgbm1 \
    libxshmfence1 \
    ca-certificates

# Optional: Install additional libraries if needed
apt install -y \
    libx11-xcb1 \
    libxcomposite1 \
    libxdamage1 \
    libxrandr2 \
    libatk1.0-0 \
    libcups2
```

#### 4. Download and Install AionUi

```bash
# Download the ARM64 .deb package (replace VERSION with the actual version)
# Check latest version at: https://github.com/iOfficeAI/AionUi/releases
wget https://github.com/iOfficeAI/AionUi/releases/download/vVERSION/AionUi_VERSION_arm64.deb

# Example for v1.5.2:
wget https://github.com/iOfficeAI/AionUi/releases/download/v1.5.2/AionUi_1.5.2_arm64.deb

# Install the package
apt install -y ./AionUi_*.deb

# Verify installation
which AionUi
```

#### 5. Launch AionUi WebUI

```bash
# Start AionUi in WebUI mode with no-sandbox flag
AionUi --no-sandbox --webui
```

**Important**: The `--no-sandbox` flag is required in Termux/proot environments.

#### 6. Access the WebUI

Once started, open your browser and navigate to:

```
http://localhost:25808
```

**Note**: The default port is 25808. Check the terminal output if a different port is used.

### Expected Warnings (Non-Fatal)

You may see the following warnings in the terminal - these are normal and can be ignored:

```
[WARNING] Could not connect to session bus: Using X11 for dbus-daemon autolaunch was disabled at compile time
[ERROR] Failed to connect to the bus: Failed to connect to socket: No such file or directory
[WARNING] Multiple instances of the app detected, but not running on display server
```

These errors are related to D-Bus and X server, which are not needed for WebUI mode.

### Remote Access on LAN

To access AionUi from other devices on your local network:

```bash
# Start with --remote flag
AionUi --no-sandbox --webui --remote

# Find your Android device's IP address
# In Termux (outside proot):
# ifconfig or ip addr show
```

Access from other devices: `http://YOUR_ANDROID_IP:25808`

### Troubleshooting

#### Port Already in Use

If port 25808 is occupied:

```bash
# Specify a different port
AionUi --no-sandbox --webui --port 8080
```

#### Permission Denied Errors

```bash
# Ensure the binary has execute permissions
chmod +x /opt/AionUi/aionui
```

#### Out of Memory

AionUi requires sufficient RAM. Close other apps if you encounter memory issues.

#### Cannot Access from Browser

1. Check if AionUi is running: look for "Server started" message
2. Try using Termux's built-in browser or Chrome
3. Clear browser cache

### Performance Tips

1. **Use a lightweight browser** - Chrome or Firefox Focus recommended
2. **Close background apps** - Free up RAM for better performance
3. **Use WiFi** - More stable than mobile data for remote access
4. **Keep device charged** - Running AionUi consumes battery

### Tested Environment

- **Device**: Android 14
- **Termux Version**: 0.118.0
- **AionUi Version**: 1.5.2
- **Proot-distro**: Ubuntu (latest)

### Creating a Startup Script

For convenience, create a script to launch AionUi quickly:

```bash
# Create script in Ubuntu (proot)
cat > ~/start-aionui.sh << 'EOF'
#!/bin/bash
echo "Starting AionUi WebUI..."
AionUi --no-sandbox --webui --remote
EOF

# Make executable
chmod +x ~/start-aionui.sh

# Run anytime
./start-aionui.sh
```

### Quick Start Command (One-liner)

From Termux main shell:

```bash
proot-distro login ubuntu -- bash -c "AionUi --no-sandbox --webui --remote"
```

### Feedback and Improvements

If you encounter issues or have suggestions for improving Android support:

1. Check the [original community guide](https://gist.github.com/Manamama/b4f903c279b5e73bdad4c2c0a58d5ddd)
2. Report issues at [GitHub Issues #217](https://github.com/iOfficeAI/AionUi/issues/217)
3. Share your experience to help other Android users!

---

---

### Step 2: Access the Web Interface

After starting with the `--webui` flag, you'll see output like:

```
🚀 WebUI started / WebUI 已启动: http://localhost:25808
```

Simply open this URL in your browser. The application will automatically open your default browser when started.

---

### Step 3: First Login

On first launch, you'll see your initial credentials:

```
========================================
  ✅ Default admin user created!
========================================
  
  Username: admin
  Password: [random-password]
  
  🌐 Access URL: http://localhost:25808
  
========================================
```

**Important**: Copy the password immediately - you'll need it to log in!

---

## 🔐 Authentication Setup

### Default Credentials

When AionUi starts in WebUI mode for the first time, a default admin user is automatically created:

- **Username**: `admin`
- **Password**: Randomly generated 12-character password (displayed in console)

### Security Features

- **Rate Limiting**: Login attempts are rate-limited (5 attempts per 15 minutes)
- **Password Hashing**: Passwords are hashed using bcrypt
- **Session Tokens**: JWT tokens for secure session management
- **Cookie Protection**: HttpOnly and SameSite cookies for CSRF protection

### Adding Multiple Users

You can add more users through the WebUI:

1. Log in as admin
2. Navigate to User Settings
3. Add new users with custom credentials

---

## 🌍 Remote Access Configuration

### Enable Remote Access

To access AionUi from other devices on your network, add the `--remote` flag to your launch command:

#### Windows

Open **Command Prompt** or **PowerShell**, and run:

```cmd
"C:\Program Files\AionUi\AionUi.exe" --webui --remote
```

#### macOS

Open **Terminal**, and run:

```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --webui --remote
```

#### Linux

Open **Terminal**, and run:

```bash
AionUi --webui --remote
```

If using root user:

```bash
sudo AionUi --webui --remote --no-sandbox
```

### Finding Your IP Address

When remote mode is enabled, AionUi will display both local and network access URLs:

```
🚀 Local access / 本地访问: http://localhost:25808
🚀 Network access / 网络访问: http://192.168.1.100:25808
```

#### Find Your IP Address

**Windows:**

```cmd
ipconfig
```

Look for "IPv4 Address" under your active network adapter.

**macOS/Linux:**

```bash
ifconfig
# or
ip addr show
```

Look for `inet` address (e.g., `192.168.1.100`).

### Access from Other Devices

Once remote mode is enabled, you can access AionUi from any device on your local network:

1. Note your server's IP address and port
2. On your phone, tablet, or another computer, open a browser
3. Navigate to `http://YOUR_IP_ADDRESS:25808`
4. Log in with your credentials

### Security Considerations

⚠️ **Important**: Remote mode allows network access. Consider the following:

- **Use on Trusted Networks**: Only enable remote mode on networks you trust
- **Firewall Rules**: Set up firewall rules if needed
- **VPN Access**: For external access, use a VPN to your network

---

## 🖥️ Server Deployment

AionUi WebUI is perfect for 24/7 operation on servers, especially on Linux servers without a desktop environment. You can access your AI assistant from anywhere through a web browser.

### Why Deploy on a Server?

- **24/7 Continuous Operation**: No need to keep your local machine running
- **Remote Access**: Access your AI assistant from any device
- **Resource Sharing**: Server can be shared with your team
- **Automated Management**: System automatically restarts to keep the service stable

### macOS - Using LaunchAgent for Background Running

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

Load and start the service:

```bash
launchctl load ~/Library/LaunchAgents/com.aionui.webui.plist
launchctl start com.aionui.webui
```

#### Linux - Using systemd (Recommended)

This is the recommended method for Linux server deployment.

**1. Create Service Configuration File:**

Use a text editor to create the service file:

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

**2. Add the Following Configuration:**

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

**Important**: Replace `YOUR_USERNAME` with your actual username, and `/usr/bin/AionUi` with the actual installation path of AionUi.

**3. Enable and Start the Service:**

```bash
# Reload systemd configuration
sudo systemctl daemon-reload

# Enable auto-start on boot
sudo systemctl enable aionui-webui.service

# Start the service
sudo systemctl start aionui-webui.service

# Check service status
sudo systemctl status aionui-webui.service
```

**4. Manage the Service:**

View logs:

```bash
sudo journalctl -u aionui-webui.service -f
```

Stop the service:

```bash
sudo systemctl stop aionui-webui.service
```

Restart the service:

```bash
sudo systemctl restart aionui-webui.service
```

Disable auto-start:

```bash
sudo systemctl disable aionui-webui.service
```

**5. Find Access Address:**

After the service starts, the terminal will display the access address. You can also check through logs:

```bash
sudo journalctl -u aionui-webui.service | grep "WebUI"
```

You should see output like:

```
🚀 Local access / 本地访问: http://localhost:25808
🚀 Network access / 网络访问: http://YOUR_SERVER_IP:25808
```

Use the network access address to access your AI assistant from other devices.

### Custom Port Configuration (systemd method)

By default, AionUi uses port 25808. If port 25808 is already in use on your server, you can change it to another port.

Edit the service file:

```bash
sudo nano /etc/systemd/system/aionui-webui.service
```

Add environment variable before `ExecStart`:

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

Restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart aionui-webui.service
```

---

## 🔑 Password Management

### Reset Admin Password

If you forget your admin password, run the `--resetpass` command in terminal:

#### Windows

Open **Command Prompt** or **PowerShell**, and run:

**Reset admin password:**

```cmd
"C:\Program Files\AionUi\AionUi.exe" --resetpass
```

**Or for a specific user:**

```cmd
"C:\Program Files\AionUi\AionUi.exe" --resetpass username
```

#### macOS

Open **Terminal**, and run:

**Reset admin password:**

```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --resetpass
```

**Or for a specific user:**

```bash
/Applications/AionUi.app/Contents/MacOS/AionUi --resetpass username
```

#### Linux

Open **Terminal**, and run:

**Reset admin password:**

```bash
AionUi --resetpass
```

**Or for a specific user:**

```bash
AionUi --resetpass username
```

**What happens when you run `--resetpass`:**

1. Connects to the database
2. Finds the specified user (default: `admin`)
3. Generates a new random 12-character password
4. Updates the password hash in the database
5. Rotates the JWT secret (invalidating all previous tokens)
6. Displays the new password in the terminal

**After running `--resetpass`:**

1. Copy the new password from the terminal
2. Refresh your browser (Cmd+R or Ctrl+R)
3. You'll be redirected to the login page
4. Log in with the new password shown in the terminal

---

## 🛠️ Troubleshooting

### Port Already in Use

If port 25808 is already in use, AionUi will automatically try the next available port. Check the console output for the actual port number.

### Cannot Access from Browser

1. **Check if the application started successfully**
   - Look for "Server started on port XXXX" message in the console

2. **Try a different browser**
   - Chrome, Firefox, Safari, or Edge

3. **Clear browser cache**
   - Press `Ctrl+Shift+Delete` (Windows/Linux) or `Cmd+Shift+Delete` (macOS)

### Firewall Blocking Access

**Windows:**

```cmd
# Allow through Windows Firewall
netsh advfirewall firewall add rule name="AionUi WebUI" dir=in action=allow protocol=TCP localport=3000
```

**Linux (UFW):**

```bash
sudo ufw allow 3000/tcp
```

**macOS:**
- Go to **System Preferences** → **Security & Privacy** → **Firewall** → **Firewall Options** → Add AionUi

### Application Not Found

**Find application location:**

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
# or
find /usr/bin -name "AionUi" 2>/dev/null
```

### View Logs

**Windows (PowerShell):**

```powershell
& "C:\Program Files\AionUi\AionUi.exe" --webui 2>&1 | Tee-Object -FilePath aionui.log
```

**macOS/Linux:**

```bash
AionUi --webui 2>&1 | tee aionui.log
```

---

## 📝 Command Line Options Summary

| Option             | Description                           |
| ------------------ | ------------------------------------- |
| `--webui`          | Start in WebUI mode                  |
| `--remote`         | Allow remote network access           |
| `--webui --remote` | Combine both flags                    |
| `--resetpass`      | Reset admin password (usage above)    |

---

## 💡 Best Practices

### For Development

- Use `--webui` flag for quick testing
- Enable remote access only on local network
- Keep default admin password secure

### For Production

- Use systemd/LaunchAgent for automatic startup
- Set up firewall rules to restrict access
- Use VPN for external access
- Regularly update your password
- Keep AionUi updated to the latest version

### For Local Network Access

- Ensure all devices are on the same network
- Check your router settings if access doesn't work
- Use your computer's IP address for access

---

## 🔗 Related Resources

- [📖 Getting Started Guide](Getting-Started) - Initial setup and configuration
- [⚙️ LLM Configuration](LLM-Configuration) - Configure AI models
- [🤖 Multi-Agent Setup](ACP-Setup) - Integrate terminal AI agents
- [🔌 MCP Configuration](MCP-Configuration-Guide) - Model Context Protocol setup
- [❓ FAQ](FAQ) - Common issues and solutions

---

## 🌟 Features

### Security

- **HTTPS Ready**: Can be deployed behind a reverse proxy with SSL
- **Session Management**: Automatic session timeout after 24 hours
- **Rate Limiting**: Protection against brute force attacks
- **CSRF Protection**: Built-in cross-site request forgery protection

### Data Storage

- **Local SQLite Database**: All data stored locally
- **No Cloud Storage**: Your conversations never leave your computer
- **Privacy First**: Full control over your data

### Performance

- **Low Resource Usage**: Runs efficiently on most systems
- **WebSocket Real-time**: Real-time updates via WebSocket
- **Efficient Streaming**: Optimized response streaming

---

**Happy using AionUi in WebUI mode!** 🚀

