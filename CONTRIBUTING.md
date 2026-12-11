# Contributing to Zabbix AI Skills

Thank you for your interest in contributing! Whether it's a new skill, an improvement to an existing one, or a bug fix - we appreciate it.

## Getting Started

```bash
git clone https://github.com/initMAX/zabbix-ai-skills.git
cd zabbix-ai-skills
```

To test skills, you need:
- [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) connected to a Zabbix instance
- An MCP-compatible AI client (e.g. Claude Code, VS Code Copilot)

## Project structure

```
zabbix-ai-skills/
  skills/<name>/SKILL.md      one directory per skill
  docs/AUTHORING.md           the format and the rules
  tools/validate.py           the check that CI runs
  tools/tool-catalog.txt      tool names of Zabbix MCP Server 1.48
  .claude-plugin/             plugin and marketplace manifests
```

## Adding or changing a skill

1. Read [docs/AUTHORING.md](docs/AUTHORING.md). It is short and the check enforces most of it.
2. Start from a real question. A skill earns its place when an operator gets a usable answer in one invocation; a skill that only shows a tool does not.
3. Check every tool and parameter against the schema the server publishes (`tools/list`), not against memory of the Zabbix API.
4. Run `python3 tools/validate.py`.
5. Run the skill against a live Zabbix through the MCP server and read the answer as its user would.
6. Add the skill to the table in `README.md`, raise the badge, add a line to `CHANGELOG.md`.

When the server gains tools, refresh `tools/tool-catalog.txt` from its `tools/list` (one name per line, sorted).

## Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b add-skill-xyz`)
3. Make your changes
4. Test the skill against a real Zabbix instance
5. Submit a pull request

## License

By contributing, you agree that your contributions will be licensed under Apache-2.0.
