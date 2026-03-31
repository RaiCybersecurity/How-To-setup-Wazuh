# Wazuh SIEM Setup on Ubuntu Server

A complete guide to deploying **Wazuh 4.12** (the latest release) as an all-in-one single-node installation on Ubuntu Server (22.04 LTS or 24.04 LTS). This covers everything from system prep to connecting your first agent.

---

## 📋 Table of Contents

1. [What is Wazuh?](#what-is-wazuh)
2. [Architecture Overview](#architecture-overview)
3. [System Requirements](#system-requirements)
4. [Pre-Installation](#pre-installation)
5. [Install Wazuh (All-in-One)](#install-wazuh-all-in-one)
6. [Access the Dashboard](#access-the-dashboard)
7. [Connect a Linux Agent](#connect-a-linux-agent)
8. [Connect a Windows Agent](#connect-a-windows-agent)
9. [Firewall / Port Reference](#firewall--port-reference)
10. [Useful Commands](#useful-commands)
11. [Troubleshooting](#troubleshooting)
12. [Uninstall](#uninstall)

---

## What is Wazuh?

Wazuh is a **free, open-source security platform** that combines:

- **SIEM** (Security Information and Event Management) — centralised log collection and alerting
- **XDR** (Extended Detection and Response) — endpoint threat detection and automated response
- **File Integrity Monitoring (FIM)** — detects changes to files and directories
- **Vulnerability Detection** — scans agents for known CVEs
- **Security Configuration Assessment (SCA)** — checks hosts against hardening benchmarks
- **Compliance** — built-in rules for PCI-DSS, HIPAA, GDPR, NIST

It consists of three central components installed on the server and a lightweight agent installed on each monitored endpoint.

---

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│              Ubuntu Server (this guide)      │
│                                             │
│  ┌─────────────┐  ┌──────────┐  ┌────────┐  │
│  │ Wazuh       │  │ Wazuh    │  │ Wazuh  │  │
│  │ Indexer     │←─│ Manager  │  │ Dash-  │  │
│  │ (OpenSearch)│  │(+Filebeat│  │ board  │  │
│  └─────────────┘  └──────────┘  └────────┘  │
└──────────────────────────┬──────────────────┘
                           │ agent traffic (1514/tcp)
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
    Linux Agent      Windows Agent    macOS Agent
```

| Component | Role |
|-----------|------|
| **Wazuh Indexer** | Stores and indexes all security events (OpenSearch-based) |
| **Wazuh Manager** | Receives agent data, applies rules, generates alerts |
| **Wazuh Dashboard** | Web UI for visualisation, alerting and management |
| **Wazuh Agent** | Lightweight process on each monitored endpoint |

---

## System Requirements

### Server (all-in-one)

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 4 cores | 8+ cores |
| RAM | 8 GB | 16 GB |
| Disk | 50 GB | 100 GB+ |
| OS | Ubuntu 22.04 LTS or 24.04 LTS (64-bit) | Ubuntu 24.04 LTS |
| Network | Static IP strongly recommended | — |

> **Note:** The Indexer (OpenSearch) is the most resource-hungry component. Allocate more RAM if you plan to monitor many agents or retain logs for longer periods.

### Agent (each monitored endpoint)

- Any modern Linux, Windows, or macOS system
- ~200 MB disk space, ~50 MB RAM

---

## Pre-Installation

### 1. Update the system

Always start with a fully updated server to avoid dependency conflicts.

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Set a static hostname (optional but recommended)

A stable hostname makes certificate and cluster configuration cleaner.

```bash
sudo hostnamectl set-hostname wazuh-server
exec bash   # reload the shell so the hostname is reflected in the prompt
```

### 3. Set the correct timezone

Wazuh correlates events by timestamp — wrong timezone causes confusing alert times.

```bash
sudo timedatectl set-timezone Australia/Sydney   # replace with your timezone
timedatectl                                       # verify
```

Find your timezone string with: `timedatectl list-timezones | grep <City>`

### 4. Configure a static IP (if not already set)

> Skip this if your server already has a static IP (common on cloud VMs).

Find your network interface name:

```bash
ip a
```

Edit the Netplan config (adjust the filename to match what's on your system):

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Replace the contents with:

```yaml
network:
  version: 2
  ethernets:
    ens3:              # replace with your actual interface name
      dhcp4: false
      addresses:
        - 192.168.1.100/24      # your desired static IP/subnet
      routes:
        - to: default
          via: 192.168.1.1      # your gateway
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Apply the change:

```bash
sudo netplan apply
```

### 5. Install prerequisites

The installation script needs these utilities. They are typically already present on a fresh Ubuntu install but it is safer to confirm:

```bash
sudo apt install -y curl apt-transport-https unzip wget gnupg2
```

---

## Install Wazuh (All-in-One)

Wazuh provides an **official installation assistant script** that installs and configures all three central components (Indexer, Manager, Dashboard) automatically with a single command.

> This is the method recommended by the Wazuh project for single-node deployments.

### Step 1 — Download the installer

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh
```

`-sO` downloads the file silently and saves it with the original filename (`wazuh-install.sh`).

### Step 2 — Run the all-in-one installation

```bash
sudo bash ./wazuh-install.sh -a
```

The `-a` flag means **all-in-one** — it installs the Indexer, Manager (with Filebeat), and Dashboard on this single host.

This process takes **5–15 minutes** depending on your hardware and network speed. You will see live output as each component is installed and configured. Do not close the terminal.

When it finishes you will see something like:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<YOUR_SERVER_IP>
      User: admin
      Password: <GENERATED_PASSWORD>
INFO: Installation finished.
```

**Save those credentials immediately.** If you miss them, see the next step.

### Step 3 — Retrieve credentials (if you missed them)

The passwords are saved inside a tar archive created during installation:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

This prints all component passwords to the terminal. The one you need to log into the dashboard is the `admin` password.

### Step 4 — Disable the Wazuh repository (recommended)

This prevents `apt upgrade` from accidentally upgrading Wazuh before you are ready. Upgrade Wazuh intentionally, not accidentally.

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

---

## Access the Dashboard

### 1. Open the dashboard in your browser

Navigate to:

```
https://<YOUR_SERVER_IP>
```

Replace `<YOUR_SERVER_IP>` with the actual IP of your Ubuntu server (the same one you set as static, or your cloud VM's public IP).

> **"Your connection is not private" warning** — this is expected. Wazuh uses a self-signed TLS certificate by default. Click **Advanced → Proceed** (Chrome) or **Accept the Risk and Continue** (Firefox).

### 2. Log in

- **Username:** `admin`
- **Password:** the password from the installation summary (or from `wazuh-passwords.txt`)

### 3. What you are looking at

| Section | Purpose |
|---------|---------|
| **Home** | Overview of active agents, top alerts, and recent events |
| **Threat Hunting** | Query and explore all collected events |
| **Security Events** | Aggregated alerts with severity and rule info |
| **Integrity Monitoring** | File change alerts (FIM) |
| **Vulnerabilities** | CVEs detected across your agents |
| **SCA** | Security Configuration Assessment results |
| **Agents** | Manage and view all connected agents |

---

## Connect a Linux Agent

Every endpoint you want to monitor needs the Wazuh agent installed. The easiest way to get the exact correct command for your OS version is through the dashboard:

**Dashboard → Agents → Deploy new agent**

Select your OS, paste in your server IP, and the dashboard generates the exact install command. Or follow the manual steps below for Ubuntu/Debian endpoints.

### Step 1 — Add the Wazuh repository on the agent machine

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && \
  chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt update
```

### Step 2 — Install the agent and point it at your server

Replace `<WAZUH_MANAGER_IP>` with the IP address of your Wazuh server. Replace `<AGENT_NAME>` with any descriptive name for this endpoint (e.g. `web-server-01`).

```bash
sudo WAZUH_MANAGER='<WAZUH_MANAGER_IP>' WAZUH_AGENT_NAME='<AGENT_NAME>' apt install wazuh-agent -y
```

### Step 3 — Enable and start the agent service

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Step 4 — Verify the agent is running

```bash
sudo systemctl status wazuh-agent
```

You should see `active (running)`. Within a minute or two, the agent will appear in the **Agents** section of the Wazuh dashboard with status **Active**.

### Step 5 — Disable the Wazuh repository on the agent (recommended)

Same reasoning as the server — prevents accidental upgrades:

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

---

## Connect a Windows Agent

### Step 1 — Download the installer

On your Windows machine, open PowerShell as Administrator and run:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.12.0-1.msi -OutFile wazuh-agent.msi
```

Or download it directly from: `https://packages.wazuh.com/4.x/windows/wazuh-agent-4.12.0-1.msi`

### Step 2 — Install with silent deployment

In an elevated (Administrator) PowerShell prompt, replace the values in angle brackets:

```powershell
.\wazuh-agent.msi /q WAZUH_MANAGER="<WAZUH_MANAGER_IP>" WAZUH_AGENT_NAME="<AGENT_NAME>"
```

### Step 3 — Start the agent service

```powershell
NET START WazuhSvc
```

The agent will register with the manager automatically and appear in the dashboard within a few minutes.

---

## Firewall / Port Reference

If you have `ufw` enabled (common on Ubuntu) or a cloud security group/firewall, open these ports on the **Wazuh server**:

```bash
# Allow the Wazuh dashboard (HTTPS)
sudo ufw allow 443/tcp

# Allow agent communication
sudo ufw allow 1514/tcp
sudo ufw allow 1514/udp

# Allow agent enrollment
sudo ufw allow 1515/tcp

# Allow Wazuh API (optional, for scripts/integrations)
sudo ufw allow 55000/tcp

# Apply and check
sudo ufw enable
sudo ufw status
```

| Port | Protocol | Component | Purpose |
|------|----------|-----------|---------|
| 443 | TCP | Dashboard | Web UI (HTTPS) |
| 1514 | TCP/UDP | Manager | Agent event forwarding |
| 1515 | TCP | Manager | Agent auto-enrollment |
| 1516 | TCP | Manager | Wazuh cluster (multi-node only) |
| 9200 | TCP | Indexer | REST API (localhost only by default) |
| 9300 | TCP | Indexer | Cluster transport (localhost only) |
| 55000 | TCP | Manager | Wazuh REST API |

---

## Useful Commands

### Service management

```bash
# Check all Wazuh services at once
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat

# Restart a specific component
sudo systemctl restart wazuh-manager
sudo systemctl restart wazuh-indexer
sudo systemctl restart wazuh-dashboard

# View live manager logs
sudo tail -f /var/ossec/logs/ossec.log

# View live alerts
sudo tail -f /var/ossec/logs/alerts/alerts.log

# View live JSON alerts (useful for integrations)
sudo tail -f /var/ossec/logs/alerts/alerts.json
```

### Agent management (run on the server)

```bash
# List all agents and their status
sudo /var/ossec/bin/manage_agents -l

# Check agent connection status via the API
sudo /var/ossec/bin/agent_control -l
```

### Password management

```bash
# Re-display all passwords
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt

# Change the admin dashboard password
sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh \
  -u admin -p '<NEW_PASSWORD>'
```

### Wazuh API (optional)

The Wazuh REST API runs on port 55000 and allows automation:

```bash
# Get an API token (replace credentials if changed)
TOKEN=$(curl -s -u wazuh-wui:wazuh-wui -k \
  -X POST "https://localhost:55000/security/user/authenticate" | \
  python3 -c "import sys,json; print(json.load(sys.stdin)['data']['token'])")

# List agents via API
curl -s -k -X GET "https://localhost:55000/agents" \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
```

---

## Troubleshooting

### Dashboard does not load / shows blank page

The Indexer may still be initialising. Wait 2–3 minutes and refresh. If it still fails:

```bash
sudo systemctl status wazuh-indexer
sudo journalctl -u wazuh-indexer --no-pager -n 50
```

A common cause is insufficient RAM. The Indexer requires at least 4 GB to start reliably. Increase your server RAM or add swap:

```bash
# Add 4 GB swap file
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Then restart services
sudo systemctl restart wazuh-indexer
sudo systemctl restart wazuh-dashboard
```

### Agent shows as "Disconnected" in dashboard

1. Confirm the agent service is running: `sudo systemctl status wazuh-agent`
2. Confirm port 1514 is open on the server firewall (see Firewall section above)
3. Confirm the manager IP in the agent config is correct:

```bash
sudo grep "<address>" /var/ossec/etc/ossec.conf
```

If it is wrong, edit the file and restart the agent:

```bash
sudo nano /var/ossec/etc/ossec.conf   # fix the <address> field
sudo systemctl restart wazuh-agent
```

### "ERROR: hostname 'wazuh-server' could not be resolved" during installation

The installer writes hostnames into certificates. Make sure your hostname resolves locally:

```bash
echo "127.0.0.1 wazuh-server" | sudo tee -a /etc/hosts
```

Then re-run the installer.

### Installation fails with "not enough space"

The Indexer needs room for its data files. Ensure you have at least 20 GB free:

```bash
df -h /
```

If low, expand the disk or clean up space before retrying.

---

## Uninstall

To completely remove Wazuh from the server (this deletes **all data**):

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh
sudo bash ./wazuh-install.sh --uninstall
```

To remove a Wazuh agent from a Linux endpoint:

```bash
sudo apt remove wazuh-agent -y
sudo rm -rf /var/ossec
```

---

## References

- [Official Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Wazuh Quickstart Guide](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh Agent Deployment (Linux)](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
- [Wazuh Release Notes 4.12.0](https://documentation.wazuh.com/current/release-notes/release-4-12-0.html)
- [Wazuh GitHub](https://github.com/wazuh/wazuh)

---



