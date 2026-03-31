---
name: zabbix-status
description: Show summary of current Zabbix problems grouped by severity with recommended priority
user_invocable: true
---

# Zabbix Status Overview

Fetch all current problems from Zabbix and present a clear operational summary.

## Steps

1. Use `mcp__zabbix__problem_get` to retrieve all current problems with `recent: true` and `selectTags: "extend"`. Include `selectSuppressionData` to identify suppressed problems.

2. For each problem, use the host information to enrich the output.

3. Present results as a table grouped by severity (DISASTER > HIGH > AVERAGE > WARNING > INFO > NOT CLASSIFIED):

| Severity | Host | Problem | Duration | Tags |
|----------|------|---------|----------|------|

4. Add a **Summary** section:
   - Total problem count per severity
   - How many hosts are affected
   - Longest running problem

5. End with **Recommended Actions** — prioritize DISASTER and HIGH severity problems, suggest which to investigate first based on duration and impact.
