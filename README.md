# Zabbix AI Skills by initMAX

## What is this?

**Zabbix AI Skills** are 46 procedures that tell an AI assistant how to do real Zabbix work through the [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server): which tools to call, in which order, what to ask for and what to leave out, and how to present the result. You type `/zabbix-status` or ask "what happened last night?" and get an answer an operator can act on.

Each skill is a `SKILL.md` in the open Agent Skills format, so one file works in Claude Code, Codex, GitHub Copilot and Gemini CLI. In any other MCP client the body of the file is pasted as a prompt.

```
You  ->  skill  ->  tools of the Zabbix MCP Server  ->  Zabbix API  ->  answer
```

## What an answer looks like

Shortened answers from runs against a demo Zabbix 7.0.

<details open>
<summary><strong>/zabbix-status</strong> - two tool calls, nine seconds</summary>

```
5 active problems on 3 of 7 hosts. Highest severity: High.

| Severity | Host       | Problem                                        | Since    |
|----------|------------|------------------------------------------------|----------|
| High     | core-sw-01 | /data: Disk space is critically low (over 85%) | 16:37:05 |
| High     | db-prod-02 | /data: Disk space is critically low (over 85%) | 16:37:01 |
| Average  | core-sw-01 | High CPU utilization (over 80%)                | 16:37:03 |
| Average  | db-prod-01 | High CPU utilization (over 80%)                | 16:36:55 |
| Warning  | core-sw-01 | High memory utilization (over 70%)             | 16:37:04 |

Start with core-sw-01: one High problem (/data nearly full) and two more (CPU, memory).
Then db-prod-02, the second High. For detail: /zabbix-investigate core-sw-01
```

</details>

<details>
<summary><strong>/zabbix-incident-history 2h</strong> - what happened, resolved problems included</summary>

```
Range 14:41-16:41. 7 problems: 2 resolved, 5 open. Highest severity: High.

| Start    | Host       | Problem                         | Severity | State    | Lasted |
|----------|------------|---------------------------------|----------|----------|--------|
| 16:37:03 | core-sw-01 | High CPU utilization (over 80%) | Average  | resolved | 4m 30s |
| 16:36:55 | db-prod-01 | High CPU utilization (over 80%) | Average  | resolved | 2m 0s  |
| ...

Longest outages: core-sw-01 High CPU, 4m 30s.
Recurring: nothing came back three times or more. Closed by hand: none.
Only problems that started in the range are listed.
```

</details>

<details>
<summary><strong>/zabbix-unsupported-items</strong> - silent holes in the monitoring, by cause</summary>

```
12 unsupported items of 146 enabled (8.2 %) on 2 hosts. Unsupported discovery rules: 0.

| Cause                         | Items | Hosts           | Example error                              | Fix                                   |
|-------------------------------|-------|-----------------|--------------------------------------------|---------------------------------------|
| Internal process not started  | 11    | Zabbix server   | No "ipmi poller" processes started.        | Start the poller or disable the items |
| Calculated item, missing key  | 1     | app-prod-01     | item "/app-prod-01/no.such.key" does not   | Correct the key in the formula        |
|                               |       |                 | exist                                      |                                       |
```

</details>

<details>
<summary><strong>/zabbix-mcp-doctor</strong> - "I cannot create a host, writes are refused"</summary>

```
No write tool is offered to this session: only *_get tools are in the list, so the write tools are hidden.

Possible causes, most likely first:
1. The MCP token is read_only (the default). Fix: the Tokens page of the admin portal.
2. The Zabbix server is read_only (the default). Fix: the page of that server in the portal.
3. register_write_tools = false under [server]. Needs a restart of the service.

A write needs both the token and the server to allow it.
The connection itself is fine: Zabbix 7.0.30 answers.
```

</details>

## Requirements

- [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) 1.48 or newer, connected to your AI client. The skills are written against its tool catalog; `/zabbix-incident-history` and chart links need 1.47, `/zabbix-report` needs PDF reporting installed on the server.
- Zabbix 5.0 to 8.0. Where releases differ, a skill reads the release first and uses the form that fits.
- A token for the MCP server with the rights the work needs. Most skills only read. A skill that writes shows what it will change and waits for a yes; with a read-only token it stops at the preview.

## Setup

### Claude Code (plugin)

```
/plugin marketplace add initMAX/zabbix-ai-skills
/plugin install zabbix-ai-skills@initmax
```

The skills appear as `/zabbix-ai-skills:zabbix-status` and so on, and Claude also picks one on its own when a request fits its description. Four skills that delete or change in bulk (`zabbix-cleanup`, `zabbix-offboard-host`, `zabbix-mass-update`, `zabbix-migrate`) run only when you type them. A new release arrives with `claude plugin update zabbix-ai-skills@initmax`.

