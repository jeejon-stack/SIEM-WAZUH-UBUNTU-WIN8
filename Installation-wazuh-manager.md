# Installing Wazuh Manager on Ubuntu

This guide walks you through installing and configuring the Wazuh Manager on an Ubuntu server. Wazuh Manager is the core component of your SIEM setup, responsible for collecting, analyzing, and alerting on security events from connected agents.

---

## 🧰 Prerequisites

- Ubuntu 20.04 or later
- Root or sudo access
- At least 4GB RAM and 2 CPU cores
- Internet access

---

## 🛠️ Step-by-Step Installation

### 1. Update the System

sudo apt update && sudo apt upgrade -y

### 2. Add wazuh Repository

curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo apt-key add -

echo "deb https://packages.wazuh.com/4.x/apt stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

### 3. Install wazuh manager

sudo apt update

sudo apt install wazuh-manager -y

### 4. Start and Enable the Service

sudo systemctl enable wazuh-manager

sudo systemctl start wazuh-manager

