---
name: zabbix-backup
description: Full configuration export/backup of Zabbix to git - templates, hosts, actions, media types
args: scope
user_invocable: true
---

# Zabbix Configuration Backup to Git

Export complete Zabbix configuration and commit it to git for version-controlled backups.

**Scope**: {{scope}} (full / templates / hosts / actions — default: full)

## Steps

1. **Determine scope**: What to export:
   - **full**: everything below
   - **templates**: all templates
   - **hosts**: all host configurations
   - **actions**: all actions, media types, user groups

2. **Create backup directory structure**:
   ```
   backups/
   └── YYYY-MM-DD/
       ├── templates/
       │   ├── <group_name>/
       │   │   ├── template_1.yaml
       │   │   └── template_2.yaml
       │   └── ...
       ├── hosts/
       │   ├── <group_name>/
       │   │   ├── host_1.yaml
       │   │   └── host_2.yaml
       │   └── ...
       ├── actions/
       │   ├── trigger_actions.yaml
       │   ├── discovery_actions.yaml
       │   └── autoregistration_actions.yaml
       ├── mediatypes/
       │   └── all_mediatypes.yaml
       ├── maps/
       │   └── all_maps.yaml
       └── manifest.json
   ```

3. **Export templates**:
   - Use `mcp__zabbix__template_get` to list all templates with groups
   - For each template, use `mcp__zabbix__configuration_export` with `format: "yaml"` and `options: {"templates": [id]}`
   - Save to `templates/<group>/<name>.yaml`

4. **Export hosts**:
   - Use `mcp__zabbix__host_get` to list all hosts with groups
   - For each host, use `mcp__zabbix__configuration_export` with `options: {"hosts": [id]}`
   - Save to `hosts/<group>/<name>.yaml`

5. **Export actions, media types, maps**:
   - Use `mcp__zabbix__configuration_export` with `options: {"actions": [...ids], "mediaTypes": [...ids], "maps": [...ids]}`

6. **Create manifest**: Write `manifest.json` with:
   ```json
   {
     "zabbix_version": "7.0.4",
     "backup_date": "2026-03-31T14:30:00Z",
     "scope": "full",
     "counts": {
       "templates": 42,
       "hosts": 120,
       "actions": 15,
       "media_types": 5,
       "maps": 3
     }
   }
   ```

7. **Git commit**:
   - Stage all files in `backups/YYYY-MM-DD/`
   - Commit: `"backup(zabbix): full configuration export YYYY-MM-DD"`
   - Ask if user wants to push

8. **Report**:
   ```
   Backup complete:
     Date:      2026-03-31
     Scope:     full
     Templates: 42 exported
     Hosts:     120 exported
     Actions:   15 exported
     Location:  backups/2026-03-31/
     Commit:    abc1234
   ```

9. **Cleanup old backups**: Ask if user wants to keep only last N backups in git (delete older backup directories).
