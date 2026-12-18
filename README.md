# 🛡️ SOC Home Lab — Wazuh SIEM + Suricata IDS

A hands-on **Security Operations Center (SOC) home lab** that demonstrates centralized security monitoring and real-time **intrusion detection** using **Wazuh SIEM** and **Suricata IDS**. A **Kali Linux** attacker launches a controlled attack chain against a monitored endpoint over an isolated network, and every stage is detected, logged, and mapped to the **MITRE ATT&CK** framework.

> **Blue-team project** · Built entirely with free & open-source tools · Fully isolated & legal lab environment

---

## 🎯 Objectives

- Build a realistic, low-cost SOC monitoring environment inside virtual machines.
- Deploy **Wazuh SIEM** for centralized log collection, correlation, and alerting.
- Deploy **Suricata IDS** as a network sensor and integrate it into the SIEM.
- Simulate a real attack chain (reconnaissance → credential brute force).
- Detect, investigate, and map the activity to **MITRE ATT&CK** — like a SOC analyst.

---

## 🏗️ Lab Architecture

| Role | Machine | Key Details |
|------|---------|-------------|
| 🎯 **Target / Sensor** | Wazuh-SIEM (Ubuntu Server) | `192.168.56.103` · runs Wazuh + Suricata · SSH (22) & dashboard (443) |
| ⚔️ **Attacker** | Kali Linux | `192.168.56.104` · runs Nmap & Hydra |
| 🌐 **Network** | VirtualBox Host-Only | `192.168.56.0/24` · isolated from host & internet |

**Attack flow:** `Kali (192.168.56.104)` → *recon + brute force* → `Wazuh-SIEM (192.168.56.103)` → *Suricata & Wazuh detection* → **Analyst dashboard**

---

## 🛠️ Tools & Technologies

| Tool | Version | Role |
|------|---------|------|
| Oracle VirtualBox | 7.1 | Hypervisor |
| Ubuntu Server | 26.04.1 LTS | Monitored server OS |
| Wazuh | 4.14.11 | SIEM — correlation, alerting, MITRE mapping |
| Suricata | 8.0.3 | Network IDS — deep packet inspection |
| Kali Linux | Rolling | Attacker machine |
| Nmap | 7.98 | Port/service discovery |
| THC-Hydra | 9.7 | SSH credential brute force |

---

## ⚔️ Attack Simulation

### 1️⃣ Connectivity check
Confirmed the attacker can reach the target over the isolated network (0% packet loss).

![Ping connectivity](01-ping-connectivity.jpg)

### 2️⃣ Reconnaissance — Nmap  `MITRE T1046`
Scanned the target and discovered open **SSH (22)** and **HTTPS (443)** services.

![Nmap scan](02-nmap-scan.jpg)

### 3️⃣ Credential Brute Force — Hydra  `MITRE T1110.001`
Attempted a list of common passwords against SSH. Result: **0 valid passwords found** — the strong password held, while the SOC still detected the attack. ✅

![Hydra brute force](03-hydra-bruteforce.jpg)

---

## 🛡️ Detection & Analysis (Wazuh)

The SIEM recorded **316 alerts** including **43 authentication failures**, and automatically categorized the activity as **Brute Force / Password Guessing / SSH** under MITRE ATT&CK.

![Wazuh Threat Hunting](04-wazuh-threat-hunting.jpg)

Individual events matched the attack timeline precisely, with multiple detection rules firing per failed login.

![Wazuh events](05-wazuh-events.jpg)

Each alert carried full forensic context — attacker IP, targeted user, raw log, and MITRE mapping.

![MITRE ATT&CK mapping](06-mitre-attack-mapping.jpg)

---

## 🔍 Key Findings

| Metric | Value |
|--------|-------|
| Total alerts (24h) | **316** |
| Authentication failures | **43** |
| Attacker source IP | `192.168.56.104` |
| Targeted account | `socme` |
| Raw log | `Failed password for socme from 192.168.56.104 port 54428 ssh2` |

**Detection rules triggered:**

| Rule ID | Description | Level |
|---------|-------------|-------|
| 5760 | sshd: authentication failed | 5 |
| **2502** | **user missed the password more than one time (brute-force escalation)** | **10** |
| 5557 | unix_chkpwd: password check failed | 5 |

---

## 🧭 MITRE ATT&CK Mapping

| Technique ID | Technique | Tactic |
|--------------|-----------|--------|
| T1046 | Network Service Discovery | Discovery |
| T1110.001 | Brute Force: Password Guessing | Credential Access |
| T1021.004 | Remote Services: SSH | Lateral Movement |

---

## 📄 Full Report

The complete project report (methodology, screenshots, results, and compliance mapping) is available here:
**[📘 SOC Lab Report (PDF)](SOC_Lab_Report.pdf)**

---

## 👤 Author

**Jasreena Mannambath** — Brototype

---

*This lab was performed in a fully isolated virtual environment against machines owned by the author, for educational purposes only.*
