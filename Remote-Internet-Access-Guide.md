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

<a id="solution-comparison"></a>
## 📋 Solution Comparison

### Quick Overview

| Solution | One-Sentence Description | Who Should Use |
|:---:|:---|:---|
| **🔐 Tailscale** | Install software, log in, and you're done | **Everyone (Most Recommended)** |
| **🔄 Reverse Proxy** | Requires domain, configure Nginx, more complex | People with domain and server knowledge |
| **🔌 Port Forwarding** | Requires public IP, configure router | People with public IP and router access |
| **🌐 Tunneling** | Requires a server with public IP | People with VPS server |

### 💡 Tailscale vs Other Solutions

**Tailscale:**
- Just install software, free, no server needed
- Devices connect directly, fast speed

**Other Solutions (Tunneling):**
- Need to buy and configure your own server, more complex
- Data goes through server relay, may be slower

### Detailed Comparison

| Solution | Difficulty | Security | Requirements | Recommendation |
|:---:|:---:|:---:|:---|:---:|
| **Tailscale** | ⭐ Very Easy | ⭐⭐⭐⭐⭐ Very Secure | Just install software | ⭐⭐⭐⭐⭐ |
| **Reverse Proxy** | ⭐⭐⭐ Somewhat Hard | ⭐⭐⭐⭐⭐ Very Secure | Domain and server | ⭐⭐⭐⭐ |
| **Port Forwarding** | ⭐⭐ Medium | ⭐⭐⭐ Average | Public IP | ⭐⭐⭐ |
| **Tunneling** | ⭐⭐ Medium | ⭐⭐⭐⭐ Fairly Secure | VPS server | ⭐⭐⭐ |

---

## 📑 Quick Navigation

