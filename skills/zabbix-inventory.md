---
name: zabbix-inventory
description: Generate infrastructure inventory report — hosts, OS versions, agent versions, hardware by group
args: scope
user_invocable: true
---

# Infrastructure Inventory Report

Generate a comprehensive inventory report of your monitored infrastructure.

**Scope**: {{scope}} (optional — host group, "all", or specific category like "os", "agents", "hardware")

## Steps

1. **Get all hosts**: Use `mcp__zabbix__host_get` with:
   - `selectGroups: "extend"`
   - `selectInterfaces: "extend"`
   - `selectParentTemplates: "extend"`
   - `selectInventory: "extend"`
   - `groupids` if a specific group is requested
   - `output: "extend"`

2. **Collect agent versions**: Use `mcp__zabbix__item_get` with:
   - `search: {"key_": "agent.version"}` to find Zabbix agent version items
   - For each found item, use `mcp__zabbix__history_get` with `limit: 1`, `sortfield: "clock"`, `sortorder: "DESC"` to get the latest value

3. **Collect OS information**: Use `mcp__zabbix__item_get` with:
   - `search: {"key_": "system.uname"}` or `search: {"key_": "system.sw.os"}`
   - Get latest values from history

4. **Aggregate and analyze**:
   - Count hosts per group
   - Count hosts per OS type/version
   - Count hosts per agent version
   - Count hosts per interface type (agent, SNMP, IPMI, JMX)
   - Count hosts per template
   - Identify hosts missing inventory data

5. **Present inventory report**:

   ```
   Infrastructure Inventory Report — 2026-04-01
   ═══════════════════════════════════════════════════

   Total: 156 hosts across 12 groups

   BY GROUP:
   | Group | Hosts | Enabled | Disabled |
   |-------|-------|---------|----------|
   | Linux servers | 89 | 87 | 2 |
   | Web Servers | 24 | 24 | 0 |
   | Databases | 18 | 18 | 0 |
   | Network devices | 25 | 23 | 2 |

   BY OS:
   | Operating System | Count | % |
   |------------------|-------|---|
   | Ubuntu 24.04 LTS | 52 | 33% |
   | Ubuntu 22.04 LTS | 31 | 20% |
   | Rocky Linux 9 | 24 | 15% |
   | Windows Server 2022 | 12 | 8% |
   | Unknown/No data | 8 | 5% |

   BY AGENT VERSION:
   | Version | Count | Status |
   |---------|-------|--------|
   | 7.0.4 | 98 | current |
   | 7.0.2 | 23 | outdated |
   | 6.4.12 | 15 | outdated |
   | SNMP only | 20 | — |

   BY INTERFACE TYPE:
   | Type | Count |
   |------|-------|
   | Zabbix agent | 120 |
   | SNMP | 25 |
   | IPMI | 8 |
   | JMX | 3 |

   MISSING INVENTORY:
   8 hosts have no inventory data populated:
   - test-host-01, dev-vm-03, ...
   ```

6. **Export option**: Offer to present as a condensed summary or full host-by-host listing.
