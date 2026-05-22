# MITRE ATT&CK Coverage Map

This section maps detections in this repository to MITRE ATT&CK techniques.

---

## Execution

| Technique | ID | Detection |
|----------|----|----------|
| PowerShell | T1059.001 | EncodedCommand detection |
| Command and Scripting Interpreter | T1059 | Script-based execution patterns |

---

## Defense Evasion

| Technique | ID | Detection |
|----------|----|----------|
| Obfuscated Files or Information | T1027 | Encoded PowerShell execution |
| System Binary Proxy Execution | T1218 | rundll32 abuse detection |
| Signed Binary Proxy Execution | T1218.011 | certutil download abuse |

---

## Persistence

| Technique | ID | Detection |
|----------|----|----------|
| Scheduled Task | T1053.005 | Suspicious scheduled task creation |

---

## Credential Access

| Technique | ID | Detection |
|----------|----|----------|
| OS Credential Dumping | T1003 | LSASS memory access attempts |

---

## Lateral Movement

| Technique | ID | Detection |
|----------|----|----------|
| Remote Services | T1021 | PsExec / ADMIN$ usage |

---

## Initial Access

| Technique | ID | Detection |
|----------|----|----------|
| Phishing | T1566 | Office app process chains |

---

## Discovery

| Technique | ID | Detection |
|----------|----|----------|
| System Information Discovery | T1082 | Baseline process anomalies |

---

## Coverage Summary

This repository focuses on:

- Execution techniques
- Defense evasion
- Credential access
- Lateral movement
- Persistence

Goal is to simulate real SOC detection engineering coverage across attacker lifecycle stages.