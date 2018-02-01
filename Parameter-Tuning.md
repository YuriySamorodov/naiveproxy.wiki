## Linux kernel

HTTP/2 uses a single connection per host. Most of TCP tuning is no longer needed.

* Use a kernel as new as possible.
* Use BBR congestion control (recommended).
```
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
```
* Turn off `tcp_slow_start_after_idle` (optional). This improves persistent single connection performance slightly.
```
sudo sysctl -w net.ipv4.tcp_slow_start_after_idle=0
```

That's it!

The above two options are not important at server side, so it's OK if you cannot set them.

Do not turn on TCP Fast Open. Its Linux implementation is too conservative to be useful, and its usage is rare in practice thus creating a distinct traffic feature.

References: [[1]](https://hpbn.co/building-blocks-of-tcp/) [[2]](https://github.com/http2/http2-spec/wiki/Ops).

## Chromium

Chromium limits the number of connections per proxy to 32. New connections that exceed this limit will be stalled, but multi-tab browsing often needs more than 32 connections. Create a policy to override this limit.

For Chromium on Linux:
```
sudo mkdir -p /etc/chromium/policies/managed
echo '{ "MaxConnectionsPerProxy": 99 }' | sudo tee /etc/chromium/policies/managed/proxy.json
```

99 is the maximum maximum allowed by Chromium. You are recommended to use an ad-blocker to save on connections.

For Chrome or other OSes, see [[1]](https://www.chromium.org/administrators/policy-templates) [[2]](https://www.chromium.org/administrators/policy-list-3#MaxConnectionsPerProxy).