---
name: zabbix-move-proxy
description: Move hosts between Zabbix proxies or from proxy to server and back
args: action
user_invocable: true
---

# Zabbix Move Proxy

Move hosts between proxies, or between proxy and direct server monitoring.

**Action**: {{action}} (e.g. "move hosts from proxy-old to proxy-new", "move group X to proxy Y")

## Steps

1. **List proxies**: Use `mcp__zabbix__proxy_get` with `output: ["proxyid", "name", "status", "lastaccess"]`, `selectHosts: "count"`.

   | Proxy | Status | Hosts | Last Seen |
   |-------|--------|-------|-----------|
   | proxy-dc1 | Active | 45 | 10s ago |
   | proxy-dc2 | Active | 32 | 15s ago |

2. **Determine what to move**:
   - Ask for source: proxy name, host group, or specific hosts
   - Ask for destination: target proxy name, or "server" (direct monitoring)

3. **Resolve hosts to move**: Use `mcp__zabbix__host_get` with:
   - `proxyids` filter for "all hosts from proxy X"
   - `groupids` for "all hosts in group X"
   - `search` for specific hosts

4. **Preview**:
   ```
   Move 45 hosts from proxy-dc1 to proxy-dc2

   Hosts:
     - web-01 (proxy-dc1 → proxy-dc2)
     - web-02 (proxy-dc1 → proxy-dc2)
     ... and 43 more

   WARNING: Moving hosts will cause a brief gap in monitoring data
   while the new proxy picks up the hosts.
   ```

5. **Confirm** with user.

6. **Execute**: Use `mcp__zabbix__host_massupdate` with:
   - `hosts`: array of hostids
   - `proxyid`: target proxy ID (or `"0"` for direct server monitoring)

7. **Verify**: Wait a moment, then check:
   - Use `mcp__zabbix__host_get` to confirm `proxyid` changed
   - Check target proxy's host count increased

8. **Report**:
   ```
   Move complete:
     Moved: 45 hosts
     From:  proxy-dc1 (now 0 hosts)
     To:    proxy-dc2 (now 77 hosts)

   Monitor proxy-dc2 for load — it now handles more hosts.
   ```
