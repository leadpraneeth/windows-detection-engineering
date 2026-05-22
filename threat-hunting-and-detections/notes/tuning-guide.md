# Detection Tuning Guide

Detection rules in real environments must balance visibility and false positives.

This document outlines how to tune detections in this repository.

---

## PowerShell EncodedCommand

### Common false positives:
- Admin scripts using -enc
- Automation tools (SCCM, deployment scripts)

### Tuning ideas:
- Exclude known admin accounts
- Filter signed PowerShell modules
- Add parent process filtering

---

## Rundll32 Abuse

### False positives:
- Legitimate Windows system operations
- Driver or control panel operations

### Tuning ideas:
- Focus on unusual parent processes
- Look for execution from AppData or Temp
- Correlate with network activity

---

## Certutil Download

### False positives:
- IT admin file transfers
- Internal tooling using certutil

### Tuning ideas:
- Restrict to external URLs only
- Exclude trusted subnets
- Combine with process ancestry

---

## Scheduled Tasks

### False positives:
- Software updates
- Enterprise automation tasks

### Tuning ideas:
- Focus on user-created tasks
- Flag tasks executing from user directories
- Monitor unusual task names or triggers

---

## LSASS Access

### False positives:
- Security tools (EDR, AV)
- Credential management tools

### Tuning ideas:
- Exclude known security product processes
- Monitor access rights patterns
- Alert on unusual source processes

---

## PsExec Activity

### False positives:
- IT remote administration
- System deployment tools

### Tuning ideas:
- Focus on non-admin accounts
- Monitor unusual host pairs
- Detect repeated lateral movement patterns

---

## General Rule Tuning Principles

- Context matters more than single events
- Correlation reduces noise
- Baseline normal activity before alerting
- Combine process + network + user context when possible