---
name: zabbix-maintenance
description: Set or manage maintenance window on hosts or host groups
args: action
user_invocable: true
---

# Zabbix Maintenance Management

Create, list, or remove maintenance windows.

**Action**: {{action}} (create / list / remove — default: create)

## Action: list

1. Use `mcp__zabbix__maintenance_get` with `selectGroups: "extend"`, `selectHosts: "extend"`, `selectTimeperiods: "extend"`.
2. Present active and upcoming maintenance windows:

| Name | Type | Hosts/Groups | Start | End | Data Collection |
|------|------|-------------|-------|-----|-----------------|

## Action: create

1. Ask the user:
   - **Target**: host name(s) or host group name(s) to put in maintenance
   - **Duration**: how long (e.g. "2 hours", "until tomorrow 8:00", "30 minutes")
   - **Reason/Description**: why the maintenance is being set
   - **With data collection?** (yes = still collect data but suppress alerts, no = stop collection entirely). Default: yes (collect data, suppress alerts only).

2. Resolve targets:
   - For hosts: use `mcp__zabbix__host_get` with `search` to find hostids
   - For groups: use `mcp__zabbix__hostgroup_get` with `search` to find groupids
   - Confirm found targets with user before proceeding

3. Calculate time period:
   - `active_since` and `active_till` as unix timestamps
   - `timeperiods` with `timeperiod_type: 0` (one-time), `start_date` and `period` in seconds

4. Use `mcp__zabbix__maintenance_create` with:
   - `name`: "[Maintenance] {reason} - {date}"
   - `active_since`, `active_till`
   - `hostids` and/or `groupids`
   - `maintenance_type`: 0 (with data collection) or 1 (without)
   - `timeperiods`
   - `description`: user-provided reason

5. Confirm creation and show summary.

## Action: remove

1. Use `mcp__zabbix__maintenance_get` to list current maintenance windows.
2. Let the user pick which to remove.
3. Use `mcp__zabbix__maintenance_delete` with the selected maintenanceid(s).
4. Confirm deletion.
