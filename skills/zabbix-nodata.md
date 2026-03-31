---
name: zabbix-nodata
description: Find hosts and items that stopped sending data
user_invocable: true
---

# Zabbix No-Data Finder

Identify hosts and items that have stopped reporting data.

## Steps

1. **Hosts with availability problems**: Use `mcp__zabbix__host_get` with `filter: {"status": "0"}` and `selectInterfaces: "extend"`. Check each interface's `available` field — value `2` means unavailable.

2. **Nodata triggers firing**: Use `mcp__zabbix__trigger_get` with `search: {"description": "nodata"}`, `searchWildcardsEnabled: true`, `only_true: true`, `selectHosts: ["name"]`.

3. **Recently changed to unavailable**: Use `mcp__zabbix__event_get` filtered for trigger events related to agent/SNMP unreachability, `sortfield: "clock"`, `sortorder: "DESC"`, `limit: 50`.

4. **Items with stale data**: Use `mcp__zabbix__item_get` with `filter: {"status": "0", "state": "0"}` and check `lastclock`. Flag items where `lastclock` is older than 2x their `delay` interval.

5. Present results:

   **Unreachable Hosts** (no communication at all):
   | Host | Interface | Last Seen | Down Since |
   |------|-----------|-----------|------------|

   **Stale Items** (host alive but specific items stopped):
   | Host | Item | Last Value | Last Update | Expected Interval |
   |------|------|------------|-------------|-------------------|

6. Suggest troubleshooting steps:
   - For unreachable hosts: check network, firewall, agent status
   - For stale items: check item config, permissions, log files
