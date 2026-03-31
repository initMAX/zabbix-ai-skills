---
name: zabbix-oncall-report
description: Generate shift handover report - what happened, what is open, what needs attention
args: hours
user_invocable: true
---

# Zabbix On-Call / Shift Handover Report

Generate a report summarizing monitoring activity for shift handover.

**Period**: last {{hours}} hours (default: 8 if not specified)

## Steps

1. **Current open problems**: Use `mcp__zabbix__problem_get` with `recent: true`, `selectTags: "extend"`. Group by severity.

2. **Problems that occurred in the period**: Use `mcp__zabbix__event_get` with `time_from` set to (now - {{hours}} hours as unix timestamp), `source: 0` (triggers), `sortfield: "clock"`, `sortorder: "DESC"`. Include both problem and recovery events to show what opened and what was resolved.

3. **Acknowledged events**: Filter events that were acknowledged during the period. Show who acknowledged and any messages.

4. **Resolved problems**: Show problems that were opened AND resolved within the period — these are "handled" during the shift.

5. **Escalated/Unresolved**: Problems that were opened during the shift but remain unresolved — these need handover attention.

6. Present the report:

   ## Shift Report (last {{hours}}h)

   ### Currently Open (needs attention)
   Table of open problems sorted by severity and duration.

   ### Opened & Resolved This Shift
   Table of problems that came and went — for awareness.

   ### New Since Last Shift (unresolved)
   Problems opened during this period still requiring action.

   ### Acknowledged
   What was acknowledged by whom, with any notes.

   ### Summary
   - Total events: X
   - Resolved: Y
   - Still open: Z
   - Hosts affected: N
