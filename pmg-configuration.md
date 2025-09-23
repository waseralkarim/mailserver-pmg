## Proxmox Mail Gateway Installation

Proxmox Mail Gateway is an open-source email security platform based on Debian GNU/Linux. It protects your mail server from spam, viruses, trojans and phishing emails. The full featured mail proxy is deployed between the firewall and the internal mail server and allows to control all incoming and outgoing email traffic from a single platform with a central web-based management interface

**Operating System:** Debian 12  
**Web Interface Port:** `8006`  

---

### Step 1: Update the system

```bash
apt update && apt full-upgrade -y
```
(Optional) Reboot if the kernel was updated:

```bash
reboot
```

---

### Step 2: Add Proxmox repository

```bash
echo "deb http://download.proxmox.com/debian/pmg bookworm pmg-no-subscription" > /etc/apt/sources.list.d/pmg.list
```

---

### Step 3: Add Proxmox GPG key

```bash
wget http://download.proxmox.com/debian/proxmox-release-bookworm.gpg -O- | gpg --dearmor -o /etc/apt/trusted.gpg.d/proxmox-release.gpg
```

---

### Step 4: Update again

```bash
apt update
```

---

### Step 5: Install PMG

```bash
apt install proxmox-mailgateway -y
```

---

### Step 6: Access Web Interface

Open your browser:

```
https://<PMG-IP>:8006
```

- Login with:
    - **User**: `root`
    - **Password**: (same as your server’s root password)

## PMG Admin Panel Settings

Inside the PMG web UI:

1. **Configuration > Mail Proxy > Default Relay**
    - Set IP Address of your iRedMail server (e.g., `X.X.X.X`)
2. **Configuration > Mail Proxy > Relay Domains**
    - Add relay domain (e.g., `example.com`)
3. **Configuration > Mail Proxy > Transports**
    - Add transport: domain (`example.com`) → host (`mail.example.com`)

## Set a Valid FQDN for PMG

### Step 1: Set Hostname

```bash
hostnamectl set-hostname pmg.example.com
```

### Step 2: Edit `/etc/hosts`

Make sure it contains:

```
127.0.0.1       localhost
X.X.X.X         pmg.example.com pmg
```

### Step 3: Restart Postfix

```bash
systemctl restart postfix
```

---

## Update Postfix `myhostname` on PMG

Edit `/etc/postfix/main.cf` and ensure:

```
myhostname = pmg.example.com
```

Reload Postfix if modified:

```bash
postfix reload
```

---

## Allow PMG IP in iRedMail (if not auto-configured)

On the iRedMail server, edit Postfix config:

```bash
sudo nano /etc/postfix/main.cf
```

Find the `mynetworks` line and add PMG’s IP:

```
mynetworks = 127.0.0.1 [::1] <PMG-IP>
```

Save the file, then restart Postfix:

```bash
sudo systemctl restart postfix
```
At this point, PMG should act as a gateway (filter) in front of iRedMail, handling spam/virus filtering before relaying to your main mail server.
