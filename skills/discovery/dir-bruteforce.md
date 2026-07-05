---
name: dir-bruteforce
description: Searches for hidden files and directories on a web server using dirsearch.
category: security
---

# Directory Brute-Forcing

## Prerequisites

- `dirsearch` installed (`pip install dirsearch`)

## Step-by-Step Procedure

1. Run `dirsearch -u <target_url> -e php,txt,html,json -t 20`
2. Monitor for 200 OK or 301/302 Redirect status codes
3. Report exposed directories sorted by status code

## Output Format

| Status | Path | Notes |
|:------:|------|-------|
| 200 | /admin/ | Login dashboard found |
| 301 | /backup/ | Redirect — accessible |
