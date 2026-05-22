# Threat Hunting & Detection Engineering Lab

This repository contains practical threat hunting and detection engineering content built using real-world SOC methodologies.

It combines:
- Sigma detection rules
- Splunk threat hunting queries
- Microsoft Sentinel KQL detections
- MITRE ATT&CK mappings
- Detection tuning and analysis notes

---

## Purpose

The goal of this project is to simulate real SOC detection engineering workflows by:

- Identifying adversary behavior patterns
- Writing platform-agnostic detection logic (Sigma)
- Translating detections into SIEM queries (Splunk, KQL)
- Understanding false positives and detection tuning
- Mapping detections to MITRE ATT&CK

---

## Structure
- sigma-detection-rules/
- threat-hunting-spl/
- kql-detections/
- notes/

---

## Covered Techniques

- PowerShell execution and obfuscation
- LOLBin abuse (certutil, rundll32)
- Credential dumping (LSASS access)
- Persistence via scheduled tasks
- Lateral movement (PsExec, ADMIN$)
- Phishing execution chains
- Brute force detection
- Behavioral anomaly hunting

---

## Author

Praneeth  
SOC Analyst | Threat Hunter | Detection Engineering (Sigma, Splunk, KQL)