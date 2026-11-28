# Microsoft Sentinel & KQL Labs

Personal labs for learning detection and response with **Microsoft Sentinel** and **KQL**. The repo collects KQL queries, documented detections (ATT&CK technique, logic and false positives), threat hunts and automation designs.

> **Lab use only.** Everything here was built and tested on lab and public simulated data, using the Log Analytics demo environment and an Azure Data Explorer free cluster. No real company data, customer logs or credentials are included.

---

## Contents

| Folder | What it holds | Status |
|---|---|---|
| [`kql-basics/`](kql-basics/) | Core KQL operators with commented example queries | In progress |
| [`kql-intermediate/`](kql-intermediate/) | Time functions, `let`, `mv-expand`, bucketing and percentages | In progress |
| [`detections/`](detections/) | Detections mapped to MITRE ATT&CK, tested as KQL queries | Planned |
| [`hunting/`](hunting/) | Hypothesis-driven hunts with query, result and next step | Planned |
| [`playbooks/`](playbooks/) | Response playbooks as flow diagrams (and an open-source SOAR implementation, if built) | Planned |
| [`scripts/`](scripts/) | Python alert enrichment (VirusTotal, AbuseIPDB) | Planned |
| [`sigma/`](sigma/) | Sigma rules and their KQL conversions | Planned |
| [`reports/`](reports/) | Sample incident reports and investigation write-ups | Planned |

Update the status column (Planned / In progress / Done) as each folder gets real content.

---

## Detections

Each detection lives in its own folder under `detections/` with the query, the logic and the tuning notes. Detections are written and tested as KQL queries. They are not deployed as analytic rules in a Sentinel workspace.

| Detection | MITRE ATT&CK | Data source | Status |
|---|---|---|---|
| Brute-force sign-ins | T1110 Brute Force | Sign-in / security logs | Planned |
| Impossible travel | T1078 Valid Accounts | Sign-in logs | Planned |
| New administrator account | T1136 Create Account | Audit / security logs | Planned |
| Suspicious PowerShell | T1059.001 PowerShell | Security events / Sysmon | Planned |
| _Fifth detection_ | _TBD_ | _TBD_ | Planned |

### How each detection is documented

- **Goal:** what behaviour it detects and why it matters.
- **ATT&CK mapping:** tactic and technique.
- **Query:** the KQL, with comments.
- **Logic:** how it works and why the thresholds were chosen.
- **False positives:** what can trigger it legitimately and how to tune it.
- **Test:** the dataset used and a screenshot of the result.

---

## Lab setup

- **Practice environments:** Log Analytics demo environment and an Azure Data Explorer free cluster (a Microsoft account is enough, no subscription or credit card).
- **Data:** public simulated attack datasets and synthetic logs, loaded into the free cluster. Check each dataset's terms before using it.
- **Tools:** KQL, Python 3, Git, Docker (for MISP and, optionally, an open-source SOAR).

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
- [ ] Five documented detections mapped to ATT&CK
- [ ] Phishing investigation write-up
- [ ] Response playbook (flow diagram, plus an open-source SOAR implementation if built)
- [ ] Python alert enrichment script
- [ ] Three documented threat hunts
- [ ] Sigma rules with KQL conversion
- [ ] Sample incident report
- [ ] Deploy the detections as analytic rules in a Sentinel tenant (needs access)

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