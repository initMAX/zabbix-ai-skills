---
name: zabbix-trigger-tuning
description: Analyze trigger thresholds — find noisy, silent, and misconfigured triggers with tuning suggestions
args: target
user_invocable: true
---

# Trigger Tuning Analysis

Find triggers that fire too often (noisy), never fire (too loose), or have suboptimal thresholds.

**Target**: {{target}} (optional — host, host group, template, or "all")

## Steps

1. **Identify scope**:
   - If `{{target}}` is a host/group: use `mcp__zabbix__host_get` or `mcp__zabbix__hostgroup_get`
   - If `{{target}}` is a template: use `mcp__zabbix__template_get`
   - If not specified, analyze all enabled triggers

2. **Get all triggers**: Use `mcp__zabbix__trigger_get` with:
   - `hostids` or `templateids` or `groupids` based on scope
   - `selectHosts: "extend"` to identify which host each trigger belongs to
   - `output: "extend"` to get expression, description, priority, status
   - `filter: {"status": 0}` (enabled only)

3. **Analyze event history for each trigger**: Use `mcp__zabbix__event_get` with:
   - `objectids`: trigger ID
   - `time_from`: 30 days ago
   - `sortfield: "clock"`, `sortorder: "DESC"`
   - Count events per trigger

4. **Classify triggers**:

   - **Noisy** (> 10 events in 30 days): firing too often, likely needs threshold adjustment or hysteresis
   - **Flapping** (> 5 OK↔PROBLEM transitions in 24h): unstable, needs wider thresholds or time-based conditions
   - **Silent** (0 events in 90+ days, non-informational priority): threshold may be too high, or the item it monitors may no longer be relevant
   - **Healthy** (1–10 events in 30 days): reasonable firing rate

5. **Get current item values for noisy triggers**: Use `mcp__zabbix__item_get` to fetch the items referenced in noisy trigger expressions. Use `mcp__zabbix__history_get` to get recent values for context.

6. **Present tuning report**:

   ```
   Trigger Tuning Report — 30 days analysis

   NOISY TRIGGERS (firing too often):
   | Trigger | Host | Events/30d | Priority | Suggestion |
   |---------|------|------------|----------|------------|
   | High CPU utilization (>80%) | web-01 | 47 | Warning | Raise to 90% or add time condition avg(10m) |
   | Free disk < 20% | db-02 | 23 | High | Current: 18% free — raise to 15% |

   FLAPPING TRIGGERS:
   | Trigger | Host | Transitions/24h | Suggestion |
   |---------|------|-----------------|------------|
   | ICMP ping loss | net-gw-01 | 12 | Add count(#3,1) condition |

   SILENT TRIGGERS (never fired in 90 days):
   | Trigger | Host | Priority | Last event | Suggestion |
   |---------|------|----------|------------|------------|
   | CPU > 99% for 5m | web-03 | Disaster | never | Lower threshold or verify item works |

   Summary:
     Total triggers analyzed: 342
     Noisy: 8 (2.3%)
     Flapping: 3 (0.9%)
     Silent: 15 (4.4%)
     Healthy: 316 (92.4%)
   ```

7. **Offer to apply fixes**: For noisy triggers, offer to update the threshold using `mcp__zabbix__trigger_update`. Always ask for confirmation before modifying.
