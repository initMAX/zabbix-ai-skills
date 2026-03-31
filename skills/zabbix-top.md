---
name: zabbix-top
description: Show top N hosts by CPU, memory, disk, or network usage
args: metric
user_invocable: true
---

# Zabbix Top — Resource Usage Leaderboard

Show which hosts are consuming the most resources right now.

**Metric**: {{metric}} (cpu / memory / disk / network / iops — default: all)

## Steps

1. **Determine scope**: Ask user if they want to filter by host group, or check all monitored hosts.

2. **Fetch hosts**: Use `mcp__zabbix__host_get` with `filter: {"status": "0"}` and relevant group filter. Get hostids.

3. **Fetch latest values** for each metric category. Use `mcp__zabbix__item_get` with `hostids`, `webitems: true`, and search by key:

   - **CPU**: key `system.cpu.util` or `system.cpu.load`
   - **Memory**: key `vm.memory.utilization` or `vm.memory.size[pused]`
   - **Disk**: key `vfs.fs.size[/,pused]` (root filesystem % used)
   - **Network**: key `net.if.in` / `net.if.out` (sum or primary interface)
   - **IOPS**: key `vfs.dev.read.rate` / `vfs.dev.write.rate`

   Include `lastvalue`, `lastclock` in output.

4. **Sort and rank**: For each metric, sort hosts by `lastvalue` descending, take top 10.

5. **Present results**:

   ### Top 10 — CPU Usage
   | # | Host | CPU % | Last Updated |
   |---|------|-------|-------------|
   | 1 | db-prod-01 | 94.2% | 30s ago |
   | 2 | app-web-03 | 87.1% | 15s ago |
   | ... | | | |

   ### Top 10 — Memory Usage
   | # | Host | Memory % | Last Updated |
   |---|------|----------|-------------|

   ### Top 10 — Disk Usage
   | # | Host | Disk % (/) | Last Updated |
   |---|------|-----------|-------------|

   (repeat for each requested metric)

6. **Flag critical**: Mark hosts in red/bold where values exceed typical thresholds:
   - CPU > 90%
   - Memory > 90%
   - Disk > 85%

7. **Trends**: For the top 3 hosts per metric, use `mcp__zabbix__trend_get` to show if usage is trending up over the last 7 days — potential capacity problem?
