---
name: adversarial-code-review
description: Multi-agent adversarial code review targeting injection points and cryptographic leaks.
category: security
---

# Adversarial Code Review Protocol

## Step-by-Step Procedure

1. **Subagent: The Breaker** — Input validation, injection vectors, auth bypass
2. **Subagent: The Cryptographer** — Hardcoded tokens, weak ciphers, secrets in logs
3. **Consolidation** — Merge and deduplicate findings
4. **CVSS Scoring** — Apply CVSS v3.1 framework

## Output Format

| File/Line | Category | Vulnerability | Severity | Fix |
|-----------|----------|---------------|:--------:|-----|
| `auth.py:42` | Auth | Missing access control | CRITICAL | Role check |
| `db.py:156` | Injection | SQLi string format | HIGH | Parameterize |
| `config.py:12` | Crypto | Hardcoded API key | HIGH | Env variable |
