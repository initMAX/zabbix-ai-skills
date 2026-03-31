---
name: zabbix-export-template
description: Export Zabbix template to YAML/XML/JSON file for backup or migration
args: template
user_invocable: true
---

# Export Zabbix Template

Search for a template and export its full configuration to a file.

**Template**: {{template}}

## Steps

1. **Find the template**: Use `mcp__zabbix__template_get` with `search: {"name": "{{template}}"}`, `searchWildcardsEnabled: true`, `output: ["templateid", "name", "description"]`, `selectGroups: "extend"`, `selectParentTemplates: ["name"]`.

2. If multiple matches, show them and ask the user to pick one. If no match, suggest similar names.

3. **Show template overview** before export:
   - Use `mcp__zabbix__item_get` with `templateids` and `countOutput: true` for item count
   - Use `mcp__zabbix__trigger_get` with `templateids` and `countOutput: true` for trigger count
   - Use `mcp__zabbix__discoveryrule_get` with `templateids` and `countOutput: true` for LLD rule count
   - Use `mcp__zabbix__graphprototype_get` / `mcp__zabbix__graph_get` for graph count

   ```
   Template: Linux by Zabbix agent
   Items: 42 | Triggers: 15 | LLD Rules: 3 | Graphs: 8
   Linked templates: Template Module ICMP Ping
   ```

4. **Ask format**: YAML (default), XML, or JSON.

5. **Export**: Use `mcp__zabbix__configuration_export` with:
   - `format`: chosen format
   - `options`: `{"templates": ["<templateid>"]}`

6. **Save to file**: Write the exported content to `./exports/<template_name>.<format>` (sanitize filename — lowercase, replace spaces with underscores).

7. Confirm the file was saved and show the path.
