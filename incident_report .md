# Incident Report — SSH Brute-Force Detection with Possible Compromise (Lab Exercise)

> This is a sample incident write-up, documented the way a SOC analyst would log a real detection — based on an actual simulated attack run captured in this lab environment on 2026-12-19.

## Summary

| Field | Detail |
|---|---|
| **Alert Name** | 🚨 CRITICAL: Successful Login After Multiple Failures (Possible Compromise) |
| **Detection Source** | SOC \| Brute-Force Attack Monitor (Splunk Dashboard) |
| **Source IP** | 10.10.10.11 (Kali — attacker, lab network) |
| **Target Host** | parrot |
| **Target Account** | user |
| **Severity** | Critical |
| **Status** | Resolved — Confirmed Simulated Attack (authorized lab test) |
| **Analyst** | Uday |

## Timeline

| Time | Event |
|---|---|
| 22:30:00 | Hydra brute-force initiated from Kali (10.10.10.11) against Parrot SSH service, targeting account `user` |
| 22:30:00 – 22:38:04 | 21 failed password attempts logged in `/var/log/auth.log`, forwarded to Splunk (`index=ssh_logs`, host=parrot) |
| ~22:30 | **Failed Logins** panel shows 21; **Unique Attacker IPs** confirms a single source (10.10.10.11) |
| 22:30:00 | **Brute-Force Detections** panel triggers — 14+ failed attempts within a single 5-minute window, exceeding the configured threshold of 10 |
| 22:30:09 – 22:38:04 | 3 successful logins recorded from the same source IP and account, interleaved with continued failures |
| N/A | **🚨 CRITICAL: Successful Login After Multiple Failures** panel triggers — 21 failures and 3 successes recorded for the same `src`/`user` pair |

## Investigation

**1. Scope the source**
```spl
index=ssh_logs src=10.10.10.11
| stats count by user
```
Result: all 21 failed attempts and all 3 successful logins targeted a single account (`user`) from a single source IP — consistent with a **classic brute-force** pattern (not password spraying, which would show many distinct accounts).

**2. Check for successful logins**
```spl
index=ssh_logs src=10.10.10.11 status=success
```
Result: **3 successful logins** found from the same source IP, interleaved with the failed attempts between 22:30:09 and 22:38:04. This is the key finding — the brute-force attempt eventually succeeded.

**3. Cross-check the 🚨 Critical panel**
The "Successful Login After Multiple Failures" panel correctly triggered: `failures=21`, `successes=3`, `first_seen=2026-12-19 22:30:09`, `last_seen=2026-12-19 22:38:04`, confirming this is exactly the compromise-pattern the panel was built to catch.

**4. Assess whether this is expected behavior**
In this lab, the successful logins are expected — the password list used by Hydra included the correct credential, and the exercise was designed to eventually succeed so the compromise-detection logic could be validated end-to-end. In a production environment, this same pattern (high failure volume followed by success, same IP/account) would be treated as a **confirmed compromise**, not dismissed as test noise.

## Verdict

**True Positive — Confirmed Compromise Pattern (Simulated).** The detection logic correctly identified both stages of the attack: (1) a brute-force pattern during the failure phase, and (2) a successful authentication following repeated failures from the same source — the exact signature of a credential compromise.

## Response Actions (what would happen in production)

In a real environment, this verdict would trigger immediate action, not just monitoring:
1. **Immediately disable or force a password reset** on the `user` account — a session may already be active with attacker-controlled credentials
2. **Block the source IP** (10.10.10.11 equivalent) at the firewall/security group level
3. **Review session activity** for the account after the successful login (commands run, files accessed, outbound connections) to determine impact
4. **Escalate to Tier 2 / Incident Response** immediately — this is no longer a "monitor" situation, it's an active compromise
5. Attach this report and the dashboard evidence (failures=21, successes=3) as supporting documentation when closing or escalating the ticket

## Lessons from this exercise

- A brute-force alert and a **compromise** alert are different severities — this lab confirms the dashboard correctly escalates from "high failure volume" (Brute-Force Detections panel) to "confirmed compromise" (🚨 Critical panel) rather than treating them the same.
- Successful logins should always be checked **even after** a brute-force alert closes — in this case, the successful logins occurred throughout the failure window (22:30–22:38), not after it, which is realistic: attackers often succeed mid-attempt, not only at the very end.
- A dashboard alert firing is the *start* of the workflow, not the end — this report is the part that actually gets reviewed by a SOC lead or auditor, and is what separates "built a detection" from "can respond to one."
