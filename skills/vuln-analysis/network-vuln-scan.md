---
name: network-vuln-scan
description: Conducts service version fingerprinting, OS discovery, and runs NSE vulnerability scripts.
category: security
---

# Advanced Port and Service Vulnerability Scanning

## Step-by-Step Procedure

1. Run `nmap -sV -sC --script=vuln -T4 <target>`
2. Track service banners and pinpoint outdated versions with CVEs
3. Report findings with severity, CVE, and remediation

## Output Format

| Port | Service | Version | CVE | Risk | Remediation |
|:---:|---------|---------|-----|:----:|-------------|
| 22 | SSH | 6.6.1p1 | CVE-2016-0777 | HIGH | Upgrade to 9.x |
