# KQL & Detection Labs

Personal labs for learning detection, threat hunting and incident response with **KQL**, **Splunk (SPL)**, **Wazuh** and open-source tools. The repo collects queries, documented detections (MITRE ATT&CK technique, logic and false positives), hunts, Sigma rules, forensic notes and automation.

> **Lab use only.** Everything here was built and tested on a local lab of virtual machines and on public simulated data. No real company data, customer logs or credentials are included.

---

## Scope and limitations

- Detections are written as **KQL and SPL searches** and tested on data from my own lab VMs (Windows with Sysmon), on public simulated attack datasets and on an Azure Data Explorer free cluster.
- This repository does not use Microsoft Sentinel or any paid service. Analytic rules, incidents and Logic Apps are out of scope.
- Playbooks are documented as flow diagrams and, where noted, implemented with an open-source SOAR (Shuffle).
- Detections have not been tuned against production alert volume.

---

## Contents

| Folder | What it holds | Status |
|---|---|---|
| [`kql-basics/`](kql-basics/) | Core KQL operators with commented example queries | In progress |
| [`kql-intermediate/`](kql-intermediate/) | Time functions, `let`, `mv-expand`, bucketing and percentages | In progress |
| [`spl/`](spl/) | Splunk SPL searches and a KQL-to-SPL comparison | Planned |
| [`wazuh/`](wazuh/) | Wazuh home lab: alerts generated in the lab and a custom rule | Planned |
| [`detections/`](detections/) | Detections mapped to MITRE ATT&CK, tested in KQL and SPL | Planned |
| [`hunting/`](hunting/) | Hypothesis-driven hunts with query, result and next step | Planned |
| [`playbooks/`](playbooks/) | Response playbooks as flow diagrams and exported Shuffle workflows | Planned |
| [`scripts/`](scripts/) | Python alert enrichment (VirusTotal, AbuseIPDB) | Planned |
| [`sigma/`](sigma/) | Sigma rules and their KQL and SPL conversions | Planned |
| [`reports/`](reports/) | Phishing write-up, forensic basics and sample incident report | Planned |

Update the status column (Planned / In progress / Done) as each folder gets real content.

---

## Detections

Each detection lives in its own folder under `detections/` with the query, the logic and the tuning notes.

| Detection | MITRE ATT&CK | Data source | Tested on | Status |
|---|---|---|---|---|
| Brute-force sign-ins | T1110 Brute Force | Windows Security events | Lab VM, ADX dataset | Planned |
| Impossible travel | T1078 Valid Accounts | Sign-in logs | ADX dataset | Planned |
| New administrator account | T1136 Create Account | Windows Security events | Lab VM | Planned |
| Suspicious PowerShell | T1059.001 PowerShell | Sysmon / Windows events | Lab VM | Planned |
| _Fifth detection_ | _TBD_ | _TBD_ | _TBD_ | Planned |

### How each detection is documented

- **Goal:** what behaviour it detects and why it matters.
- **ATT&CK mapping:** tactic and technique.
- **Query:** the KQL or SPL, with comments.
- **Logic:** how it works and why the thresholds were chosen.
- **False positives:** what can trigger it legitimately and how to tune it.
- **Test:** how the activity was generated in the lab and a screenshot of the result.

---

## Lab setup

- **Virtualisation:** VirtualBox with a Windows evaluation VM (Sysmon installed), an Ubuntu VM for Wazuh and an isolated Linux VM for malware analysis.
- **SIEM and tools (all free):** Wazuh, Splunk Free, Autopsy, Volatility 3, Shuffle (SOAR), MISP (Docker).
- **Practice environments:** Azure Data Explorer free cluster (KQL) and public simulated attack datasets (Security-Datasets by OTRF).
- **Languages:** KQL, SPL, Python 3, Git, Docker.

Malware samples are only analysed in isolated VMs with no access to the host network.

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
- [ ] Splunk SPL searches with a KQL comparison
- [ ] Wazuh home lab with generated alerts and a custom rule
- [ ] Five documented detections mapped to ATT&CK
- [ ] Phishing investigation write-up
- [ ] Response playbook in Shuffle with a flow diagram
- [ ] Python alert enrichment script
- [ ] Three documented threat hunts
- [ ] Sigma rules converted to KQL and SPL
- [ ] Forensic basics with Autopsy and Volatility
- [ ] Sample incident report

---

## Security notes

- No secrets, real logs or malware samples are stored in this repository (see `.gitignore`).
- Any screenshot has been checked for IPs, usernames and tenant or machine identifiers.

---

## Author

**Alexandra Savu** — Software developer moving into defensive cybersecurity (SOC / Blue Team).
[GitHub](https://github.com/alyraluca) · [LinkedIn](https://www.linkedin.com/in/alexandra-savu-1963402b7/)

## License

[MIT](LICENSE)