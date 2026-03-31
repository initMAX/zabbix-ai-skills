---
name: zabbix-template-to-git
description: Export Zabbix template to git repo with proper structure, diff, and commit
args: template
user_invocable: true
---

# Export Zabbix Template to Git

Export a template from Zabbix and commit it to a git repository for version control.

**Template**: {{template}}

## Steps

1. **Find the template**: Use `mcp__zabbix__template_get` with `search: {"name": "{{template}}"}`, `searchWildcardsEnabled: true`, `output: ["templateid", "name", "description"]`, `selectGroups: "extend"`, `selectParentTemplates: ["name"]`.

   If multiple matches, show them and let user pick. If not specified, list all templates and let user choose.

2. **Template overview**:
   - Use `mcp__zabbix__item_get` with `templateids`, `countOutput: true`
   - Use `mcp__zabbix__trigger_get` with `templateids`, `countOutput: true`
   - Use `mcp__zabbix__discoveryrule_get` with `templateids`, `countOutput: true`

   ```
   Template: Linux by Zabbix agent active
   Items: 42 | Triggers: 15 | LLD Rules: 3
   Linked to: Template Module ICMP Ping
   ```

3. **Export**: Use `mcp__zabbix__configuration_export` with:
   - `format`: "yaml" (best for git diffs)
   - `options`: `{"templates": ["<templateid>"]}`

4. **Determine target path**:
   - Default structure: `templates/<group>/<template_name_sanitized>.yaml`
   - Sanitize: lowercase, spaces to underscores, remove special chars
   - Example: `templates/Templates_OS/linux_by_zabbix_agent_active.yaml`
   - If the file already exists, it will be overwritten (that's the point — updating)

5. **Create directory structure** if needed and write the file.

6. **Show diff**: If the file already existed, run `git diff` on it to show what changed since last export. Present a human-readable summary:
   ```
   Changes since last export:
     + Added item: system.cpu.steal
     ~ Modified trigger: High CPU utilization (threshold 80 -> 90)
     - Removed macro: {$CPU_WARN}
   ```

   If the file is new, note that this is the initial export.

7. **Ask about commit**: Ask user if they want to commit the change. If yes:
   - Stage the template file
   - Commit with message: `"chore(zabbix): export template <name>"`
   - Ask if they want to push

8. **Summary**:
   ```
   Exported to git:
     Template:  Linux by Zabbix agent active
     File:      templates/Templates_OS/linux_by_zabbix_agent_active.yaml
     Status:    Updated (3 changes from previous version)
     Commit:    a1b2c3d - chore(zabbix): export template Linux by Zabbix agent active
   ```
