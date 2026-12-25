<p align="center">
  <img src="assets/header.svg" alt="Hey, I'm Omar. Blue team, detection engineering, security automation." width="100%">
</p>

I'm a university student learning cybersecurity the hands-on way: I build a small lab, attack it on purpose, and then try to catch myself in the logs. Kali on one side, an Ubuntu server on the other, and a lot of time spent figuring out why something didn't show up where I expected.

I'm drawn to the defensive side. Running the attack takes five minutes. Understanding what it leaves behind, and writing a detection that's actually useful, is the part I keep coming back to.

**Right now I'm:**
- 🛡️ working through a 10-project blue team roadmap, from a SOC monitoring lab to a ransomware recovery drill
- 🔁 rebuilding my lab in VMware after moving off VirtualBox
- 📖 getting better at the boring-but-important part: testing normal activity, so my detections don't cry wolf

## My lab

Every project here starts in the same isolated network. This is roughly how the pieces fit together:

```mermaid
flowchart LR
    K["🐉 Kali<br/>attacker VM"] -- "scans, floods,<br/>brute force" --> U["🐧 Ubuntu Server<br/>target"]
    U --> S["Suricata<br/>network alerts"]
    U --> A["auth.log · Apache<br/>· iptables"]
    S --> D["Splunk · Elastic<br/>search & alerts"]
    A --> D
    D --> T["My Python tools<br/>analyze & enrich"]
    T --> R["📝 Write-ups<br/>what worked, what didn't"]
```

## Things I've built

<table>
<tr>
<td width="50%" valign="top">

