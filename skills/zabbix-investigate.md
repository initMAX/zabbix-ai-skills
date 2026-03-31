---
name: zabbix-investigate
description: Investigate a specific host - problems, recent events, item history, diagnosis
args: host
user_invocable: true
---

# Investigate Zabbix Host

Deep-dive investigation of a specific host to understand its current state and issues.

**Target host**: {{host}}

## Steps

1. **Find the host**: Use `mcp__zabbix__host_get` with `search: {"host": "{{host}}"}` or `search: {"name": "{{host}}"}` with `searchWildcardsEnabled: true`. Include `selectInterfaces`, `selectGroups`, `selectParentTemplates`, and `selectTags`.

2. **Current problems**: Use `mcp__zabbix__problem_get` with `hostids` filter to get all active problems for this host.

3. **Recent events**: Use `mcp__zabbix__event_get` with `hostids`, `sortfield: "clock"`, `sortorder: "DESC"`, `limit: 20` to see recent event history.

4. **Triggers**: Use `mcp__zabbix__trigger_get` with `hostids` and `only_true: true` to see currently firing triggers. Also fetch recently changed triggers with `lastChangeSince`.

5. **Key metrics**: Use `mcp__zabbix__item_get` with `hostids` to get items, focusing on key items (cpu, memory, disk, network). Then use `mcp__zabbix__history_get` for recent values of problematic items.

6. Present findings:

   - **Host Info**: name, IP, groups, templates, tags
   - **Current Problems**: table with severity, problem name, duration
   - **Recent Events**: timeline of last 20 events
   - **Key Metrics**: current values of important items
   - **Diagnosis**: based on all gathered data, suggest what might be wrong and what to check next
