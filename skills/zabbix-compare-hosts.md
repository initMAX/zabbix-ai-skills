---
name: zabbix-compare-hosts
description: Compare monitoring configuration of two hosts - templates, items, triggers, macros
args: hosts
user_invocable: true
---

# Compare Two Zabbix Hosts

Show differences in monitoring configuration between two hosts.

**Hosts**: {{hosts}} (two host names separated by space or comma)

## Steps

1. **Resolve both hosts**: Use `mcp__zabbix__host_get` with `search` for each host. Include:
   - `selectParentTemplates: ["name", "templateid"]`
   - `selectGroups: ["name"]`
   - `selectInterfaces: "extend"`
   - `selectMacros: "extend"`
   - `selectTags: "extend"`

   If either host is not found, show suggestions.

2. **Compare templates**:
   - Templates only on Host A
   - Templates only on Host B
   - Templates on both

3. **Compare items**: Use `mcp__zabbix__item_get` for each host with `output: ["name", "key_", "type", "delay", "status"]`.
   - Items only on Host A (by key_)
   - Items only on Host B
   - Items on both but with different settings (delay, type, status)

4. **Compare triggers**: Use `mcp__zabbix__trigger_get` for each host with `output: ["description", "expression", "priority", "status"]`.
   - Triggers only on Host A
   - Triggers only on Host B
   - Triggers on both but with different severity or expression

5. **Compare macros**:
   - Host macros only on A
   - Host macros only on B
   - Same macro name but different value

6. **Compare tags, groups, interfaces**.

7. **Present results**:

   ```
   Comparing: web-prod-01 vs web-prod-02
   ```

   | Category | Only Host A | Only Host B | Different | Same |
   |----------|------------|------------|-----------|------|
   | Templates | 1 | 0 | — | 5 |
   | Items | 3 | 0 | 2 | 45 |
   | Triggers | 1 | 0 | 1 | 14 |
   | Macros | 0 | 1 | 1 | 3 |
   | Tags | 0 | 0 | 0 | 4 |

   Then list specifics for each difference found.

8. **Suggest actions**: "To make Host B match Host A, you would need to: link template X, add macro Y, ..."
