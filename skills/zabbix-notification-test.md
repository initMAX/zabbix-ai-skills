---
name: zabbix-notification-test
description: Audit and test the notification pipeline — media types, actions, user media, delivery path
args: target
user_invocable: true
---

# Notification Pipeline Audit & Test

Verify that the notification chain is correctly configured — from trigger to media type to user delivery.

**Target**: {{target}} (optional — user name, action name, media type name, or "all")

## Steps

1. **Audit media types**: Use `mcp__zabbix__mediatype_get` with `output: "extend"`:
   - List all configured media types (Email, Slack, Webhook, SMS, etc.)
   - Check status (enabled/disabled)
   - For webhooks, note the URL and parameters

2. **Audit actions**: Use `mcp__zabbix__action_get` with:
   - `selectOperations: "extend"`, `selectRecoveryOperations: "extend"`, `selectUpdateOperations: "extend"`
   - `selectFilter: "extend"`
   - `filter: {"eventsource": 0}` (trigger actions)
   - Map which actions send to which media types and user groups

3. **Audit user media**: Use `mcp__zabbix__user_get` with:
   - `selectMedias: "extend"`, `selectUsrgrps: "extend"`
   - Check each user has at least one active media configured
   - Check media matches the media types used in actions

4. **Trace notification paths**: For each enabled action, trace the full path:
   ```
   Trigger fires → Action filter matches → Operation sends to → User group → Users → Media type → Delivery
   ```
   Identify broken paths where any link is missing or disabled.

5. **Present audit report**:

   ```
   Notification Pipeline Audit
   ═══════════════════════════════════════════════════

   MEDIA TYPES:
   | Name | Type | Status | Used by actions |
   |------|------|--------|-----------------|
   | Email | Email | Enabled | 5 actions |
   | Slack Ops | Webhook | Enabled | 3 actions |
   | PagerDuty | Webhook | Disabled | 1 action ⚠ |
   | SMS | SMS | Enabled | 1 action |

   ACTIONS (trigger-based):
   | Action | Status | Conditions | Sends to | Via |
   |--------|--------|------------|----------|-----|
   | Critical alerts | Enabled | severity >= High | On-Call Team | Slack, SMS |
   | All problems | Enabled | any severity | Monitoring Team | Email |
   | DB alerts | Enabled | group = Databases | DBA Team | Email, Slack |

   ISSUES FOUND:
   ⚠ Action "Critical alerts" uses PagerDuty but PagerDuty media type is DISABLED
   ⚠ User "jsmith" is in "On-Call Team" but has no Slack media configured
   ⚠ Action "Legacy notifications" is DISABLED — 0 active notification paths
   ⚠ 3 users have no media configured at all: test-user, old-admin, monitoring-ro

   NOTIFICATION COVERAGE:
   | Severity | Covered by actions | Media types |
   |----------|--------------------|-------------|
   | Disaster | Critical alerts, All problems | Slack, SMS, Email |
   | High | Critical alerts, All problems | Slack, SMS, Email |
   | Average | All problems | Email |
   | Warning | All problems | Email |
   | Information | — none — | ⚠ No coverage |
   ```

6. **Recommendations**: List specific fixes for each issue found.
