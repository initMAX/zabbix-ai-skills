---
name: zabbix-diff-config
description: Compare configuration between two Zabbix instances or between Zabbix and git backup
args: mode
user_invocable: true
---

# Zabbix Configuration Diff

Compare Zabbix configuration between two sources to find differences.

**Mode**: {{mode}} (instances / backup — default: backup)

## Mode: backup

Compare current Zabbix state against the last git backup in `backups/` directory.

### Steps

1. **Find latest backup**: Look for the most recent `backups/YYYY-MM-DD/` directory. Read `manifest.json` for metadata.

2. **Export current state**: For each template/host in the backup, export the current version from Zabbix using `mcp__zabbix__configuration_export`.

3. **Compare**: For each object, diff the backup YAML against the current export.
   - Use line-by-line comparison to identify added/changed/removed elements

4. **Present**:
   ```
   Config Diff: Zabbix (live) vs Backup (2026-03-25)

   TEMPLATES:
     ~ Linux by Zabbix agent active — 3 items changed, 1 trigger modified
     + New Template XYZ — exists in Zabbix but not in backup (added since backup)
     - Old Template ABC — in backup but not in Zabbix (deleted since backup)
     = 39 templates unchanged

   HOSTS:
     ~ web-prod-01 — group changed, 1 macro updated
     + new-host-05 — new since backup
     = 118 hosts unchanged

   ACTIONS:
     = 15 actions unchanged
   ```

5. For changed objects, show detailed diff on request.

## Mode: instances

Compare configuration between two Zabbix instances (requires two MCP connections or one MCP + one API export file).

### Steps

1. **Determine sources**: Since we typically have one MCP connection, ask user to:
   - Provide an export file from the second instance, OR
   - Provide API credentials for the second instance to use via `mcp__zabbix__zabbix_raw_api_call`

2. **Compare templates**: List templates on both sides, match by name:
   - Templates only in Instance A
   - Templates only in Instance B
   - Templates in both — compare item counts, trigger counts, macro values

3. **Compare global settings**:
   - Use `mcp__zabbix__settings_get` for current instance
   - Compare against exported settings from the other instance
   - Flag differences in housekeeping, authentication, etc.

4. **Compare global macros**: Use `mcp__zabbix__usermacro_get` with `globalmacro: true`.

5. **Compare media types**: Use `mcp__zabbix__mediatype_get`.

6. **Compare user groups & roles**: Use `mcp__zabbix__usergroup_get`, `mcp__zabbix__role_get`.

7. **Present summary**:

   | Category | Only in A | Only in B | Different | Same |
   |----------|-----------|-----------|-----------|------|
   | Templates | 5 | 2 | 8 | 30 |
   | Global macros | 1 | 0 | 3 | 10 |
   | Media types | 0 | 1 | 1 | 4 |
   | User groups | 0 | 0 | 2 | 5 |
   | Settings | — | — | 4 | 20 |

8. **Suggest sync actions**: For each difference, suggest how to synchronize (export from A → import to B, or vice versa).
