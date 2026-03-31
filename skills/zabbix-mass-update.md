---
name: zabbix-mass-update
description: Bulk update hosts - add/remove templates, tags, groups, macros on multiple hosts
args: action
user_invocable: true
---

# Zabbix Mass Update

Perform bulk operations on multiple hosts at once.

**Action**: {{action}} (description of what to do, e.g. "add template Linux to all hosts in group Servers")

## Steps

1. **Parse the request**: Understand what the user wants:
   - **Operation**: add / remove / replace
   - **What**: template, tag, group, macro, or combination
   - **Target**: which hosts (by name pattern, group, tag filter)

2. **Resolve targets**: Find matching hosts using `mcp__zabbix__host_get` with appropriate filters:
   - By group: `groupids`
   - By name pattern: `search: {"name": "..."}`, `searchWildcardsEnabled: true`
   - By tag: `tags` filter
   - Show the list of matched hosts and count

3. **Resolve objects to add/remove**:
   - Templates: use `mcp__zabbix__template_get` to find templateids
   - Groups: use `mcp__zabbix__hostgroup_get` to find groupids
   - Tags/macros: use values provided by user

4. **Preview changes**: Show exactly what will happen:
   ```
   Action: Add template "Linux by Zabbix agent active" to 15 hosts

   Affected hosts:
     - web-prod-01 (already has template — skip)
     - web-prod-02
     - web-prod-03
     - app-01
     ... and 11 more

   Hosts to update: 14 (1 skipped — already has template)
   ```

5. **Ask for confirmation**: User must confirm before proceeding.

6. **Execute**: Use the appropriate mass API:
   - `mcp__zabbix__host_massadd` for adding templates, groups, tags, macros
   - `mcp__zabbix__host_massremove` for removing templates, groups, tags, macros
   - `mcp__zabbix__host_massupdate` for replacing/overwriting

7. **Verify**: Use `mcp__zabbix__host_get` on a sample of updated hosts to confirm changes took effect.

8. **Report**:
   ```
   Mass update complete:
     Updated: 14 hosts
     Skipped: 1 host (already had template)
     Failed:  0
   ```