The skills need your Zabbix MCP Server connected to Claude Code. Either add it yourself (the admin portal of the server has a wizard that prints the command), or install the second plugin of this marketplace, which asks for the address and a token and connects it for you:

```
/plugin install zabbix-mcp-connect@initmax
```

The token goes into the secure storage of your system, not into a settings file.

### Claude Code (without the plugin)

```bash
git clone https://github.com/initMAX/zabbix-ai-skills.git
mkdir -p ~/.claude/skills && cp -r zabbix-ai-skills/skills/* ~/.claude/skills/
```

The skills are then `/zabbix-status`, `/zabbix-investigate web-prod-01` and so on.

### Codex, GitHub Copilot, Gemini CLI

These clients read the same `SKILL.md` files; copy the directories under `skills/` to where the client looks:

| Client | Skills folder | Use |
|--------|---------------|-----|
| Codex | `~/.agents/skills/` (or `.agents/skills/` in a repository) | `$zabbix-status`, or Codex picks one by its description |
| GitHub Copilot (CLI, VS Code agent mode) | `~/.copilot/skills/` (or `.github/skills/` in a repository) | `/zabbix-status`, or Copilot picks one |
| Gemini CLI | `~/.gemini/skills/` (or `.gemini/skills/` in a repository) | Gemini activates a skill when the request fits |

```bash
git clone https://github.com/initMAX/zabbix-ai-skills.git
mkdir -p ~/.agents/skills && cp -r zabbix-ai-skills/skills/* ~/.agents/skills/
```

Connect the Zabbix MCP Server to the client first; the wizard in its admin portal prints the configuration for each of them.

### Any other MCP client

Open the `SKILL.md` of a skill and paste its body into the conversation, or keep it as a custom instruction.

## Available skills

### Monitoring and incidents

| Skill | What you get |
|-------|--------------|
| `/zabbix-status [host group]` | What is wrong right now: problems by severity, the hosts most affected, what to open first |
| `/zabbix-incident-history [period] [host or group]` | Problems of a past time range, resolved ones included: how long each lasted, what keeps coming back |
| `/zabbix-investigate <host>` | One host in depth: open problems, the last day and week, the metrics behind them, a diagnosis |
| `/zabbix-why-alerting <trigger or problem> [host]` | Why a trigger fires: the expression in plain words, the values now, when it recovers |
| `/zabbix-ack [acknowledge\|close\|suppress\|severity] <problem or host>` | Acknowledge, close, suppress or re-rate problems, with a preview and a read-back |
| `/zabbix-graph <host> [metric] [period]` | A Zabbix graph as a picture or as a link; numbers when the host has no graph |
| `/zabbix-top [metric] [host group]` | The hosts with the highest CPU, memory, disk or any other metric |
| `/zabbix-correlate [period]` | Problems that started together and what they share: the likely cause and its symptoms |
| `/zabbix-anomaly [host group or host] [metric]` | Hosts whose metric deviates from the rest of their group |
| `/zabbix-nodata [host or host group] [age]` | Hosts and items that stopped sending data |
| `/zabbix-unsupported-items [host or group]` | Items Zabbix cannot collect, grouped by cause with one fix per cause |
| `/zabbix-health` | The monitoring itself: MCP to Zabbix connection, proxies, unreachable interfaces, unsupported items |
| `/zabbix-multi-server [server ...]` | One row per Zabbix server behind the MCP server: version, hosts, problems, where to look first |

### Reports

| Skill | What you get |
|-------|--------------|
| `/zabbix-report [type] <host group> [period]` | A PDF report (availability, capacity, network, backup) as a link, a file or a mail |
| `/zabbix-oncall-report [hours]` | Shift handover: what happened, what is still open, what was acknowledged |
| `/zabbix-sla-report [SLA, service, host or host group] [period]` | Availability from Zabbix SLAs, or computed from the problems when there are none |
| `/zabbix-postmortem [problem, or host and time]` | A postmortem document for one incident: timeline, impact, facts apart from inference |
| `/zabbix-capacity [host or host group] [metric]` | When disks, memory or CPU reach their limit, from the trend |
| `/zabbix-changelog [hours]` | Who changed what in the configuration, from the audit log |
| `/zabbix-inventory [host group] [os\|agents\|hardware\|all]` | Hosts by group with operating system and agent versions |

### Configuration

