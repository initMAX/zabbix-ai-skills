---
name: zabbix-migrate
description: Migrate hosts or templates between Zabbix instances using multi-server MCP configuration
args: action
user_invocable: true
---

# Migrate Between Zabbix Instances

Migrate hosts, templates, or configuration between two Zabbix instances connected via multi-server MCP.

**Action**: {{action}} (optional — "template", "host", "compare", default: interactive)

## Prerequisites

This skill requires two or more Zabbix servers configured in your MCP setup. The MCP tool names will include the server name prefix when multiple servers are connected.

## Steps

1. **Identify available servers**: Use `mcp__zabbix__health_check` to list connected Zabbix instances. If only one server is connected, inform the user they need multi-server MCP configuration and stop.

2. **Ask the user**:
   - **Source**: which Zabbix instance to export from
   - **Target**: which Zabbix instance to import to
   - **What to migrate**: template(s), host(s), or full config scope
   - **Mode**: copy (add to target) or sync (make target match source)

## Action: template

3. **List templates on source**: Use `mcp__zabbix__template_get` on the source server. Let the user pick which template(s) to migrate.

4. **Export from source**: Use `mcp__zabbix__configuration_export` on the source server with:
   - `format`: "yaml"
   - `options`: `{"templates": ["<templateid>"]}`

5. **Compare with target**: Use `mcp__zabbix__configuration_importcompare` on the target server with the exported content to show what will change.

6. **Confirm and import**: After user confirmation, use `mcp__zabbix__configuration_import` on the target server with appropriate rules.

## Action: host

3. **List hosts on source**: Use `mcp__zabbix__host_get` on the source server with `selectGroups`, `selectParentTemplates`, `selectInterfaces`, `selectMacros`, `selectTags`. Let the user pick hosts.

4. **Check dependencies on target**:
   - Verify required host groups exist (create if missing with `mcp__zabbix__hostgroup_create`)
   - Verify required templates exist (offer to migrate them first)

5. **Create hosts on target**: Use `mcp__zabbix__host_create` on the target server with all properties from the source host.

6. **Verify**: Confirm hosts were created on target, check agent connectivity.

## Action: compare

3. **Compare configurations**: Fetch key objects from both instances and compare:
   - Templates: count, names, versions
   - Host groups: count, names
   - Hosts: count per group
   - Actions: count, status
   - Media types: count, types

4. **Present comparison**:

   ```
   Instance Comparison
   ═══════════════════════════════════════════════════

   | Object | Source (prod) | Target (staging) | Diff |
   |--------|-------------|-----------------|------|
   | Hosts | 156 | 142 | +14 |
   | Templates | 45 | 38 | +7 |
   | Host groups | 12 | 10 | +2 |
   | Actions | 8 | 6 | +2 |
   | Media types | 4 | 3 | +1 |

   Missing on target:
   - Templates: Linux by Zabbix agent 7.0, Custom App Monitor, ...
   - Groups: DMZ, Staging
   - Hosts: 14 hosts not present on target
   ```
