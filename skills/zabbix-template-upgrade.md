---
name: zabbix-template-upgrade
description: Upgrade Zabbix templates from official Zabbix git repository, auto-detects version/branch
args: template
user_invocable: true
---

# Upgrade Zabbix Template from Official Repository

Upgrade a template in your Zabbix instance using the latest version from the official Zabbix git repository.

**Official repo**: https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates
**Template filter**: {{template}} (optional — if not specified, list available templates to choose from)

## Steps

1. **Detect Zabbix version**: Use `mcp__zabbix__health_check` or `mcp__zabbix__settings_get` to determine the running Zabbix server version (e.g. `7.0.4`, `6.4.12`).

2. **Map version to git branch**:
   - Extract major.minor from the version (e.g. `7.0.4` → `7.0`)
   - The corresponding branch is `release/<major.minor>` (e.g. `release/7.0`)
   - Construct the raw URL base: `https://git.zabbix.com/rest/api/1.0/projects/ZBX/repos/zabbix/browse/templates?at=refs/heads/release/<major.minor>`
   - Inform the user: "Your Zabbix is version X.Y.Z, using branch `release/X.Y`"

3. **Find the template in git**:
   - Use WebFetch to browse `https://git.zabbix.com/rest/api/1.0/projects/ZBX/repos/zabbix/browse/templates?at=refs/heads/release/<major.minor>` to list template categories (directories like `app/`, `net/`, `os/`, `server/`, etc.)
   - If `{{template}}` is specified, search for matching directory/file names
   - If not specified, let user browse the categories and pick a template
   - Templates are typically at paths like: `templates/<category>/<template_name>/template_<name>.yaml`
   - Fetch the raw template file using: `https://git.zabbix.com/rest/api/1.0/projects/ZBX/repos/zabbix/raw/templates/<path>?at=refs/heads/release/<major.minor>`

4. **Identify matching template in Zabbix**:
   - Parse the template name from the YAML file (look for `template:` or `name:` field)
   - Use `mcp__zabbix__template_get` with `search` to find the corresponding template in Zabbix
   - If not found, ask user if they want to create it as a new template

5. **Compare versions**: Use `mcp__zabbix__configuration_importcompare` with the fetched template content to show differences:
   ```
   Template: Linux by Zabbix agent active
   Zabbix version: 7.0.4 | Git branch: release/7.0

   Changes from official:
     Items:      +5 new, ~3 modified, -0 removed
     Triggers:   +2 new, ~1 modified
     LLD Rules:  no changes
     Macros:     ~1 modified ({$CPU.UTIL.CRIT}: 90 → 95)
     Dashboards: +1 new
   ```

   If no changes detected, inform user the template is already up to date and stop.

6. **Ask user to confirm upgrade**:
   - Show the full change summary
   - Ask about delete rules: "Delete items/triggers that are in your Zabbix but NOT in the official template? (default: no — keeps your customizations)"
   - Warn if deleteMissing=true: "This will remove any custom items/triggers you added to this template!"

7. **Backup current template first**: Use `mcp__zabbix__configuration_export` to export the current template as YAML. Save it to `backups/<template_name>_<date>.yaml` in the current repo so the user has a rollback point.

8. **Import the upgrade**: Use `mcp__zabbix__configuration_import` with:
   - `format`: "yaml"
   - `source`: the fetched content from git
   - `rules`:
     ```json
     {
       "templates": {"createMissing": true, "updateExisting": true},
       "items": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "triggers": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "discoveryRules": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "graphs": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "httptests": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "templateLinkage": {"createMissing": true, "deleteMissing": false},
       "valueMaps": {"createMissing": true, "updateExisting": true, "deleteMissing": false},
       "templateDashboards": {"createMissing": true, "updateExisting": true, "deleteMissing": false}
     }
     ```
   - Override deleteMissing where user explicitly agreed

9. **Handle dependent templates**: Some templates depend on others (e.g. "Linux by Zabbix agent" links "ICMP Ping"). If import fails due to missing linked template:
   - Identify the missing template from the error
   - Offer to fetch and import it first from the same git branch
   - Retry the original import after dependencies are resolved

10. **Verify and report**:
    ```
    Template upgrade complete:
      Template:     Linux by Zabbix agent active
      Source:       git.zabbix.com release/7.0
      Backup:       backups/linux_by_zabbix_agent_active_2026-03-31.yaml
      Changes:      5 items added, 3 items updated, 2 triggers added, 1 trigger updated
      Hosts using:  12 hosts will receive the updated monitoring
    ```

    Use `mcp__zabbix__host_get` with `templateids` to count how many hosts are affected by the upgrade.

## Bulk mode

If user says "upgrade all templates" or provides multiple names:

1. List all templates in Zabbix using `mcp__zabbix__template_get`
2. For each, try to find the matching file in the official git repo
3. Run importcompare for each to identify which ones have updates available
4. Present a summary table:

   | Template | Status | Changes |
   |----------|--------|---------|
   | Linux by Zabbix agent | Update available | +5 items, ~3 triggers |
   | Apache by HTTP | Up to date | — |
   | MySQL by Zabbix agent | Update available | +2 items |
   | Custom template XYZ | Not in official repo | — |

5. Let user select which to upgrade, then process them one by one with backup for each
