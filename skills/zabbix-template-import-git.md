---
name: zabbix-template-import-git
description: Import/update Zabbix template from a git repository (YAML/XML/JSON file)
args: source
user_invocable: true
---

# Import Zabbix Template from Git

Update or create a Zabbix template by importing it from a git repository.

**Source**: {{source}} (path to file, git repo URL, or branch:path)

## Steps

1. **Resolve the source file**:
   - If `{{source}}` is a local file path: read it directly
   - If `{{source}}` is a git repo URL: clone/fetch it to a temp location, then ask user which template file to import
   - If `{{source}}` is `branch:path` format: checkout that branch, read the file
   - If not specified: search current repo for template files (`*.yaml`, `*.xml`, `*.json` in common locations like `templates/`, `exports/`) and let the user pick

2. **Detect format**: Determine if the file is YAML, XML, or JSON based on extension and content.

3. **Dry-run comparison**: Use `mcp__zabbix__configuration_importcompare` with:
   - `format`: detected format
   - `source`: file content as string
   - `rules`: use update-only rules (see below)

   Show what would change:
   ```
   Template: Linux by Zabbix agent active

   Changes detected:
     Items:    +3 new, ~5 modified, -1 removed
     Triggers: ~2 modified
     LLD:      no changes
     Macros:   +1 new
   ```

4. **Ask user to confirm** the import and which rules to apply:
   - **Create new**: create objects that exist in file but not in Zabbix (default: yes)
   - **Update existing**: update objects that exist in both (default: yes)
   - **Delete missing**: delete objects that exist in Zabbix but not in file (default: no — safer)

5. **Import**: Use `mcp__zabbix__configuration_import` with:
   - `format`: detected format
   - `source`: file content
   - `rules`:
     ```json
     {
       "templates": {"createMissing": true, "updateExisting": true},
       "items": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "triggers": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "discoveryRules": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "graphs": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "templateLinkage": {"createMissing": true, "deleteMissing": false},
       "valueMaps": {"createMissing": true, "updateExisting": true},
       "templateDashboards": {"createMissing": true, "updateExisting": true, "deleteMissing": false}
     }
     ```
   - Override `deleteMissing: true` for categories where user explicitly chose to delete

6. **Verify**: Use `mcp__zabbix__template_get` to confirm the template exists and check item/trigger counts match expectations.

7. **Summary**:
   ```
   Import successful:
     Source:   templates/linux_agent_active.yaml (branch: main)
     Template: Linux by Zabbix agent active
     Result:   3 items added, 5 items updated, 2 triggers updated, 1 macro added
   ```
