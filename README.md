# 🛡️ Mini-SOC Home Lab: Real-Time SSH Brute-Force Detection & MITRE ATT&CK Mapping with Wazuh

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh_4.14-005571?style=for-the-badge&logo=wazuh&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Endpoint-Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Adversary-Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-T1110_Brute_Force-red?style=for-the-badge)

## 📋 Executive Summary

This project demonstrates the end-to-end deployment of a **Security Operations Center (SOC) home lab** built to ingest endpoint telemetry, detect credential-access attacks in real time, and map security events to the **MITRE ATT&CK** framework.

Using **Wazuh** as a centralized SIEM/XDR platform, an **Ubuntu Server** endpoint running OpenSSH was onboarded and monitored against simulated reconnaissance and automated SSH password brute-force attacks launched from **Kali Linux**.

---

## 🏗️ Lab Architecture & Network Topology

All three virtual machines operate on an isolated **VirtualBox Bridged Network (`192.168.178.0/24`)** to simulate realistic internal enterprise segmentation.

```text
+-----------------------------------+
|        Kali Linux (Attacker)      |
|          192.168.178.77           |
|   Tools: Nmap, THC-Hydra (SSH)    |
+-----------------+-----------------+
                  |
                  |  TCP/22 (SSH Brute-Force Traffic)
                  v
+-----------------------------------+
|      Ubuntu Server (Target)       |
|   Hostname: ubuntu-target         |
|          192.168.178.76           |
|  Services: OpenSSH, Wazuh Agent   |
+-----------------+-----------------+
                  |
                  |  TCP/1514 & 1515 (Encrypted Agent Telemetry)
                  v
+-----------------------------------+
|      Wazuh Manager & Dashboard    |
|          192.168.178.73           |
|  SIEM Indexing, Rules, MITRE Map  |
+-----------------------------------+
```

| Role | Operating System | Hostname | IP Address | Key Components |
| :--- | :--- | :--- | :--- | :--- |
| **SIEM / XDR Server** | Wazuh OVA (Linux) | `wazuh-server` | `192.168.178.73` | Wazuh Manager, Indexer, Dashboard |
| **Monitored Endpoint** | Ubuntu Server | `ubuntu-target` | `192.168.178.76` | OpenSSH Server, Wazuh Agent `4.14.11` |
| **Adversary Machine** | Kali Linux | `kali` | `192.168.178.77` | `nmap`, `hydra` |

---

## 🚀 Implementation Walkthrough

### 1. Endpoint Onboarding (`ubuntu-target`)
The Wazuh agent was deployed to the Ubuntu Server endpoint, configured to report to the Wazuh Manager (`192.168.178.73`), and enabled as a persistent `systemd` service:

```bash
wget -4 https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb
sudo WAZUH_MANAGER='192.168.178.73' WAZUH_AGENT_NAME='ubuntu-target' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
sudo systemctl daemon-reload && sudo systemctl enable --now wazuh-agent
```

![Active Wazuh Agent](screenshots/Active%20Wazuh%20Agent.PNG)
![VirtualBox Lab Architecture](screenshots/VirtualBox%20Lab%20Architecture.PNG)
![Wazuh Security Events Alert Detection](screenshots/Wazuh%20Security%20Events%20Alert%20Detection.PNG)

---

### 2. Adversary Simulation (Reconnaissance & Brute Force)
From the Kali Linux attacker machine (`192.168.178.77`), an active service discovery scan followed by a 15-attempt SSH dictionary attack was executed against the `laflame` account on `192.168.178.76`:

```bash
# Service enumeration
nmap -sV -T4 192.168.178.76

# Automated SSH credential brute-force simulation
hydra -l laflame -P mini_pass.txt ssh://192.168.178.76 -t 4 -V
```

![Hydra SSH Brute-Force Attack](screenshots/Hydra%20SSH%20Brute-Force%20Attack.PNG)

---

### 3. SIEM Detection & Log Telemetry Analysis
Wazuh ingested `/var/log/auth.log` in real time, correlating individual authentication failures into high-severity brute-force alerts:

| Rule ID | Severity Level | Rule Description | Trigger Condition |
| :--- | :--- | :--- | :--- |
| **`5760`** | Level 5 (Medium) | `sshd: authentication failed.` | Individual failed SSH password login attempt |
| **`5557`** | Level 5 (Medium) | `unix_chkpwd: Password check failed.` | Local PAM module authentication rejection |
| **`2502`** | **Level 10 (High)** | `syslog: User missed the password more than one time` | Aggregated rapid failed login attempts from a single source |

#### JSON Event Telemetry Highlights
Inspecting the raw JSON alert confirmed full attribution of the attack vector:
* **Target Agent:** `ubuntu-target` (`192.168.178.76`)
* **Attacker Source IP (`data.srcip`):** `192.168.178.77`
* **Targeted Account (`data.dstuser`):** `laflame`
* **Alert Severity (`rule.level`):** `10`

![Alert JSON Details Part 1](screenshots/Alert%20JSON%20Details%20Part%201.PNG)
![Alert JSON Details Part 2](screenshots/Alert%20JSON%20Details%20Part%202.PNG)

---

### 4. MITRE ATT&CK Framework Mapping
Wazuh automatically enriched the telemetry and mapped the brute-force activity to the **MITRE ATT&CK** knowledge base:

* **Tactic:** Credential Access (`TA0006`)
* **Technique:** Brute Force (`T1110`) — **7 alerts**
* **Sub-Technique:** Password Guessing (`T1110.001`) — **51 alerts**

![MITRE ATT&CK Matrix Mapping](screenshots/MITRE%20ATT&CK%20Matrix%20Mapping.PNG)

---

## 🛡️ Incident Response & Hardening Recommendations

Following detection and triage, the following defensive controls are recommended to remediate SSH brute-force exposure in production Linux environments:

1. **Enforce SSH Key-Based Authentication:** Disable password-based logins in `/etc/ssh/sshd_config` (`PasswordAuthentication no` and `PermitRootLogin no`) to eliminate credential guessing attacks.
2. **Enable Automated Active Response / Fail2Ban:** Configure Wazuh Active Response (`firewall-drop`) or `fail2ban` to automatically block source IPs exceeding 5 failed authentication attempts within 60 seconds.
3. **Network Segmentation & Bastion Access:** Restrict TCP port `22` ingress via host firewall (`ufw`) or security groups so SSH is reachable only from trusted administrative jump hosts or VPN subnets.

---

## 🛠️ Skills Demonstrated
* **SIEM & XDR Deployment:** Wazuh Manager administration, Linux agent enrollment, and log pipeline validation.
* **Threat Detection & Triage:** Analyzing SSH/PAM authentication logs, rule severity escalation, and JSON event inspection.
* **Threat Intelligence Alignment:** Mapping adversary behavior to MITRE ATT&CK (`TA0006` / `T1110` / `T1110.001`).
* **Adversary Emulation & Linux Administration:** Network troubleshooting, service management (`systemd`), Nmap enumeration, and Hydra testing.
