---
name: zabbix-audit
description: Audit Zabbix configuration - find hosts without templates, orphaned triggers, disabled items
user_invocable: true
---

# Zabbix Configuration Audit

Scan the Zabbix configuration for inconsistencies, misconfigurations, and hygiene issues.

## Steps

1. **Hosts without templates**: Use `mcp__zabbix__host_get` with `selectParentTemplates: ["templateid"]` and `filter: {"status": "0"}`. Flag hosts that have zero linked templates.

2. **Hosts without items**: Use `mcp__zabbix__host_get` with `withItems: false` to find monitored hosts that have no items (or only disabled items).

3. **Unsupported items**: Use `mcp__zabbix__item_get` with `filter: {"state": "1"}`, `selectHosts: ["name"]`, `limit: 100`. Group by host and item key to identify patterns.

4. **Disabled triggers on enabled hosts**: Use `mcp__zabbix__trigger_get` with `filter: {"status": "1"}`, `selectHosts: ["name", "status"]`. Flag triggers disabled on otherwise monitored hosts.

5. **Hosts with no recent data**: Use `mcp__zabbix__host_get` for monitored hosts, then check `lastaccess` or item `lastclock` values for staleness.

6. **Empty host groups**: Use `mcp__zabbix__hostgroup_get` with `selectHosts: "count"`. Flag groups with zero hosts.

7. **Naming conventions**: Check host names for consistency (uppercase/lowercase mix, special characters, missing prefixes).

8. Present results as an audit report:

   - **Critical** (needs immediate attention)
   - **Warning** (should be fixed)
   - **Info** (nice to clean up)

   Include count of issues found and specific examples for each category.
