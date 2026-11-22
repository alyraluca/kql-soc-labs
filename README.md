# KQL Detection & Hunting Labs

Personal labs for learning detection and threat hunting with **KQL**, the query language behind **Microsoft Sentinel**. The repo collects KQL queries, documented detections (ATT&CK technique, logic and false positives), threat hunts and automation designs.

> **Lab use only.** Everything here was built and tested on lab and public simulated data. No real company data, customer logs or credentials are included.

---

## Scope and limitations

- Detections are written for Microsoft Sentinel and **tested as KQL queries** in the Log Analytics demo environment and an Azure Data Explorer free cluster.
- They are **not deployed as analytic rules** in a live Sentinel workspace, so they have not been tuned against production-like alert volume.
- Playbooks are documented as flow diagrams (and, where noted, implemented with an open-source SOAR), not as Logic Apps in Sentinel.

If I get access to a Sentinel tenant, deploying these as real rules is the next step.

---

## Contents

| Folder | What it holds | Status |
|---|---|---|
| [`kql-basics/`](kql-basics/) | Core KQL operators with commented example queries | Planned |
| [`kql-intermediate/`](kql-intermediate/) | Joins, `let`, parsing, time functions and investigation queries | Planned |
| [`detections/`](detections/) | Detection queries mapped to MITRE ATT&CK, each documented | Planned |
| [`hunting/`](hunting/) | Hypothesis-driven hunts with query, result and next step | Planned |
| [`playbooks/`](playbooks/) | Response playbooks as flow diagrams (and exports, if built) | Planned |
| [`scripts/`](scripts/) | Python alert enrichment (VirusTotal, AbuseIPDB) | Planned |
| [`sigma/`](sigma/) | Sigma rules and their KQL conversions | Planned |
| [`reports/`](reports/) | Sample incident reports and investigation write-ups | Planned |

Update the status column (Planned / In progress / Done) as each folder gets real content.

---

## Detections

Each detection lives in its own folder under `detections/` with the query, the logic and the tuning notes.

| Detection | MITRE ATT&CK | Data source | Tested on | Status |
|---|---|---|---|---|
| Brute-force sign-ins | T1110 Brute Force | Sign-in / security logs | Lab dataset (ADX) | Planned |
| Impossible travel | T1078 Valid Accounts | Sign-in logs | Lab dataset (ADX) | Planned |
| New administrator account | T1136 Create Account | Audit / security logs | Lab dataset (ADX) | Planned |
| Suspicious PowerShell | T1059.001 PowerShell | Security events / Sysmon | Lab dataset (ADX) | Planned |
| _Fifth detection_ | _TBD_ | _TBD_ | _TBD_ | Planned |

### How each detection is documented

- **Goal:** what behaviour it detects and why it matters.
- **ATT&CK mapping:** tactic and technique.
- **Query:** the KQL, with comments.
- **Logic:** how it works and why the thresholds were chosen.
- **False positives:** what can trigger it legitimately and how to tune it.
- **Test:** the dataset used and a screenshot of the result.
- **Sentinel notes:** how it would translate to an analytic rule (frequency, threshold, entity mapping).

---

## Lab setup

- **Practice environments:** Log Analytics demo environment and an Azure Data Explorer free cluster (a Microsoft account is enough).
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
