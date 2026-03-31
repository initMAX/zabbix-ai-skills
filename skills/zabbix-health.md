---
name: zabbix-health
description: Check Zabbix infrastructure health - server, proxies, agents, unreachable hosts
user_invocable: true
---

# Zabbix Health Check

Perform a comprehensive health check of the Zabbix monitoring infrastructure.

## Steps

1. **Server health**: Use `mcp__zabbix__health_check` to verify the Zabbix server is responding.

2. **Proxies**: Use `mcp__zabbix__proxy_get` with `output: ["name", "status", "lastaccess", "version"]` to list all proxies. Flag any proxy where `lastaccess` is older than 5 minutes.

3. **Unreachable hosts**: Use `mcp__zabbix__host_get` with `filter: {"status": "0"}` and check for hosts with availability issues. Look for hosts where the agent, SNMP, JMX, or IPMI interface is unavailable.

4. **Disabled hosts**: Use `mcp__zabbix__host_get` with `filter: {"status": "1"}` and `countOutput: true` to count disabled hosts.

5. **Unsupported items**: Use `mcp__zabbix__item_get` with `filter: {"state": "1"}` and `countOutput: true` to count unsupported items.

6. Present a health dashboard:

```
Zabbix Server:    OK/FAIL
Proxies:          X total, Y unhealthy
Hosts:            X monitored, Y unreachable, Z disabled
Items:            X unsupported
```

7. List specific unhealthy components with details and suggested remediation.
