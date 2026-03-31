---
name: zabbix-tag-manager
description: Manage tags on hosts - add, remove, rename, list tags with bulk operations
args: action
user_invocable: true
---

# Zabbix Tag Manager

Bulk manage tags across hosts.

**Action**: {{action}} (add / remove / rename / list / audit)

## Action: list

1. Use `mcp__zabbix__host_get` with `selectTags: "extend"`, `filter: {"status": "0"}`.
2. Aggregate all unique tag names and values across all hosts.
3. Present:

   | Tag | Values | Host Count |
   |-----|--------|------------|
   | Environment | prod, staging, dev | 45 |
   | Team | infra, app, db | 38 |
   | Location | dc1, dc2 | 30 |

## Action: add

1. Ask user: which tag (name:value) and which hosts (by filter/group/pattern).
2. Find matching hosts with `mcp__zabbix__host_get`.
3. Filter out hosts that already have this exact tag.
4. Preview: show how many hosts will get the tag.
5. Confirm and use `mcp__zabbix__host_massadd` with `tags` parameter.

## Action: remove

1. Ask which tag to remove and from which hosts.
2. Find hosts that have this tag.
3. Preview affected hosts.
4. Confirm and use `mcp__zabbix__host_massremove` with `tags` parameter.

## Action: rename

1. Ask for old tag name/value and new tag name/value.
2. Find all hosts with the old tag using `mcp__zabbix__host_get` with `tags` filter.
3. For each host:
   - Get current tags
   - Replace the old tag with the new one
   - Use `mcp__zabbix__host_update` with the modified tags array
4. Preview before executing. Report results.

## Action: audit

1. Fetch all hosts with tags.
2. Check for:
   - Hosts with **no tags** at all — should they have some?
   - **Inconsistent tag values** (e.g., "Production" vs "production" vs "prod")
   - **Duplicate tags** on the same host
   - Tags used on **only 1 host** — typo?
   - Common tags missing on some hosts in a group (e.g., 9/10 hosts in "Web Servers" have tag "Team:web" but one doesn't)
3. Present findings with suggestions to normalize.
