---
name: stealth-bypass
description: Modifies scanning tool arguments dynamically using stealth parameters to bypass filtered ports, ICMP blocks, and WAF drops.
category: security
---

# Firewall & WAF Stealth Bypass Protocol

## Step-by-Step Procedure

1. **ICMP Evasion**: Inject `-Pn` flag into nmap
2. **Source Port Spoofing**: Bind to `-g 80` or `-g 443`
3. **Identity Cloaking**: sqlmap `--random-agent --delay=2 --tamper=between,space2comment`
4. **Rate Throttling**: `--delay=3` to break pattern-matching
5. **Fragment Packets**: nmap `-f` flag

## Command Reference

```bash
nmap -sV -sC --script=vuln -T4 -Pn -g 80 -f <target>
sqlmap -u "<url>" --random-agent --delay=2 --tamper=between,space2comment --level=3
dirsearch -u <url> --random-agent --delay=0.5 -H "X-Forwarded-For: 127.0.0.1"
```