| [📋 Solution Comparison](#solution-comparison) | [🔐 Tailscale (Recommended)](#solution-1-tailscale-most-recommended) | [🔄 Reverse Proxy](#solution-2-reverse-proxy) |
|:---:|:---:|:---:|
| [🔌 Port Forwarding](#solution-3-router-port-forwarding) | [🌐 Tunneling](#solution-4-tunneling-tools) | [🔒 Security Tips](#security-recommendations) |
| [🛠️ Troubleshooting](#troubleshooting) |

---

<a id="solution-1-tailscale-most-recommended"></a>
## 🔐 Solution 1: Using Tailscale (Most Recommended)

### Why Tailscale?

- ✅ **Super Simple**: Just install software, log in, and you're done
- ✅ **Completely Free**: Free for personal use
- ✅ **Very Secure**: All data is encrypted
- ✅ **Fast Speed**: Devices connect directly, no relay
- ✅ **No Server Needed**: No need to buy a server or configure router

### What is Tailscale?

**Simple explanation**: Tailscale is like connecting all your devices (computers, phones) to the same "virtual WiFi".

- No matter where your devices are (home, office, outside), as long as they all have Tailscale installed, they can access each other
- It's like all these devices are in the same room

**Difference from other solutions:**
- **Other solutions**: Need to buy your own server or configure router, more complex
- **Tailscale**: Just install software, no configuration needed

### When to Use?

- Want to access home computer from office
- Want to access home server from phone (using cellular data)
- Don't want to mess with router, don't want to buy server
- Want the simplest method

---

### How to Use? (5 Steps)

#### Step 1: Install Tailscale on the Computer Running AionUi

**Windows:**
1. Open browser, visit: https://tailscale.com/download
2. Download Windows version
3. Install, then open Tailscale
4. Register an account with email (if you don't have one), then log in

**Mac:**
1. Open browser, visit: https://tailscale.com/download
2. Download Mac version
3. Install, then open Tailscale
4. Register an account with email (if you don't have one), then log in

**Linux:**
Open terminal, copy and paste this command:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Then follow the prompts to log in

**Mobile (Android/iOS):**
- Search for "Tailscale" in app store and download
- After installation, open it and log in with the same account

#### Step 2: Install Tailscale on the Device You Want to Access From

On the device where you want to access AionUi (like phone, another computer), also install Tailscale following Step 1, and **log in with the same account**.

#### Step 3: Start AionUi

On the computer running AionUi, open command line (PowerShell on Windows, Terminal on Mac/Linux), enter:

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

#### Step 4: Check the IP Address Assigned by Tailscale

On the computer running AionUi, open command line, enter:

**Windows:**
```cmd
tailscale ip
```

**Mac/Linux:**
```bash
tailscale ip
```

It will show an address like `100.123.45.67`, remember this address.

#### Step 5: Access in Browser

On your phone or another computer, open browser, enter:

```
http://100.123.45.67:25808
```

Replace `100.123.45.67` with the address from Step 4.

Then you'll see the AionUi login page!

---

### Tips

**View all connected devices:**
Enter `tailscale status` in command line to see all devices logged in with the same account.

**Access using device name:**
If you named your computer (like "My Computer"), you can also access using the name instead of remembering the IP address.

**Other features:**
Tailscale has many advanced features, but the above is enough. If you need more later, check the documentation.

---

<a id="solution-2-reverse-proxy"></a>
## 🔄 Solution 2: Reverse Proxy

Using Nginx or Caddy as a reverse proxy makes it easy to configure HTTPS and domain access.

### Prerequisites

- Registered domain (optional but recommended)
- Server with public IP or tunneling configured
- Nginx or Caddy installed

### Using Nginx Configuration

#### Step 1: Install Nginx

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install nginx -y

# CentOS/RHEL
sudo yum install nginx -y

# macOS
brew install nginx
```

#### Step 2: Configure Reverse Proxy

Create configuration file `/etc/nginx/sites-available/aionui` (Linux) or `/usr/local/etc/nginx/servers/aionui` (macOS):

```nginx
server {
    listen 80;
    server_name your-domain.com;  # Replace with your domain or IP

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

#### Step 3: Enable Configuration and Restart Nginx

```bash
# Linux
sudo ln -s /etc/nginx/sites-available/aionui /etc/nginx/sites-enabled/
sudo nginx -t  # Test configuration
sudo systemctl restart nginx

# macOS
sudo nginx -t
sudo nginx -s reload
```

#### Step 4: Configure SSL (Using Let's Encrypt)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx -y  # Ubuntu/Debian
sudo yum install certbot python3-certbot-nginx -y  # CentOS/RHEL

# Get certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal (automatically configured)
```

### Using Caddy Configuration (Simpler)

#### Step 1: Install Caddy

```bash
# Using official install script
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

#### Step 2: Create Caddyfile

Create `/etc/caddy/Caddyfile`:

```
your-domain.com {
    reverse_proxy localhost:25808
}
```

#### Step 3: Start Caddy

```bash
sudo systemctl enable caddy
sudo systemctl start caddy
```

Caddy will automatically obtain and renew SSL certificates!

---

<a id="solution-3-router-port-forwarding"></a>
## 🔌 Solution 3: Router Port Forwarding

If you have a public IP, you can enable internet access through router port forwarding.

### Step 1: Get Public IP

Visit [ip.sb](https://ip.sb) or run:

```bash
curl ifconfig.me
```

### Step 2: Configure Router Port Forwarding

1. Log into router admin interface (usually `192.168.1.1` or `192.168.0.1`)
2. Find "Port Forwarding" or "Virtual Server" feature
3. Add rule:
   - **External Port**: `25808` (or custom, e.g., `8080`)
   - **Internal IP**: IP of device running AionUi (e.g., `192.168.1.100`)
   - **Internal Port**: `25808`
   - **Protocol**: TCP

### Step 3: Start AionUi with Remote Access

```bash
AionUi --webui --remote
```

### Step 4: Access from Internet

Open in browser: `http://Your-Public-IP:25808`

⚠️ **Security Tips**:
- Consider changing default port (use non-standard port)
- Use strong passwords
- Consider configuring firewall to allow only specific IPs
- Strongly recommend using HTTPS (via reverse proxy)

---

<a id="solution-4-tunneling-tools"></a>
## 🌐 Solution 4: Tunneling Tools

If you don't have a public IP, you can use tunneling tools.

### Using frp (Recommended)

#### Step 1: Prepare Server and Client

- **Server**: VPS with public IP
- **Client**: Device running AionUi

#### Step 2: Server Configuration

Download frp and create `frps.ini`:

```ini
[common]
bind_port = 7000
```

Start server:

```bash
./frps -c frps.ini
```

#### Step 3: Client Configuration

Create `frpc.ini`:

```ini
[common]
server_addr = Your-Server-IP
server_port = 7000

[aionui]
type = tcp
local_ip = 127.0.0.1
local_port = 25808
remote_port = 25808
```

Start client:

```bash
./frpc -c frpc.ini
```

#### Step 4: Access

Access via `http://Server-IP:25808`

### Other Tunneling Services

- **Ngrok**: `ngrok http 25808`
- **Cloudflare Tunnel**: Free, supports HTTPS
- **ZeroTier**: VPN solution similar to Tailscale

---

<a id="security-recommendations"></a>
## 🔒 Security Recommendations

⚠️ **Important Security Tips**:

1. **Use HTTPS**: Configure SSL certificate via reverse proxy, or use Tailscale (built-in encryption)
2. **Strong Passwords**: Use complex admin passwords
3. **Firewall Configuration**: Only open necessary ports
4. **IP Whitelist**: If possible, restrict access source IPs
5. **Regular Updates**: Keep AionUi and system updated
6. **Monitor Logs**: Regularly check access logs

### Tailscale Security Advantages

- ✅ End-to-end encryption, no additional configuration needed
- ✅ Based on WireGuard, high security
- ✅ Only authorized devices can access
- ✅ Traffic doesn't go through Tailscale servers (direct connection)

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

### Other Solution Issues

**Q: Cannot access from internet?**

1. Check if firewall has opened the port
2. Verify router port forwarding configuration is correct
3. Confirm AionUi is started with `--remote` flag
4. Check if ISP blocks the port (some ISPs block common ports)

**Q: Unstable connection?**

1. Check network latency and bandwidth
2. Consider using CDN for acceleration
3. Optimize reverse proxy configuration

**Q: How to check if port is open?**

```bash
# Using telnet test
telnet your-domain.com 25808

# Or using nc (netcat)
nc -zv your-domain.com 25808
```

**Q: How to view Nginx logs?**

```bash
# Access log
sudo tail -f /var/log/nginx/access.log

# Error log
sudo tail -f /var/log/nginx/error.log
```

**Q: SSL certificate renewal failed?**

```bash
# Manual renewal
sudo certbot renew

# View certificate status
sudo certbot certificates
```

---

## 🔗 Related Resources

- [🌐 WebUI Configuration Guide](WebUI-Configuration-Guide) - WebUI basic configuration
- [🔐 Tailscale Cross-Network Access](WebUI-Configuration-Guide#tailscale) - Using Tailscale for access
- [🌍 LAN Remote Access](WebUI-Configuration-Guide#remote) - Remote access within same network
- [🖥️ Server Deployment](WebUI-Configuration-Guide#server) - Server deployment guide
- [Tailscale Official Documentation](https://tailscale.com/kb/) - Tailscale detailed documentation

---

**Happy configuring remote internet access!** 🚀

