---
name: zabbix-changelog
description: Show recent configuration changes from the audit log — who changed what, when, and why
args: hours
user_invocable: true
---

# Zabbix Configuration Changelog

Show what changed in Zabbix configuration recently, based on the audit log.

**Hours**: {{hours}} (optional — how many hours back to look, default: 24)

## Steps

1. **Fetch audit log**: Use `mcp__zabbix__auditlog_get` with:
   - `time_from`: now minus `{{hours}}` hours (default 24h) as unix timestamp
   - `sortfield: "clock"`, `sortorder: "DESC"`
   - `limit`: 500

2. **Enrich with user names**: Use `mcp__zabbix__user_get` with the unique `userids` from the audit log to map user IDs to readable names.

3. **Categorize changes** by resource type and action:
   - **Hosts**: added, modified, deleted, enabled, disabled
   - **Templates**: linked, unlinked, imported, modified
   - **Triggers**: created, updated, thresholds changed, enabled/disabled
   - **Items**: created, updated, deleted
   - **Actions**: created, updated, enabled/disabled
   - **Users**: created, modified, permissions changed
   - **Maintenance**: created, deleted
   - **Media types**: created, modified
   - **Macros**: created, updated, deleted
   - **Other**: any remaining changes

4. **Present changelog**:

   ```
   Zabbix Configuration Changelog — Last 24 hours
   ═══════════════════════════════════════════════════

   23 changes by 3 users

   HOSTS (5 changes):
   ──────────────────────────────────────────────────
   16:45  admin     ADD     web-prod-04 — added to group "Web Servers"
   14:20  jsmith    UPDATE  db-replica-02 — linked template "MySQL by Zabbix agent 2"
   10:15  admin     UPDATE  app-03 — changed interface IP 10.0.1.5 → 10.0.2.5
   09:00  deploy    DISABLE mail-old-01
   08:30  deploy    DELETE  test-host-tmp

   TEMPLATES (3 changes):
   ──────────────────────────────────────────────────
   15:30  admin     IMPORT  "Linux by Zabbix agent active" — updated from git
   15:28  admin     IMPORT  "ICMP Ping" — updated from git
   11:00  jsmith    UPDATE  "Custom App Template" — added 2 items

   TRIGGERS (2 changes):
   ──────────────────────────────────────────────────
   14:22  jsmith    UPDATE  "High CPU" on web-01 — threshold 80% → 90%
   11:05  jsmith    ADD     "Slow response" on Custom App Template

   MAINTENANCE (1 change):
   ──────────────────────────────────────────────────
   09:00  deploy    ADD     "Deploy window" — web-prod-01..03, 2h

   USERS (1 change):
   ──────────────────────────────────────────────────
   08:00  admin     ADD     user "monitoring-readonly" (role: User)

   Summary by user:
   | User | Changes | Adds | Updates | Deletes |
   |------|---------|------|---------|---------|
   | admin | 8 | 3 | 4 | 1 |
   | jsmith | 5 | 1 | 4 | 0 |
   | deploy | 3 | 1 | 0 | 2 |
   ```

5. **Highlight risky changes**: Flag potentially impactful changes:
   - Template unlinks (hosts lose monitoring)
   - Trigger disables on high-severity triggers
   - User permission escalations
   - Mass updates affecting many hosts
   - Macro changes (may affect thresholds across templates)
