---
name: zabbix-add-host
description: Interactive wizard to add a new host to Zabbix with groups, templates, and interfaces
user_invocable: true
---

# Add Host to Zabbix

Interactive wizard for adding a new host to Zabbix monitoring.

## Steps

1. **Gather info from user** using AskUserQuestion for each required field:
   - Hostname (technical name)
   - Visible name (optional, display name)
   - IP address or DNS name
   - Agent type: Zabbix agent (default), SNMP, IPMI, or JMX
   - Agent port (default 10050 for Zabbix agent, 161 for SNMP)

2. **Host groups**: Use `mcp__zabbix__hostgroup_get` to list available groups. Ask the user to pick one or more, or create a new group with `mcp__zabbix__hostgroup_create`.

3. **Templates**: Use `mcp__zabbix__template_get` with `output: ["name", "templateid"]` and `limit: 50`. Let user search/filter and pick templates to link. Suggest common ones based on the host type.

4. **Create the host**: Use `mcp__zabbix__host_create` with all gathered parameters:
   - `host`, `name`
   - `groups` array
   - `templates` array
   - `interfaces` array with the correct type, IP, DNS, port

5. **Verify**: Use `mcp__zabbix__host_get` to confirm the host was created. Check that the agent is reachable.

6. Present a summary of what was created.
