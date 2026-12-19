# SOC Brute-Force Attack Detection Lab

A hands-on SOC analyst home lab built to detect SSH brute-force attacks in real time using Splunk.

## Dashboard Screenshots

![Hydra Attack Success](screenshots/hydra_attack_success.png)
![Dashboard Overview](screenshots/dashboard_full_overview.png)
![Dashboard Main Panels](screenshots/dashboard_main_panels.png)
![Dashboard Detection Tables](screenshots/dashboard_detection_tables.png)
![Parrot Auth Log Live](screenshots/parrot_authlog_live.png)


## Demo Videos

- [Full attack-to-detection walkthrough (4:15)](https://github.com/udaybunny13579-coder/Soc-bruteforce-detection-lab/releases/download/v1.0-demo/full_attack_to_detection_demo.mp4)
- [Dashboard detection walkthrough (2:30)](https://github.com/udaybunny13579-coder/Soc-bruteforce-detection-lab/releases/download/v1.0-demo/dashboard_detection_walkthrough.mp4)
- [Hydra attack launch (29s)](https://github.com/udaybunny13579-coder/Soc-bruteforce-detection-lab/releases/download/v1.0-demo/hydra_attack_launch.mp4)
- [Parrot auth.log live capture (35s)](https://github.com/udaybunny13579-coder/Soc-bruteforce-detection-lab/releases/download/v1.0-demo/parrot_authlog_live_capture.mp4)

  
<!--
![Main Dashboard](assets/dashboard_screenshot.png)
![Brute-Force Detection Table](assets/detection_table_screenshot.png)
-->


## Overview

This project simulates a brute-force attack inside an isolated lab network and detects it using a centralized Splunk deployment. It demonstrates core SOC analyst skills: log forwarding, field extraction, threshold-based detection, and dashboard-driven monitoring.

## Architecture

```
Kali Linux (Attacker)
      │
      │  SSH brute-force (Hydra)
      ▼
Parrot OS (Target / User machine)
      │
      │  auth.log forwarded via Splunk Universal Forwarder
      ▼
Ubuntu (Centralized Splunk Server)
      │
      ▼
SOC Dashboard (Brute-Force Attack Monitor)
```

**Planned extension:** a Windows machine will be added as a second monitored endpoint, forwarding Windows Security Event Logs (EventCode 4625/4624) into the same pipeline.

## Tools used

- **Kali Linux** — attacker machine, running Hydra for SSH brute-force simulation
- **Parrot OS** — target machine, logging SSH authentication attempts to `/var/log/auth.log`
- **Ubuntu Server** — centralized Splunk indexer/search head
- **Splunk Universal Forwarder** — ships Parrot's auth logs to the Ubuntu indexer
- **Splunk SPL** — field extraction, correlation, and alerting logic

📄 [Import the dashboard XML](brute_force_dashboard.xml)

## Setup summary

1. Installed Splunk Universal Forwarder on Parrot, configured to monitor `/var/log/auth.log`
2. Forwarded logs into a dedicated index (`ssh_logs`) on the centralized Ubuntu Splunk instance
3. Fixed sourcetype drift by explicitly setting `sourcetype = linux_secure` in `inputs.conf` (Splunk's auto-sourcetyping otherwise produced inconsistent names like `auth-too_small`, `auth-2`, `auth-3`)
4. Built a Splunk dashboard (`brute_force_dashboard.xml`) with 10 panels covering detection, triage, and compromise indicators
5. Simulated attacks using Hydra against Parrot's SSH service and validated detection end-to-end

## Dashboard panels

| Panel | Purpose |
|---|---|
| Failed Logins | Total failed authentication attempts |
| Unique Attacker IPs | Count of distinct source IPs attempting logins |
| Accounts Targeted | Count of distinct usernames targeted |
| IPs Over Threshold (5 min) | IPs exceeding the configurable fail threshold |
| Login Attempts Over Time | Timeline of failed vs. successful logins |
| Top Attacking IPs | Ranked list of most active attacker IPs |
| Most Targeted Usernames | Ranked list of most-guessed usernames |
| Attacker Geolocation | Map of attacker IP origins (public IPs only) |
| Brute-Force Detections | Rows where an IP exceeds the fail threshold within a 5-minute window |
| 🚨 Critical: Success After Failures | Flags an IP/user pair with multiple failures followed by a successful login — a possible compromise indicator |

## Key detection logic

- **Brute force** = many failed attempts, one IP, one or few accounts
- **Password spraying** = many failed attempts, one IP, many different accounts
- **Likely compromise** = 5+ failures followed by a success from the same IP/user — this is the dashboard's highest-priority alert condition

## Skills Demonstrated

- Log source onboarding and forwarder configuration (Splunk Universal Forwarder)
- SPL field extraction using `rex`, `eval`, `coalesce`, and `case`
- Dashboard design (Splunk Classic Dashboard XML, base search architecture)
- Threshold-based and behavioral detection logic (brute force vs. password spraying vs. compromise)
- Attack simulation and validation (Hydra, SSH)
- Troubleshooting a live log pipeline end-to-end (forwarder → indexer → dashboard)

## Files

- `brute_force_dashboard.xml` — Splunk Classic Dashboard source, ready to import
- `incident_report.md` — Sample SOC investigation write-up
- `screenshots/` — Dashboard and attack simulation screenshots

## Lessons learned

- Splunk's automatic sourcetype detection can silently fragment a single log source into multiple sourcetypes if the forwarder samples the file inconsistently — explicitly setting `sourcetype` in `inputs.conf` is more reliable for production-style pipelines
- Dashboard panels in Classic XML all share state through a named base search (`<search id="base">`) — a single field-extraction bug there silently breaks every dependent panel
- Hydra's `-p` (single password) vs `-P` (password file) flag distinction matters — using the wrong case silently limits an attack simulation to a single attempt

## Sample Incident Report

See [incident_report.md](incident_report.md) for a full triage-and-investigation write-up of a simulated attack.

## Next steps

- [ ] Add Windows machine as a second monitored endpoint (Security Event Log, EventCode 4625/4624)
- [ ] Convert the detection logic into a scheduled Splunk alert with email/Slack notification
- [ ] Add a correlation search for password-spraying detection (many accounts, one IP, low per-account attempt count)
