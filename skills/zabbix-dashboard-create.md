---
name: zabbix-dashboard-create
description: Create a Zabbix dashboard from natural language description
args: description
user_invocable: true
---

# Create Dashboard from Natural Language

Create a Zabbix dashboard based on a natural language description.

**Description**: {{description}} (optional — e.g. "dashboard for web servers with CPU, memory, and response times")

## Steps

1. **Understand the request**: If `{{description}}` is provided, parse the intent. If not, ask the user:
   - What should this dashboard show? (e.g. "overview of web servers", "database performance")
   - Which hosts or groups?
   - What metrics matter most?

2. **Resolve targets**: Based on the description:
   - Use `mcp__zabbix__hostgroup_get` to find matching groups
   - Use `mcp__zabbix__host_get` to find matching hosts
   - Use `mcp__zabbix__item_get` to discover available metrics on the target hosts

3. **Design dashboard layout**: Based on available items and the user's intent, plan widgets:
   - **Problem widgets**: show active problems for the scope
   - **Graph widgets**: CPU, memory, disk, network trends (classic or SVG)
   - **Data overview**: table of current values across hosts
   - **Host availability**: agent status map
   - Organize into logical pages if many widgets are needed

4. **Create the dashboard**: Use `mcp__zabbix__dashboard_create` with:
   - `name`: descriptive name based on the request
   - `display_period`: 60 (seconds)
   - `auto_start`: 1
   - `pages`: array of page objects with widgets

   Each widget needs:
   - `type`: "problems", "svggraph", "gauge", "item", "hostavail", "dataover", etc.
   - `name`: descriptive widget title
   - `x`, `y`, `width`, `height`: position and size on the grid (24-column, row-based)
   - `fields`: widget-specific configuration (hostgroup IDs, item patterns, graph settings)

5. **Verify**: Use `mcp__zabbix__dashboard_get` to confirm the dashboard was created. Report:

   ```
   Dashboard created: "Web Servers Overview"

   Page 1:
   ┌──────────────────────┬──────────────────────┐
   │ Active Problems      │ Host Availability    │
   │ (problems widget)    │ (hostavail widget)   │
   ├──────────────────────┴──────────────────────┤
   │ CPU Utilization — all web servers            │
   │ (svggraph widget, 24h)                       │
   ├─────────────────────────────────────────────┤
   │ Memory Usage — all web servers               │
   │ (svggraph widget, 24h)                       │
   ├──────────────────────┬──────────────────────┤
   │ Disk Usage Overview  │ Network Traffic      │
   │ (dataover widget)    │ (svggraph widget)    │
   └──────────────────────┴──────────────────────┘

   Widgets: 6 | Hosts: 8 | Group: Web Servers
   ```
