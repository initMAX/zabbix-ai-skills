---
name: zabbix-postmortem
description: Generate incident postmortem report from a resolved problem — timeline, impact, root cause analysis
args: problem
user_invocable: true
---

# Incident Postmortem Report

Generate a structured postmortem report from a resolved (or active) Zabbix problem.

**Problem**: {{problem}} (optional — problem ID, trigger name, or host name to search)

## Steps

1. **Find the incident**:
   - If a problem ID is given, use `mcp__zabbix__problem_get` with `eventids`
   - If a trigger/host name is given, use `mcp__zabbix__problem_get` with `search` or `mcp__zabbix__event_get`
   - If nothing specified, use `mcp__zabbix__problem_get` with `recent: true`, `sortfield: "eventid"`, `sortorder: "DESC"` and let the user pick
   - Include `selectAcknowledges: "extend"`, `selectTags: "extend"`, `selectSuppressionData: "extend"`

2. **Build event timeline**: Use `mcp__zabbix__event_get` with:
   - `objectids`: the trigger ID from the problem
   - `time_from`: problem start time minus 1 hour (for context)
   - `time_till`: problem end time plus 1 hour (or now if still active)
   - `sortfield: "clock"`, `sortorder: "ASC"`
   - `selectAcknowledges: "extend"` to see when someone acknowledged/commented

3. **Get affected host details**: Use `mcp__zabbix__host_get` with the host ID from the problem:
   - `selectGroups: "extend"` — which groups/services are affected
   - `selectParentTemplates: "extend"` — what monitoring is in place

4. **Collect related problems**: Use `mcp__zabbix__problem_get` to find other problems on the same host or related hosts during the incident window. This helps identify cascading failures.

5. **Get metric context**: Use `mcp__zabbix__history_get` for key items on the affected host around the incident time:
   - CPU, memory, disk, network metrics
   - Application-specific metrics (if identifiable from templates)
   - Show values before, during, and after the incident

6. **Analyze acknowledgements and actions**: From the event acknowledges, extract:
   - When the incident was first noticed
   - Who acknowledged it
   - What actions were taken (comments, severity changes, manual closes)
   - Whether maintenance was set

7. **Generate postmortem report**:

   ```
   INCIDENT POSTMORTEM
   ═══════════════════════════════════════════════════

   Incident:     High CPU utilization on db-prod-01
   Severity:     High
   Status:       Resolved
   Duration:     2h 34m (2026-04-01 02:15 — 04:49 UTC)

   TIMELINE:
   ──────────────────────────────────────────────────
   02:15  PROBLEM   CPU utilization exceeded 90% (actual: 94%)
   02:18  ALERT     Notification sent to on-call (J. Smith)
   02:23  ACK       J. Smith acknowledged
   02:25  COMMENT   "Investigating — looks like runaway query"
   02:31  RELATED   MySQL slow queries spike on db-prod-01
   02:45  COMMENT   "Killed long-running ALTER TABLE, CPU dropping"
   04:49  RESOLVED  CPU utilization back to normal (23%)

   IMPACT:
   ──────────────────────────────────────────────────
   - Affected host:  db-prod-01 (group: Databases, Production)
   - Cascading:      2 related problems (MySQL slow queries, replication lag)
   - Duration:       2h 34m
   - Users affected: application response time degraded during incident

   METRICS DURING INCIDENT:
   ──────────────────────────────────────────────────
   - CPU peak:       97% (baseline: 25%)
   - Memory:         stable at 68%
   - Disk I/O:       4x normal (baseline: 50 IOPS, peak: 210 IOPS)

   ROOT CAUSE:
   ──────────────────────────────────────────────────
   Based on the timeline and metrics, the incident was caused by
   a long-running ALTER TABLE query that consumed excessive CPU
   and disk I/O resources.

   RESPONSE ANALYSIS:
   ──────────────────────────────────────────────────
   - Time to detect:      0m (automated)
   - Time to acknowledge:  8m
   - Time to mitigate:    30m
   - Time to resolve:     2h 34m
   - MTTR:                2h 34m
   ```
