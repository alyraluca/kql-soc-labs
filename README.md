# Microsoft Sentinel & KQL Labs

Personal labs for learning detection and response with **Microsoft Sentinel**. The repo collects KQL queries, documented analytic rules (ATT&CK technique, logic and false positives), threat hunts and automation.

> **Lab use only.** Everything here was built and tested in my own Azure lab environment. No real company data, customer logs or credentials are included.

---

## Contents

| Folder | What it holds | Status |
|---|---|---|
| [`kql-basics/`](kql-basics/) | Core KQL operators with commented example queries | Planned |
| [`kql-intermediate/`](kql-intermediate/) | Joins, `let`, parsing, time functions and investigation queries | Planned |
| [`detections/`](detections/) | Analytic rules mapped to MITRE ATT&CK, each documented | Planned |
| [`hunting/`](hunting/) | Hypothesis-driven hunts with query, result and next step | Planned |
| [`playbooks/`](playbooks/) | Logic Apps / SOAR playbooks and flow diagrams | Planned |
| [`scripts/`](scripts/) | Python alert enrichment (VirusTotal, AbuseIPDB) | Planned |
| [`sigma/`](sigma/) | Sigma rules and their KQL conversions | Planned |
| [`reports/`](reports/) | Sample incident reports and investigation write-ups | Planned |

Update the status column (Planned / In progress / Done) as each folder gets real content.

---

## Detection rules

Each rule lives in its own folder under `detections/` with the query, the logic and the tuning notes.

| Rule | MITRE ATT&CK | Data source | Status |
|---|---|---|---|
| Brute-force sign-ins | T1110 Brute Force | `SigninLogs` / `SecurityEvent` | Planned |
| Impossible travel | T1078 Valid Accounts | `SigninLogs` | Planned |
| New administrator account | T1136 Create Account | `AuditLogs` / `SecurityEvent` | Planned |
| Suspicious PowerShell | T1059.001 PowerShell | `SecurityEvent` / Sysmon | Planned |
| _Fifth rule_ | _TBD_ | _TBD_ | Planned |

### How each rule is documented

- **Goal:** what behaviour the rule detects and why it matters.
- **ATT&CK mapping:** tactic and technique.
- **Query:** the KQL, with comments.
- **Logic:** how it works and why the thresholds were chosen.
- **False positives:** what can trigger it legitimately and how to tune it.
- **Test:** how I generated the activity in the lab and a screenshot of the result.

---

## Lab setup

- **Platform:** Microsoft Azure free account, Log Analytics workspace with Microsoft Sentinel enabled.
- **Practice data:** Log Analytics demo environment and my own lab VMs (Windows with Sysmon).
- **Tools:** KQL, Python 3, Git.

To reproduce the Python scripts:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then add your own API keys
```

API keys are read from environment variables and are never committed. See `.env.example` for the variable names.

---

## Roadmap

- [ ] KQL basics and intermediate queries
- [ ] Five analytic rules mapped to ATT&CK
- [ ] Phishing investigation write-up
- [ ] SOAR playbook with Logic Apps
- [ ] Python alert enrichment script
- [ ] Three documented threat hunts
- [ ] Sigma rules with KQL conversion
- [ ] Sample incident report

---

## Security notes

- No secrets, real logs or malware samples are stored in this repository (see `.gitignore`).
- Any screenshot has been checked for IPs, usernames and tenant identifiers.

---

## Author

**Alexandra Savu** — Software developer moving into defensive cybersecurity (SOC / Blue Team).
[GitHub](https://github.com/alyraluca) · [LinkedIn](https://www.linkedin.com/in/alexandra-savu-1963402b7/)

## License

[MIT](LICENSE)
