---
name: nmap-recon
description: Scans a target network for open ports and vulnerable entry points using nmap.
category: security
---

# Network Reconnaissance

Scans a target network for open ports, service versions, and vulnerable entry points.

## Prerequisites

- `nmap` installed on the system

## Step-by-Step Procedure

1. Open the terminal tool.
2. If nmap is not installed, install it: `winget install -e --id Insecure.Nmap` (Windows) or `apt-get install -y nmap` (Linux).
3. Run `nmap -sV -sC -T4 <target>` with the user's provided target IP or domain.
4. Analyze the output for outdated software versions, exposed services, and suspicious ports.
5. Report a markdown table of open ports with service names, versions, and risk assessment.

## Output Format

| Port | State | Service | Version | Risk | Remediation |
|:---:|:------|---------|---------|:----:|-------------|
| 22 | Open | SSH | OpenSSH X.Y | HIGH | Upgrade |
| 80 | Open | HTTP | nginx | LOW | — |
