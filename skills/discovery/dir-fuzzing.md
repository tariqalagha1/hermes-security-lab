---
name: dir-fuzzing
description: Discovers hidden web application paths, admin panels, and backup archives using dirsearch.
category: security
---

# Web Endpoint Fuzzing and Directory Discovery

## Step-by-Step Procedure

1. Run `dirsearch -u <target_url> -e php,html,js,txt,bak,zip,json -t 20`
2. Parse response feed — highlight 200, 403, 301/302
3. Isolate config files, backups, login dashboards
4. Deliver hierarchical directory map.

## Output Format

```
/ (root)
├── /admin/          [200] Login panel
├── /backup/         [200] db_backup.sql.gz
├── /config/         [403] Restricted
├── /.env            [200] Exposed 🔴
└── /wp-admin/       [302] → /wp-login.php
```