### 🧪 [Tested Detection Rules](https://github.com/notsobs/Detection-Rules-testing)
![Intermediate](https://img.shields.io/badge/level-intermediate-F59E0B?style=flat-square) ![Sigma](https://img.shields.io/badge/Sigma-rules-7C3AED?style=flat-square) ![Python](https://img.shields.io/badge/Python-tool-3776AB?style=flat-square)

Five Sigma rules for Windows and SSH, tested like code against synthetic attacks and normal activity. The tests also break each rule on purpose to prove the examples would notice. Next step: running the queries in Splunk.

*5 rules · 34 labelled cases · 27 tests · runs in CI*

</td>
<td width="50%" valign="top">

### 🧰 [Alert Enrichment Automation](https://github.com/notsobs/alert-enrichment-automation)
![Intermediate](https://img.shields.io/badge/level-intermediate-F59E0B?style=flat-square) ![Python](https://img.shields.io/badge/Python-tool-3776AB?style=flat-square)

Turns a pile of raw alerts into a few investigation cases, each with context, an explained severity and suggested next steps. It proposes containment but never runs it.

*10 alerts → 6 cases · 59 tests · zero dependencies*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [CI/CD Pipeline Security Auditor](https://github.com/notsobs/ci-cd-pipeline-security-auditor)
![Intermediate](https://img.shields.io/badge/level-intermediate-F59E0B?style=flat-square) ![Python](https://img.shields.io/badge/Python-tool-3776AB?style=flat-square)

Checks GitHub Actions workflows for suspected secrets, unpinned actions, unsafe shell inputs and risky permissions. It runs in CI too, so it checks itself on every push.

*YAML parsing · security rules · automated tests*

</td>
<td width="50%" valign="top">

### 🚨 [Network IDS Rules with Suricata](https://github.com/notsobs/IDS-Suricata)
![Beginner–Intermediate](https://img.shields.io/badge/level-beginner--intermediate-0D9488?style=flat-square) ![Suricata](https://img.shields.io/badge/Suricata-lab-EE3224?style=flat-square)

Ten custom signatures for floods (SYN, UDP, ICMP) and stealth scans (FIN, Xmas, NULL), each tested from Kali with `hping3` and `nmap`.

*packet inspection · TCP flags · thresholds vs. exact matches*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐍 [Custom SSH IDS](https://github.com/notsobs/Custom-IDS)
![Beginner–Intermediate](https://img.shields.io/badge/level-beginner--intermediate-0D9488?style=flat-square) ![Python](https://img.shields.io/badge/Python-tool-3776AB?style=flat-square)

My own SSH log analyzer: I took the logic from my Splunk lab and rebuilt it in Python. It counts failures in a sliding window and flags a later success from the same IP.

*regex · log parsing · event correlation*

</td>
<td width="50%" valign="top">

### 🔑 [SSH Brute-Force Detection](https://github.com/notsobs/SSH-bruteforce-detection)
![Beginner–Intermediate](https://img.shields.io/badge/level-beginner--intermediate-0D9488?style=flat-square) ![Splunk](https://img.shields.io/badge/Splunk-lab-000000?style=flat-square)

I guessed SSH passwords from Kali and followed the attempts into Splunk. The lesson: a failure count is noise, but failures *plus* a success is a lead.

*Splunk searches · auth logs · Metasploit*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 [Port Scan Detection](https://github.com/notsobs/port-scan-detection)
![Beginner–Intermediate](https://img.shields.io/badge/level-beginner--intermediate-0D9488?style=flat-square) ![Elastic](https://img.shields.io/badge/Elastic-lab-005571?style=flat-square)

I followed an Nmap scan through iptables, Filebeat and Kibana. The lesson: one source touching ~1,000 ports is easy to see, but slow scans aren't.

*Nmap · iptables logs · Elasticsearch*

</td>
<td width="50%" valign="top">

### 🌐 [Web Attack Detection](https://github.com/notsobs/Web-Attacks-Detection)
![Beginner–Intermediate](https://img.shields.io/badge/level-beginner--intermediate-0D9488?style=flat-square) ![Splunk](https://img.shields.io/badge/Splunk-lab-000000?style=flat-square)

I ran SQLi, XSS and LFI against DVWA and traced them into Apache logs. The lesson: if the payload is in the POST body, the access log never saw it.

*DVWA · Apache logs · Splunk searches*

</td>
</tr>
</table>

## Blue team roadmap

My plan for the next stretch. Each project builds on the lab above, and I tick them off as they're finished and documented.

| | Project | Focus |
| :-: | --- | --- |
| ✅ | [Alert Enrichment Automation](https://github.com/notsobs/alert-enrichment-automation) | Dedup, context and safe response proposals |
| ✅ | [Tested Detection Rules](https://github.com/notsobs/Detection-Rules-testing) | Sigma rules with fixtures and CI; Splunk check comes with the lab |
| 🔜 | Centralized SOC Monitoring Lab | Ubuntu and Windows logs in one Splunk, with health checks |
| ⬜ | Windows Endpoint Detection | Sysmon and PowerShell telemetry, five tested rules |
| ⬜ | Identity Attack Detection | Password spraying and failure-then-success, done properly |
| ⬜ | Network Threat Investigation | Suricata plus packet captures, end to end |
| ⬜ | Phishing Email Triage | Offline `.eml` analysis and a report generator |
| ⬜ | Incident Response Case | One scenario, from alert to verified recovery |
| ⬜ | Vulnerability Hardening | Find, fix and retest three real weaknesses |
| ⬜ | Ransomware Recovery Drill | A safe simulator, detection and a timed restore |

## Things I use

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EE3224?style=for-the-badge&logo=suricata&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elastic-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

## How I write things up

Every repo follows the same pattern, because it's the part I learn the most from:

1. **Setup**: what the lab looked like, so you could rebuild it.
2. **What I tried**: the actual commands and queries.
3. **What showed up**: the evidence, not just "it worked."
4. **What it misses**: the limits and the false positives I found.

These repos are my working notes as much as a portfolio. If you're learning this stuff too, or you spot something I got wrong, I'd love to hear from you.

📫 **smadiomar2004@gmail.com**
