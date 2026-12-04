<p align="center">
  <img src="assets/header.svg" alt="Hey, I'm Omar. Blue team, detection engineering, home lab." width="100%">
</p>

I'm a university student learning cybersecurity the hands-on way: I attack my own lab on purpose, then try to catch myself in the logs. The defensive side is what I care about most: understanding what an attack leaves behind and writing detections that are actually useful.

**Right now I'm:**
- 🛡️ working through a [10-project blue team roadmap](#-blue-team-roadmap)
- 🔁 rebuilding my lab in VMware
- 📖 learning to test normal activity, so my detections don't cry wolf

## 🧪 My lab

```mermaid
flowchart LR
    K["🐉 Kali<br/>attacker"] -- "scans, floods,<br/>brute force" --> U["🐧 Ubuntu<br/>target"]
    U --> S["Suricata · auth.log<br/>· Apache"]
    S --> D["Splunk · Elastic"]
    D --> T["My Python tools"]
```

## 🧰 Featured projects

<table>
<tr>
<td width="50%" valign="top">

**[Alert Enrichment Automation](https://github.com/notsobs/alert-enrichment-automation)**<br/>
Turns raw alerts into investigation cases with context, an explained severity and response steps a person approves.<br/>
<sub>Python · 59 tests · no dependencies</sub>

</td>
<td width="50%" valign="top">

**[CI/CD Pipeline Security Auditor](https://github.com/notsobs/ci-cd-pipeline-security-auditor)**<br/>
Scans GitHub Actions workflows for leaked secrets, unpinned actions and risky permissions, and runs in CI on every push.<br/>
<sub>Python · YAML · GitHub Actions</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Network IDS Rules with Suricata](https://github.com/notsobs/IDS-Suricata)**<br/>
Ten custom signatures for floods and stealth scans, each tested from Kali with hping3 and nmap.<br/>
<sub>Suricata · TCP/IP · packet inspection</sub>

</td>
<td width="50%" valign="top">

**[Custom SSH IDS](https://github.com/notsobs/Custom-IDS)**<br/>
My SSH log analyzer: sliding-window failure counts plus a flag when that IP later logs in.<br/>
<sub>Python · regex · event correlation</sub>

</td>
</tr>
</table>

More labs: [SSH brute force in Splunk](https://github.com/notsobs/SSH-bruteforce-detection) · [Port scans in Elastic](https://github.com/notsobs/port-scan-detection) · [Web attacks on DVWA](https://github.com/notsobs/Web-Attacks-Detection)

## 🗺️ Blue team roadmap

✅ Alert Enrichment Automation &nbsp;→&nbsp; 🔜 SOC Monitoring Lab &nbsp;→&nbsp; ⬜ 8 more

<details>
<summary>See the full plan</summary>

| | Project | Focus |
| :-: | --- | --- |
| ✅ | [Alert Enrichment Automation](https://github.com/notsobs/alert-enrichment-automation) | Dedup, context and safe response proposals |
| 🔜 | SOC Monitoring Lab | Ubuntu and Windows logs in one Splunk |
| ⬜ | Windows Endpoint Detection | Sysmon and PowerShell, five tested rules |
| ⬜ | Identity Attack Detection | Password spraying, failure-then-success |
| ⬜ | Network Threat Investigation | Suricata plus packet captures |
| ⬜ | Phishing Email Triage | Offline `.eml` analysis |
| ⬜ | Incident Response Case | One scenario, alert to recovery |
| ⬜ | Tested Detection Rules | Sigma rules with CI |
| ⬜ | Vulnerability Hardening | Find, fix and retest |
| ⬜ | Ransomware Recovery Drill | Safe simulation and timed restore |

</details>

## 🔧 Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EE3224?style=for-the-badge&logo=suricata&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elastic-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

Learning this stuff too, or spotted something I got wrong? I'd love to hear from you: 📫 **smadiomar2004@gmail.com**
