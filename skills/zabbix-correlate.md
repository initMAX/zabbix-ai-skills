---
name: zabbix-correlate
description: Find correlations between problems across hosts — discover cascading failures and common root causes
args: timerange
user_invocable: true
---

# Problem Correlation Analysis

Find patterns and correlations between problems across hosts to identify cascading failures and common root causes.

**Time range**: {{timerange}} (optional — e.g. "last 24h", "last 7 days", default: last 24 hours)

## Steps

1. **Collect recent problems**: Use `mcp__zabbix__problem_get` with:
   - `time_from`: start of the time range
   - `sortfield: "eventid"`, `sortorder: "ASC"`
   - `selectAcknowledges: "extend"`, `selectTags: "extend"`
   - Include both active and recently resolved problems (`recent: true`)

2. **Group problems by time window**: Identify clusters of problems that occurred within a short window (e.g. 5 minutes of each other). These are likely related.

3. **For each cluster, get host details**: Use `mcp__zabbix__host_get` with `hostids` from the clustered problems:
   - `selectGroups: "extend"` — are affected hosts in the same group?
   - `selectParentTemplates: "extend"` — do they share templates?
   - `selectInterfaces: "extend"` — are they on the same network segment?

4. **Identify correlation patterns**:
   - **Time-based**: Problems that consistently appear together within minutes
   - **Group-based**: Multiple hosts in the same group affected simultaneously
   - **Template-based**: Same trigger firing across hosts with the same template
   - **Network-based**: Hosts on the same subnet/interface type affected together
   - **Cascading**: Problem A on host X always precedes problem B on host Y

5. **Find root cause candidates**: For each correlated cluster:
   - Identify the earliest problem in the cluster (likely root cause)
   - Check if there's a network device or shared dependency that triggered first
   - Use `mcp__zabbix__event_get` to get precise timing

6. **Present correlation report**:

   ```
   Problem Correlation Report — Last 24 hours
   ═══════════════════════════════════════════════════

   Found 3 correlated clusters among 28 total problems

   CLUSTER 1 — Network event cascade (14:22–14:25)
   Root cause: ICMP ping loss on core-sw-01
   ──────────────────────────────────────────────────
   14:22  core-sw-01    ICMP packet loss > 5%          ← ROOT CAUSE
   14:23  web-01        Zabbix agent unreachable
   14:23  web-02        Zabbix agent unreachable
   14:23  app-01        Zabbix agent unreachable
   14:24  db-01         MySQL replication lag > 30s
   14:25  lb-01         HTTP response time > 5s

   Affected: 6 hosts | Groups: Web Servers, Databases
   Pattern: all hosts behind core-sw-01

   CLUSTER 2 — Disk pressure on DB group (09:10–09:15)
   Root cause: Shared NFS storage latency
   ──────────────────────────────────────────────────
   09:10  nfs-01        Disk I/O wait > 20%            ← ROOT CAUSE
   09:12  db-prod-01    MySQL slow queries
   09:14  db-prod-02    MySQL slow queries

   Affected: 3 hosts | Groups: Storage, Databases
   Pattern: shared storage dependency

   UNCORRELATED PROBLEMS (no pattern found):
   | Time | Host | Problem |
   |------|------|---------|
   | 08:45 | web-05 | High CPU utilization |
   | 16:30 | mail-01 | SMTP service down |

   RECURRING PATTERNS (last 7 days):
   - core-sw-01 ICMP loss → agent unreachable cascade: happened 3 times
   - NFS latency → MySQL slow queries: happened 5 times
   ```

7. **Recommendations**: Based on patterns:
   - Suggest Zabbix event correlation rules for recurring cascades
   - Suggest dependency configuration to suppress downstream alerts
   - Identify infrastructure single points of failure
