# Privacy

Zabbix AI Skills is a set of instructions for an AI assistant. It contains no program code, collects nothing and sends nothing to initMAX or to anyone else.

## What happens to data when a skill runs

- A skill tells the assistant which tools of your Zabbix MCP Server to call. The calls go from your AI client to your Zabbix MCP Server and from there to your Zabbix. Both run where you installed them.
- What Zabbix answers (host names, problems, metrics, and for some skills names and e-mail addresses of Zabbix users) is returned to your AI client and becomes part of your conversation. It is processed by the provider of that client under that provider's terms and privacy policy, like anything else you put into a conversation.
- The skills store nothing. A skill that writes a file (an export, a backup) writes it where you tell it to, on your machine.
- One skill, `zabbix-template-upgrade`, downloads public template files from the official Zabbix repository (git.zabbix.com). It sends nothing from your Zabbix there.
- There is no telemetry, no analytics and no account.

## The second plugin, zabbix-mcp-connect

It registers the address and a token of your Zabbix MCP Server with Claude Code. The token is kept in the secure storage of your system by Claude Code. initMAX does not receive it.

## Contact

initMAX s.r.o., info@initmax.com, https://www.initmax.com