| Skill | What you get |
|-------|--------------|
| `/zabbix-add-host` | Add a host: name, interface, groups, templates, a check that it is reachable |
| `/zabbix-add-check <what to monitor> on <host or template>` | Add an item and a trigger from a plain request, reusing what already exists |
| `/zabbix-offboard-host <host> [disable\|delete]` | Take a host out of monitoring safely: what hangs on it, an export, disable first |
| `/zabbix-maintenance [create\|list\|remove] [hosts or groups] [duration]` | Maintenance windows |
| `/zabbix-mass-update <what to change> <on which hosts>` | Add or remove groups, templates and macros on many hosts |
| `/zabbix-tag-manager [list\|add\|remove\|rename\|audit] [tag] [hosts]` | Add, remove, rename and audit host tags |
| `/zabbix-move-proxy <hosts, group or source proxy> <target proxy or server>` | Move hosts between proxies and proxy groups |
| `/zabbix-create-user` | Create a user with role, groups and media |
| `/zabbix-dashboard-create [what the dashboard should show]` | A dashboard from a description |
| `/zabbix-compare-hosts <host1> <host2>` | What differs between two hosts |
| `/zabbix-trigger-tuning [host, host group or template] [period]` | Noisy, flapping and silent triggers, with proposed changes |
| `/zabbix-notification-test [user, action or media type]` | Who is notified about what: actions, media types, user media, failed deliveries |

### Templates and backup

| Skill | What you get |
|-------|--------------|
| `/zabbix-template-upgrade [template name]` | Upgrade templates from the [official Zabbix repository](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates), with a dry run and a backup |
| `/zabbix-template-to-git <template> [directory]` | Export a template into a git working copy |
| `/zabbix-template-import-git <file path, repository URL or branch:path>` | Import a template from a file or a repository, dry run first |
| `/zabbix-export-template <template> [yaml\|xml\|json]` | Export a template to YAML, XML or JSON |
| `/zabbix-backup [full\|templates\|hosts\|actions] [host or template group]` | Export the configuration to files |
| `/zabbix-diff-config [backup\|servers] [backup directory or two server names]` | Compare the live configuration with a backup, or two Zabbix servers |
| `/zabbix-migrate [template\|host\|compare] [name] [source server] [target server]` | Move templates and hosts between two Zabbix servers of one MCP server |

### Audit and upkeep

| Skill | What you get |
|-------|--------------|
| `/zabbix-audit [host group]` | Configuration audit: hosts without templates, disabled objects, gaps |
| `/zabbix-audit-security` | Security audit: users, roles, tokens, encryption, scripts; never prints a secret |
| `/zabbix-cleanup [hosts\|groups\|templates\|actions\|maintenance\|all]` | Disabled hosts, empty groups, expired maintenance, unused templates; deletes only after a yes per category |
| `/zabbix-upgrade-check [target release]` | What to check before a Zabbix upgrade, as far as the API can tell |
| `/zabbix-mcp-doctor [symptom]` | Why the MCP server refuses a call or hides a tool: tokens, scopes, read-only mode |
| `/zabbix-db-query <question about the data>` | Writes a read-only SQL query for the Zabbix database with real IDs; never runs it |
| `/zabbix-support` | initMAX support, development and 24x7 services |

## How the skills are checked

- `tools/validate.py` runs on every change: the format, and every tool name against the catalog of Zabbix MCP Server 1.48 (`tools/tool-catalog.txt`).
- For release 2.0 every skill was walked call by call against a Zabbix 7.0 through the MCP server: about 1000 tool calls, each parameter and each field a skill reads compared with what really comes back, each stated fact about Zabbix proven or deleted. `zabbix-report` is the exception: the lab had no PDF reporting, so it is checked against the source of the server.
- Then all 46 were run by a model (Claude Sonnet in Claude Code) against Zabbix 7.0, the writing ones with real writes and again with a read-only token, and 22 of them against Zabbix 6.0 and 8.0. No run ended on a call the server refused as malformed; on 6.0 five skills needed one repeated call, after the server named the parameter of that release.
- Loading was checked in Claude Code (plugin and plain skills), Codex 0.177 and Gemini CLI 0.73. GitHub Copilot is listed from its documentation, not from a run.

Known limits, stated in the skills themselves:

- **Exports are cut at the response limit of the server** (`response_max_chars`, 50 000 characters by default). Most stock templates are larger, so `zabbix-export-template`, `zabbix-template-to-git`, `zabbix-backup` and the backup step of `zabbix-template-upgrade` work for custom configuration and stop with a clear message otherwise, until the administrator raises the limit.
- **A long incident history comes in pages** of about 80 problems for the same reason.
- **`zabbix-db-query`** is proven for PostgreSQL on Zabbix 7.0; for other databases and releases it tells the user to confirm column names first.

## Writing your own

A skill is a directory with one `SKILL.md`. The format, the rules for tool calls and the check are in [docs/AUTHORING.md](docs/AUTHORING.md); see also [CONTRIBUTING.md](CONTRIBUTING.md).

## Related projects

| Project | Description |
|---------|-------------|
| [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) | The MCP server behind these skills: the whole Zabbix API as tools, on Zabbix 5.0 to 8.0. Required. |

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The Zabbix MCP Server itself stays under AGPL-3.0.

## Privacy

The skills are instructions only: no code, no telemetry, nothing sent to initMAX. What goes where when a skill runs is in [PRIVACY.md](PRIVACY.md).

<br>
<br>

---
---
