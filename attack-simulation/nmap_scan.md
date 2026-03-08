# Reconnaissance Scanning Simulation

Nmap is used to simulate reconnaissance activity against the SSH server. These scans generate `Connection closed` and `Did not receive identification string` log entries in `/var/log/auth.log`, which Splunk classifies as **Recon Scan** events.

---

## Lab Environment

| Field | Value |
|---|---|
| Attacker IP | `192.168.50.20` (Kali Linux) |
| Target IP | `192.168.50.10` (Ubuntu — `urstest`) |
| Target Port | `22` |

---

## Basic SSH Port Scan

```bash
nmap -p 22 192.168.50.10
```

Confirms SSH is running on port 22.

---

## SYN Stealth Scan

```bash
sudo nmap -sS -p 22 192.168.50.10
```

Half-open TCP scan. Generates `Connection closed` entries in auth.log.

---

## Service Detection Scan

```bash
nmap -sV 192.168.50.10
```

Probes the SSH banner to identify the version. Generates `Did not receive identification string` entries.

---

## Aggressive Scan

```bash
sudo nmap -A -p 22 192.168.50.10
```

Runs OS detection, version detection, and NSE scripts against port 22.

---

## Full Port Scan

```bash
nmap -p- 192.168.50.10
```

Scans all 65535 ports.

---

## Example Logs Generated in auth.log

```
Mar 8 04:47:50 urstest sshd[19321]: Received disconnect from 192.168.50.20 port 43462:11: Bye Bye [preauth]
Mar 8 04:47:50 urstest sshd[19321]: Disconnected from authenticating user root 192.168.50.20 port 43462 [preauth]
Mar 8 04:47:51 urstest sshd[710]: error: beginning MaxStartups throttling
Mar 8 04:47:51 urstest sshd[710]: drop connection #10 from [192.168.50.20]:43576 on [192.168.50.10]:22 past MaxStartups
Mar 8 04:53:54 urstest sshd[19990]: Connection closed by 192.168.50.20 port 48614
Mar 8 04:53:54 urstest sshd[19990]: error: kex_exchange_identification: Connection closed by remote host
```

These events indicate probing and connection attempts against the SSH service.

---

## Verify Recon Events in Splunk

```spl
index=main source="/var/log/auth.log"
("Connection closed" OR "Did not receive identification string")
| rex field=_raw "(?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```

Expected result: `192.168.50.20` with ~30+ recon events (visible in the Reconnaissance Detection dashboard panel).

---

## Combined Attack Timeline Query

See the full recon → enumeration → brute force chain in order:

```spl
index=main source="/var/log/auth.log"
("Failed password" OR "Invalid user" OR "Connection closed" OR "Did not receive identification string")
| eval attack_phase=case(
    searchmatch("Connection closed") OR searchmatch("Did not receive identification string"), "1-Recon",
    searchmatch("Invalid user"), "2-Username Guessing",
    searchmatch("Failed password"), "3-Brute Force"
  )
| timechart count by attack_phase
```

---

## Notes

- The `MaxStartups throttling` log entries (`sshd[710]`) confirm Nmap triggered SSH's connection limit
- All recon events in this lab originated from attacker `192.168.50.20`
- Recon activity was detected in the **Reconnaissance Detection** dashboard panel
