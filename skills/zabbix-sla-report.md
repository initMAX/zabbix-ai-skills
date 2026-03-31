---
name: zabbix-sla-report
description: Generate SLA/availability report for hosts or services over a time period
args: target
user_invocable: true
---

# Zabbix SLA / Availability Report

Generate an availability and SLA compliance report for hosts or host groups.

**Target**: {{target}} (host name, host group, or "all")

## Steps

1. **Resolve target**:
   - If host name: use `mcp__zabbix__host_get` with `search` to find it
   - If host group: use `mcp__zabbix__hostgroup_get` with `search`, then get all hosts in group
   - If "all" or not specified: ask user to pick a host group

2. **Ask for time period**:
   - Last 24 hours / 7 days / 30 days / custom range
   - Convert to `time_from` and `time_till` unix timestamps

3. **Gather availability data**: For each host, use `mcp__zabbix__event_get` with:
   - `hostids`: target host(s)
   - `source: 0` (triggers)
   - `object: 0` (triggers)
   - `value: 1` (PROBLEM events)
   - `time_from` / `time_till` for the period
   - `selectAcknowledges: "extend"`
   - `sortfield: "clock"`

   Also fetch recovery events to calculate problem duration.

4. **Calculate per host**:
   - **Total downtime**: sum of all problem durations (from problem event to recovery event)
   - **Number of incidents**: count of problem events
   - **MTBF** (Mean Time Between Failures): total_uptime / number_of_incidents
   - **MTTR** (Mean Time To Repair): total_downtime / number_of_incidents
   - **Availability %**: ((total_period - total_downtime) / total_period) * 100
   - **Longest outage**: max single problem duration

5. **SLA compliance**: Compare against common SLA targets:
   - 99.9% (8h 45m downtime/year, ~43m/month)
   - 99.95% (4h 22m/year, ~21m/month)
   - 99.99% (52m/year, ~4m/month)

6. **Present report**:

   ```
   SLA Report: Host Group "Production Servers"
   Period: 2026-03-01 — 2026-03-31 (30 days)
   ```

   | Host | Availability | Downtime | Incidents | MTBF | MTTR | Longest Outage |
   |------|-------------|----------|-----------|------|------|----------------|
   | web01 | 99.97% | 12m | 2 | 15d | 6m | 8m |
   | web02 | 99.84% | 1h 8m | 5 | 6d | 13m | 45m |
   | db01 | 100% | 0 | 0 | — | — | — |

   **Group Summary**:
   - Average availability: 99.94%
   - SLA 99.9%: PASS
   - SLA 99.95%: FAIL (web02)
   - Total incidents: 7
   - Most affected host: web02

7. **Top incidents**: List the 5 longest problems with details (host, trigger, duration, acknowledged by whom).
