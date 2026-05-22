# Attack Technique Overview

This document explains the attacker behaviors targeted in this repository.

---

## PowerShell Encoded Execution

Attackers use encoded PowerShell commands to:
- Hide malicious payloads
- Bypass logging visibility
- Execute scripts without detection

Common flags:
- -enc
- -encodedcommand

---

## Rundll32 Abuse

Legitimate Windows binary abused to:
- Execute malicious DLLs
- Load scripts from AppData or Temp
- Bypass application whitelisting

---

## Certutil Abuse

Certutil is often used to:
- Download external payloads
- Decode encoded files
- Evade network-based detection

---

## Scheduled Task Persistence

Attackers create scheduled tasks to:
- Maintain persistence
- Re-execute malware after reboot
- Run payloads silently in background

---

## LSASS Access

LSASS process is targeted to:
- Extract credentials from memory
- Perform credential dumping
- Enable lateral movement

---

## PsExec Lateral Movement

Used for:
- Remote command execution
- Lateral movement inside networks
- Executing payloads on remote hosts

---

## Phishing Execution Chains

Office applications like Word or Excel are used to:
- Spawn child processes (PowerShell, cmd)
- Execute malicious macros or scripts

---

## Brute Force Attacks

Repeated authentication failures indicate:
- Password guessing attempts
- Credential spraying attacks