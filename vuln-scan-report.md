# Vulnerability Scan Report — <Target Name or IP>


**Date:** YYYY-MM-DD
**Scanner:** Greenbone GVM / Nessus Essentials (version: X.X)
**Target:** 127.0.0.1 (Localhost)
**Scan Type:** Credentialed / Uncredentialed


---


## Executive summary
A short paragraph (2–3 lines) summarizing results. Example: "A basic vulnerability scan of the local host found X critical, Y high, Z medium issues. Immediate actions are recommended for the critical items."


## Environment info
- OS: <Windows 10 / Ubuntu 22.04 / Kali 2024.1>
- Hostname: <hostname>
- IP: <127.0.0.1 or local IP>
- Scanner: <Greenbone GVM / Nessus Essentials>
- Scan start: <timestamp>
- Scan end: <timestamp>


## Severity summary
| Severity | Count |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Informational | 0 |


*(Replace counts with actual values from your scan summary.)*


## Critical findings (detailed)
1. **<Vulnerability Title>** — Severity: Critical
- **CVE:** CVE-YYYY-XXXX (if present)
- **Description:** Short description of the issue.
- **Evidence:** `screenshots/critical-1.png` and report excerpt (page X)
- **Affected component:** e.g., OpenSSH 7.2p2
- **Remediation / Fix:** e.g., "Update package: `sudo apt update && sudo apt install openssh-server`" or "Disable service X"


(Repeat for other critical/high items)


## Example high/medium findings (summary)
- **<Name>** — Severity: High — Short fix suggestion.
- **<Name>** — Severity: Medium — Short fix suggestion.


## Recommended immediate actions
1. Patch the OS and affected software (run system updates).
2. Disable or restrict access to unused services/ports (use firewall rules).
3. Change weak or default passwords and enable MFA where possible.
4. Schedule a follow-up authenticated scan after patching.


## Appendix
- Full exported report: `scan-report/full-report.pdf`
- CSV of findings (if exported): `scan-report/findings.csv`
- Screenshots: `scan-report/screenshots/*`
- Commands used: `ip a`, `ss -tuln`, `sudo apt update && sudo apt upgrade -y`
