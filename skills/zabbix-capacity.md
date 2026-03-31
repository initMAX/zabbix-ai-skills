---
name: zabbix-capacity
description: Predict resource exhaustion from historical trends — disk, memory, CPU, inodes
args: target
user_invocable: true
---

# Capacity Planning & Resource Prediction

Analyze historical trends and predict when resources will run out.

**Target**: {{target}} (optional — host, host group, or "all")

## Steps

1. **Identify targets**: If `{{target}}` is specified, use `mcp__zabbix__host_get` with `search` to find the host(s). If a group is specified, use `mcp__zabbix__hostgroup_get` and then `mcp__zabbix__host_get` with `groupids`. If not specified, ask the user.

2. **Collect key resource items**: For each host, use `mcp__zabbix__item_get` with `hostids` and `search` to find items related to:
   - Disk space: keys like `vfs.fs.size[/,pused]`, `vfs.fs.size[/,free]`
   - Memory: keys like `vm.memory.utilization`, `vm.memory.size[available]`
   - CPU: keys like `system.cpu.util`
   - Inodes: keys like `vfs.fs.inode[/,pfree]`
   - Filter to items with `value_type` 0 (float) or 3 (unsigned) for numeric data

3. **Get trend data**: For each relevant item, use `mcp__zabbix__trend_get` with:
   - `itemids`: the item ID
   - `time_from`: 30 days ago (unix timestamp)
   - `time_till`: now
   - `limit`: 720 (hourly trends for 30 days)

4. **Calculate predictions**: For each resource:
   - Compute the average daily rate of change from the trend data
   - If the trend is increasing (for usage %) or decreasing (for free space), calculate days until exhaustion
   - Flag resources predicted to exhaust within 7, 14, 30 days

5. **Present capacity report**:

   ```
   Capacity Planning Report — 2026-04-01
   Based on 30-day trend analysis

   CRITICAL (< 7 days):
   | Host | Resource | Current | Rate | Predicted Full |
   |------|----------|---------|------|----------------|
   | db-prod-01 | /data (disk) | 89% | +0.8%/day | ~14 days (Apr 15) |

   WARNING (7–30 days):
   | Host | Resource | Current | Rate | Predicted Full |
   |------|----------|---------|------|----------------|
   | web-03 | Memory | 72% | +0.3%/day | ~93 days |

   OK (> 30 days or stable):
   | Host | Resource | Current | Trend |
   |------|----------|---------|-------|
   | web-01 | / (disk) | 45% | stable |
   ```

6. **Recommendations**: For critical/warning items, suggest actions:
   - Disk: identify large files, log rotation, archive old data
   - Memory: check for memory leaks, increase swap/RAM
   - CPU: review high-CPU processes, consider scaling
