# Changelog

## v2.0.2 - 2026-12-11

Packaging only; no skill changed.

### Changed

- **The display name is "Zabbix AI Skills by initMAX"**: the Claude plugin directory asks that a name with a product's brand in it says who makes the plugin.
- **The manifest for GitHub Copilot is `plugin.json` in the repository root**, in the Agent Plugins 1.0.0 form, in place of `.github/plugin/plugin.json`; the intake check of its catalog expects it there.
- **`PRIVACY.md`** says what the skills do with data (they are instructions; nothing is collected or sent by the plugin itself).

## v2.0.1 - 2026-12-11

Packaging only; no skill changed.

### Added

- **Manifests for GitHub Copilot and Codex** (`.github/plugin/plugin.json`, `.codex-plugin/plugin.json`) next to the one for Claude Code, so the plugin catalogs of those clients accept the repository. All three carry the same version.
- **`assets/icon.png`**, a 256 px icon for the catalogs.
- **Dependabot** for the pinned GitHub Actions; a licence and a security note inside `connect/`.

## v2.0 - 2026-12-11

The skills are rebuilt on the tools the Zabbix MCP Server gained since the first release, and 11 are new, each for something users asked about in the issues and discussions of the server. 46 skills in all.

### Upgrading

- **The licence is now Apache-2.0** (it was AGPL-3.0), with a NOTICE file. The skills can be used, changed and shipped inside other products; the name and logo of initMAX stay protected. The Zabbix MCP Server stays under AGPL-3.0.
- **Each skill is now a directory with a `SKILL.md`** (`skills/zabbix-status/SKILL.md`), the open Agent Skills format. A setup that pointed at `skills/*.md` files copies the directories instead; the plugin needs nothing.
- **The plugin offers skills, not only slash commands**: Claude Code also picks one on its own when a request fits. The slash names are the same.
- **Written against Zabbix MCP Server 1.48.** `/zabbix-incident-history` and chart links need 1.47; `/zabbix-report` needs PDF reporting installed on the server.
- **Four skills run only when typed** (`zabbix-cleanup`, `zabbix-offboard-host`, `zabbix-mass-update`, `zabbix-migrate`): they delete or change in bulk, so Claude Code does not start them on its own.
- **Tool names are plain** (`host_get`), so the skills no longer depend on the MCP server being registered under the name `zabbix`.

### Added

- **`/zabbix-incident-history`**: the problems of a past time range, resolved ones included, with durations, what recurs and what was closed by hand.
- **`/zabbix-graph`**: a Zabbix graph as a picture or as a link, with numbers as the fallback.
- **`/zabbix-report`**: a PDF report as a link, a file on the server or a mail, never pulled into the conversation.
- **`/zabbix-mcp-doctor`**: why a call is refused or a tool is missing (read-only token or server, scopes, allowed servers), and who fixes it where.
- **`/zabbix-multi-server`**: one row per Zabbix server behind the MCP server.
- **`/zabbix-upgrade-check`**: what the API can tell before a Zabbix upgrade, and what it cannot.
- **`/zabbix-ack`**: acknowledge, close, suppress, re-rate problems.
- **`/zabbix-add-check`**: an item and a trigger from a plain request.
- **`/zabbix-unsupported-items`**: unsupported items grouped by cause.
- **`/zabbix-offboard-host`**: take a host out of monitoring, disable before delete.
- **`/zabbix-db-query`**: writes a read-only SQL query for the Zabbix database; never runs it.
- **A second plugin, `zabbix-mcp-connect`**, in the same marketplace: it asks for the address and a token of the Zabbix MCP Server and connects it to Claude Code; the token goes into the secure storage of the system.
- **`tools/validate.py`** and `tools/tool-catalog.txt`: every tool a skill names is checked against the catalog of the server. `docs/AUTHORING.md` describes the format.

### Changed

- **All 35 existing skills are rewritten.** They call the tools that answer in one call (`infrastructure_summary_get`, `host_status_get`, `problem_active_get`, `problem_history_get`, `item_history_summary_get`, `item_threshold_search`, `capacity_forecast`, `anomaly_detect`) instead of chaining raw API calls, ask for field lists instead of `"extend"`, and pass relative times instead of computed timestamps. `/zabbix-status` went from four calls to two.
- **Every parameter was checked against the tool schemas of the server**, and release differences from Zabbix 5.0 to 8.0 are named where they change a call (proxy fields in 7.0, group split in 6.2, `username` in 5.4, methods removed in 8.0).
- **Skills that write** resolve names, show a preview, wait for a yes, write, and read back. `/zabbix-cleanup` deletes only after a yes per category.
- **`/zabbix-mass-update`, `/zabbix-tag-manager` and `/zabbix-move-proxy`** use `host_massadd` / `host_massremove` and per-host `host_update` for lists; `host.massupdate` is gone in Zabbix 8.0 and fails on lists alone before it.
- **Skills that export** (`/zabbix-export-template`, `/zabbix-template-to-git`, `/zabbix-backup`) notice an export cut at the response limit of the server and stop instead of saving half a file. `/zabbix-template-import-git` warns that an import with `updateExisting` replaces the macro list and empties secret values.
- **`/zabbix-anomaly`** compares the hosts of a group with each other, which is what `anomaly_detect` does; the old text promised a comparison with a host's own history.
- **`/zabbix-audit-security`** no longer requests secret fields at all.

### Fixed

- **Arguments reached no skill**: the `{{placeholder}}` form was not filled in by any client. A skill now takes its input from the invocation or the request.
- **`/zabbix-audit-security`** read "never logged in" from `attempt_clock`, which is the last failed attempt.
- **`/zabbix-backup`** exported actions through `configuration.export`, which has no such option; they are saved from `action_get`.
- **`/zabbix-cleanup`** listed linked templates as unused.

### Checked

- **Every skill was walked call by call against Zabbix 7.0** through Zabbix MCP Server 1.48 (about 1000 tool calls): each parameter, each field a skill reads and each stated fact about Zabbix was proven or deleted. That pass changed all but one skill. `zabbix-report` is checked against the source of the server only; the lab had no PDF reporting.
- **All 46 were then run by a model** against Zabbix 7.0, the writing ones with real writes and with a read-only token, and 22 against Zabbix 6.0 and 8.0. No run ended on a malformed call.
- **Loading** was checked in Claude Code, Codex 0.177 and Gemini CLI 0.73; GitHub Copilot is listed from its documentation.

## v1.0 - 2026-04-01

Initial release.

### Features

- **35 AI skills** covering monitoring, configuration, templates, auditing, analytics, and reporting
- **Monitoring & Operations** - status overview, health check, host investigation, top resources, no-data detection, alert explanation, on-call report, SLA report, anomaly detection, problem correlation, incident postmortem
- **Configuration & Management** - add host wizard, create user wizard, maintenance windows, mass update, tag management, proxy moves, host comparison, dashboard creation, cross-instance migration
- **Templates & Git** - template upgrade from official Zabbix repository, template export to git, template import from git, template file export
- **Audit & Maintenance** - configuration audit, security audit, cleanup, full backup to git, config diff, configuration changelog, trigger tuning analysis, capacity planning, infrastructure inventory, notification pipeline audit
- **Support** - initMAX professional services information
- Works with any MCP-compatible AI client - Claude Code, VS Code Copilot, ChatGPT, Cursor, JetBrains AI
- Requires [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) v1.0+
- AGPL-3.0 license
