---
name: zabbix-anomaly
description: Detect anomalies — items with unusual values compared to their historical baseline
args: target
user_invocable: true
---

# Anomaly Detection

Find items with values that deviate significantly from their historical baseline.

**Target**: {{target}} (optional — host, host group, or "all critical")

## Steps

1. **Identify targets**: If `{{target}}` is specified, use `mcp__zabbix__host_get` with `search`. If not specified, focus on hosts that currently have active problems using `mcp__zabbix__problem_get`.

2. **Collect numeric items**: Use `mcp__zabbix__item_get` with `hostids` and filter for:
   - `value_type`: 0 (float) or 3 (unsigned)
   - `state`: 0 (normal)
   - `status`: 0 (enabled)
   - Focus on key metrics: CPU, memory, disk I/O, network traffic, response times, queue lengths

3. **Get baseline from trends**: For each item, use `mcp__zabbix__trend_get` to fetch the last 7 days of hourly data:
   - Calculate the **mean** and **standard deviation** from the trend data
   - Use `value_avg` for the mean, and `value_min`/`value_max` to estimate spread

4. **Get current values**: Use `mcp__zabbix__history_get` with `time_from` set to 1 hour ago, `sortfield: "clock"`, `sortorder: "DESC"`, `limit: 1` to get the latest value for each item.

5. **Detect anomalies**: Compare current value to baseline:
   - **Critical anomaly**: current value > mean + 3 standard deviations
   - **Warning anomaly**: current value > mean + 2 standard deviations
   - Also flag values significantly **below** baseline (e.g. throughput drop, response rate drop)

6. **Present anomaly report**:

   ```
   Anomaly Detection Report — 2026-04-01 14:30

   Found 5 anomalies across 42 hosts

   CRITICAL ANOMALIES:
   | Host | Item | Current | Baseline (7d avg) | Deviation |
   |------|------|---------|--------------------|-----------|
   | db-prod-01 | MySQL queries/s | 4,521 | 1,200 ± 300 | +11.1σ |
   | web-02 | Response time | 2.8s | 0.3s ± 0.1s | +25.0σ |

   WARNING ANOMALIES:
   | Host | Item | Current | Baseline (7d avg) | Deviation |
   |------|------|---------|--------------------|-----------|
   | app-03 | CPU utilization | 78% | 35% ± 12% | +3.6σ |

   UNUSUAL DROPS:
   | Host | Item | Current | Baseline (7d avg) | Deviation |
   |------|------|---------|--------------------|-----------|
   | web-01 | Requests/s | 12 | 850 ± 200 | -4.2σ |
   ```

7. **Correlate with problems**: Use `mcp__zabbix__problem_get` to check if any anomalous hosts also have active problems. Highlight connections.
