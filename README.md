# Operation DarkLeaf – Digital Forensics Investigation

**Project Type:** Cybersecurity / Digital Forensics  
**Submitted By:** Dhriti Bhatt  
**Batch:** 2026  
**Submission Date:** 3 December 2026

## Project Overview

Operation DarkLeaf is a digital forensics investigation project focused on analysing suspicious system activity through network traffic, system logs, and disk image examination.

The project demonstrates how evidence from multiple sources can be examined and correlated to reconstruct a possible security incident.

## Objectives

- Analyse network traffic to identify suspicious communication.
- Examine system logs for unusual authentication and privilege activity.
- Investigate a disk image for relevant forensic artefacts.
- Reconstruct an incident timeline.
- Map observed behaviours to the MITRE ATT&CK framework.
- Document findings and recommend security improvements.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic analysis |
| Autopsy | Disk image examination |
| PowerShell | Log analysis and file verification |
| MITRE ATT&CK | Adversary behaviour mapping |

## Investigation Phases

### Phase 1 – Network Forensics

- Analysed the supplied PCAP file using Wireshark.
- Examined HTTP request and response traffic.
- Investigated a Base64-encoded HTTP header value.
- Inspected FTP-related traffic.

### Phase 2 – System Log Analysis

- Examined the supplied system log.
- Identified a successful SSH login involving the `backup_svc` account.
- Investigated sudo and root-level command activity.
- Examined cron-related activity.

### Phase 3 – Disk Forensics

- Examined the supplied disk image using Autopsy.
- Investigated available and unallocated file artefacts.
- Recovered and examined a staging-list text artefact.
- Calculated the SHA-256 hash of the disk image.

### Phase 4 – Timeline and MITRE ATT&CK

- Correlated relevant findings from the investigation.
- Prepared an incident timeline.
- Mapped observed behaviours to relevant MITRE ATT&CK techniques.

## Key Findings

The investigation identified:

- Successful SSH authentication using `backup_svc` from `45.77.201.9`.
- Subsequent sudo activity involving a root shell.
- Root crontab editing and a cron command requesting remote content.
- HTTP communication involving `45.77.201.9`.
- An unallocated text artefact containing a staging list that referenced potentially sensitive business files.

## Investigation Limitations

The available evidence did not independently establish:

- Successful data exfiltration.
- Recovery of the three files mentioned in the staging list.
- Confirmed password spraying.
- Periodic beaconing.
- Successful FTP authentication.

The report distinguishes observed evidence from interpretations and investigative assumptions.

## Security Recommendations

- Enforce strong authentication and multi-factor authentication.
- Apply least-privilege access controls.
- Monitor SSH and privileged command activity.
- Audit scheduled tasks and cron configurations.
- Monitor suspicious outbound network communication.
- Protect sensitive business files and maintain secure backups.

## Repository Structure

```text
Operation-DarkLeaf-Digital-Forensics/
│
├── README.md
├── Report/
│   ├── Operation_DarkLeaf_Final_Report.pdf
│   └── Operation_DarkLeaf_Final_Report.docx
├── Presentation/
│   └── Operation_DarkLeaf_Final_Presentation.pptx
├── Screenshots/
│   └── Sanitized investigation screenshots
└── Timeline/
    └── Phase4_Attack_Timeline_Final.txt
## Learning Outcomes

This project provided practical exposure to:

- Network forensic analysis.
- System log investigation.
- Disk image examination.
- Evidence correlation.
- Incident timeline reconstruction.
- MITRE ATT&CK mapping.
- Technical reporting and documentation.

## Disclaimer

This project was conducted for educational and internship learning purposes using supplied forensic challenge evidence. Findings are limited to the available artefacts and should not be interpreted as proof of activities that were not independently verified.

---

**Project:** Operation DarkLeaf  
**Author:** Dhriti Bhatt  
**Batch:** 2026
