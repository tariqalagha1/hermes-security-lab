---
name: docker-hardening
description: Inspects Docker environments for dangerous runtime configurations, root access, and exposed sockets.
category: security
---

# Docker Container Security Hardening Audit

## Step-by-Step Procedure

1. `docker ps --format "{{.ID}}: {{.Image}}"`
2. For each container:
   - `docker inspect --format='{{.HostConfig.Privileged}}' <id>`
   - `docker inspect --format='{{.HostConfig.ReadonlyRootfs}}' <id>`
   - Check for docker.sock mounts
3. Compile security checklist.

## Security Checklist

- [ ] No privileged containers
- [ ] Non-root USER
- [ ] Read-only root filesystem
- [ ] No docker.sock mounted
- [ ] Security options applied
- [ ] Capabilities dropped
