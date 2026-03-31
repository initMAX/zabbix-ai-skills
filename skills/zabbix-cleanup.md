---
name: zabbix-cleanup
description: Clean up Zabbix - disabled hosts, empty groups, orphaned actions, unused templates
user_invocable: true
---

# Zabbix Cleanup

Find and remove unused, disabled, or orphaned objects from Zabbix.

## Steps

### 1. Disabled hosts

Use `mcp__zabbix__host_get` with `filter: {"status": "1"}`, `output: ["name", "host", "description"]`, `selectGroups: ["name"]`, `selectTags: "extend"`.

Show disabled hosts. Ask user:
- Delete hosts disabled for more than X days? (check `disable_until` or last event time)
- Or select specific hosts to delete?

### 2. Empty host groups

Use `mcp__zabbix__hostgroup_get` with `selectHosts: "count"`.
Flag groups where host count = 0. Exclude system groups (like "Templates/*").

### 3. Unused templates

Use `mcp__zabbix__template_get` with `selectHosts: "count"`, `selectParentTemplates: "count"`.
Flag templates linked to 0 hosts AND not linked to other templates as parent.

### 4. Orphaned actions

Use `mcp__zabbix__action_get` with `selectOperations: "extend"`, `selectFilter: "extend"`.
Check for:
- Actions referencing deleted host groups or templates
- Actions with no operations configured
- Disabled actions

### 5. Disabled items

Use `mcp__zabbix__item_get` with `filter: {"status": "1"}`, `countOutput: true`, `groupCount: true`, `groupBy: "hostid"`.
Show hosts with the most disabled items.

### 6. Old maintenance windows

Use `mcp__zabbix__maintenance_get`.
Flag maintenance windows where `active_till` is in the past — they're expired and can be removed.

### 7. Empty template groups

Use `mcp__zabbix__templategroup_get` with `selectTemplates: "count"`.
Flag groups with 0 templates.

### 8. Present cleanup plan

```
Cleanup Summary:
  Disabled hosts:       12 (oldest: 180 days ago)
  Empty host groups:     4
  Unused templates:      7
  Orphaned actions:      2
  Expired maintenance:   3
  Empty template groups: 1

  Total objects to clean: 29
```

### 9. Confirm and execute

For each category, ask user to confirm deletion. Execute using the appropriate delete API:
- `mcp__zabbix__host_delete`
- `mcp__zabbix__hostgroup_delete`
- `mcp__zabbix__template_delete`
- `mcp__zabbix__action_delete`
- `mcp__zabbix__maintenance_delete`
- `mcp__zabbix__templategroup_delete`

Never auto-delete — always list and confirm per category.

### 10. Report

```
Cleanup complete:
  Deleted: 8 hosts, 4 groups, 3 maintenance windows
  Skipped: 4 templates (user chose to keep), 2 actions
  Freed:   approximately X items and Y triggers removed with hosts
```
