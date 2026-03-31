---
name: zabbix-why-alerting
description: Explain why a trigger is firing - expression analysis, current values, history, threshold
args: trigger
user_invocable: true
---

# Why Is This Trigger Alerting?

Investigate and explain why a specific trigger is in PROBLEM state.

**Trigger**: {{trigger}} (trigger name, host:trigger, or trigger ID)

## Steps

1. **Find the trigger**: Use `mcp__zabbix__trigger_get` with:
   - `search: {"description": "{{trigger}}"}` and `searchWildcardsEnabled: true`
   - `only_true: true` (only PROBLEM state)
   - `selectHosts: ["name"]`
   - `selectItems: ["name", "key_", "lastvalue", "units", "value_type"]`
   - `selectFunctions: "extend"`
   - `selectTags: "extend"`
   - `expandExpression: true`
   - `expandDescription: true`
   - `output: "extend"`

   If multiple matches, list them and ask user to pick.

2. **Parse the expression**: Break down the trigger expression into human-readable parts:
   ```
   Expression: avg(/web-01/system.cpu.util,5m)>90

   Translation: "Average CPU utilization on web-01 over the last 5 minutes is greater than 90%"
   ```

3. **Current item values**: For each item referenced in the expression, use `mcp__zabbix__item_get` to show:
   - Current value (lastvalue)
   - When it was last updated (lastclock)
   - Item type, interval

4. **History around the problem**: Use `mcp__zabbix__history_get` for each referenced item:
   - Get values from 30 minutes before the trigger fired until now
   - Show the trend: was it a sudden spike or gradual increase?

   ```
   CPU history (system.cpu.util on web-01):
     14:00  45.2%
     14:05  52.1%
     14:10  68.4%  ← starting to climb
     14:15  82.7%
     14:20  91.3%  ← crossed 90% threshold
     14:25  94.8%  (current)
   ```

5. **Trigger event history**: Use `mcp__zabbix__event_get` for this trigger to show:
   - When it last changed state (OK → PROBLEM)
   - How many times it flapped recently
   - Previous problem durations
   - Any acknowledgements or messages

6. **Dependencies**: Use `mcp__zabbix__trigger_get` with `selectDependencies: "extend"` to check if this trigger depends on or is depended upon by other triggers.

7. **Related problems**: Check if the same host has other active problems that might be related (e.g., high CPU + high memory = possible resource exhaustion).

8. **Present diagnosis**:

   ```
   TRIGGER: High CPU utilization on web-01
   STATUS:  PROBLEM since 2026-03-31 14:20 (35 minutes)

   WHY: Average CPU utilization (94.8%) exceeds threshold (90%)

   EXPRESSION: avg(/web-01/system.cpu.util,5m) > 90
   CURRENT:    avg = 94.8% > 90% → TRUE (PROBLEM)

   HISTORY: CPU started climbing at 14:10, crossed threshold at 14:20
   PATTERN: This trigger fired 3 times in the last 7 days

   RELATED PROBLEMS ON web-01:
     - High memory utilization (88.2%)
     - High number of processes (342)

   POSSIBLE CAUSE: Resource exhaustion — both CPU and memory are high.
   Check running processes on the host.
   ```

9. **Suggest resolution**: Based on the analysis, suggest what to check or do.
