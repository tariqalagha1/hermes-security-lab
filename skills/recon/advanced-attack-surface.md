---
name: advanced-attack-surface
description: Multi-tool pipeline for autonomous subdomain discovery, alive probing, and endpoint fuzzing.
category: security
---

# Advanced Attack Surface Mapping Pipeline

Multi-tool pipeline for subdomain discovery, alive probing, and endpoint fuzzing.

## Prerequisites

- `subfinder`, `httpx`, `dirsearch`

## Step-by-Step Procedure

1. **Passive Subdomain Harvesting**: `subfinder -d "<TARGET_DOMAIN>" -silent -o passive_subs.txt`
2. **Active HTTP Probing**: `httpx -l passive_subs.txt -status-code -title -tech-detect -silent -o active_targets.txt`
3. **Endpoint Fuzzing**: `dirsearch -l active_targets.txt -e php,html,json,bak,zip -t 40 --random-agent --format=markdown -o dir_results.md`
4. **Dashboard Report**: Consolidate findings into executive exposure map.

## Output Format

| Subdomain | Status | Tech Stack | Exposed Paths | Risk |
|-----------|:------:|------------|---------------|:----:|
| app.target.com | 200 | nginx, React | /admin, /api | HIGH |
