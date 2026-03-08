# SSH Brute Force Detection using Splunk

## Overview

This project demonstrates how a Security Operations Center (SOC) detects SSH credential attacks using a SIEM. The lab simulates reconnaissance scanning, username enumeration, and brute-force password attacks against an Ubuntu SSH server and analyzes authentication logs with Splunk.

---

## Objectives

- Simulate SSH attacks from an attacker machine
- Collect authentication logs from Linux systems
- Ingest logs into Splunk
- Create detection queries using SPL
- Visualize attacks with dashboards

---

## Technologies Used

| Tool | Purpose |
|---|---|
| Splunk Enterprise 10.2.0 | SIEM — log ingestion, search, dashboards |
| Kali Linux | Attacker machine |
| Ubuntu Server | SSH target (`urstest`) |
| Hydra | SSH brute force simulation |
| Nmap | Reconnaissance scanning |
| OpenSSH | SSH service on target |

---

## Lab Architecture

```
Attacker (Kali Linux)
192.168.50.20
        |
        | SSH Attack Traffic
        ↓
Target (Ubuntu Server — hostname: urstest)
192.168.50.10
        |
        | /var/log/auth.log
        ↓
Splunk Enterprise 10.2.0
http://127.0.0.1:8000
        |
        ↓
Detection Queries + Dashboard
```

---

## Attack Techniques Simulated

- **SSH brute force password attack** — Hydra password spraying against `testuser` and `student`
- **Username enumeration** — Hydra with unix_users wordlist generating `Invalid user` events
- **Reconnaissance scanning** — Nmap SYN and service detection scans generating `Connection closed` and `Did not receive identification string` events

---

## Lab Results

| Metric | Value |
|---|---|
| Total SSH Attack Events | **442** |
| Primary Attacker IP | `192.168.50.20` |
| Top Targeted Username | `student` |
| Attack Types Detected | Brute Force, Username Guessing, Recon Scan |
| Splunk Host | `urstest` |
| Log Source | `/var/log/auth.log` |

---

## Key Detection Queries

**Brute Force Detection**
```spl
index=main source="/var/log/auth.log" "Failed password"
| rex field=_raw "(?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```

**Username Guessing**
```spl
index=main source="/var/log/auth.log" "Invalid user"
| rex "Invalid user (?<username>\w+)"
| stats count by username
| sort -count
```

**Reconnaissance Activity**
```spl
index=main source="/var/log/auth.log"
("Connection closed" OR "Did not receive identification string")
| stats count by src_ip
```

---

## Dashboard Panels

- Total SSH attack events (442 detected)
- Attack type distribution (Brute Force / Username Guessing / Recon Scan)
- Brute force attempts over time (line chart)
- Top attacking IP addresses (bar chart — `192.168.50.20`)
- Most targeted usernames (pie chart — `student`)
- Username enumeration attempts (table)
- Recon scanning activity (bar chart)
- Recent security event logs

---

## Repository Structure

```
splunk-ssh-bruteforce-detection/
│
├── README.md
├── architecture/
│   └── lab_architecture.png
├── attack-simulation/
│   ├── hydra_commands.md
│   └── nmap_scan.md
├── splunk-queries/
│   ├── brute_force_detection.spl
│   ├── failed_login_analysis.spl
│   └── attacker_ip_analysis.spl
├── dashboards/
│   ├── splunk_dashboard_config.json
│   ├── dashboard1.png
│   ├── dashboard2.png
│   └── dashboard3.png
├── logs-sample/
│   ├── sample_auth_log.txt
│   └── Terminal Screenshot.png
└── setup-guide/
    ├── vm_setup.md
    ├── ssh_configuration.md
    └── splunk_installation.md
```

---

## Author

**Tanmay Patil**

---

## Disclaimer

This project is intended strictly for educational purposes in an isolated lab environment. Do not use these tools or techniques against systems you do not own or have explicit permission to test.
