---
name: proxy-rotator
description: Routes scanning tools through Tor SOCKS5 proxy to bypass IP blocks and network filtering.
category: security
---

# Dynamic Proxy Redirection Protocol

## Prerequisites

- Tor running on localhost:9050
- `PySocks` Python module

## Step-by-Step Procedure

1. Start Tor: `tor --SOCKSPort 9050`
2. Verify: `curl --socks5 localhost:9050 https://check.torproject.org/api/ip`
3. Route tools through proxy:
   ```bash
   curl --socks5 localhost:9050 <target>
   ```
4. Circuit refresh: `echo -e "AUTHENTICATE\r\nSIGNAL NEWNYM\r\nQUIT" | nc 127.0.0.1 9051`

## Windows Alternative

```python
import socks, socket
socks.set_default_proxy(socks.SOCKS5, "localhost", 9050)
socket.socket = socks.socksocket
```
