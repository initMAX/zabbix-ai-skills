# Contributing to Zabbix AI Skills

Thank you for your interest in contributing! Whether it's a new skill, an improvement to an existing one, or a bug fix — we appreciate it.

## Getting Started

```bash
git clone https://github.com/initMAX/zabbix-ai-skills.git
cd zabbix-ai-skills
```

To test skills, you need:
- [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) connected to a Zabbix instance
- An MCP-compatible AI client (e.g. Claude Code, VS Code Copilot)

## Project Structure

```
zabbix-ai-skills/
├── skills/                 # All skill files (one .md per skill)
│   ├── zabbix-status.md
│   ├── zabbix-maintenance.md
│   └── ...
├── .readme/logo/           # Branding assets
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── LICENSE
```

## Skill Format

Each skill is a Markdown file with YAML frontmatter:

```markdown
---
name: zabbix-my-skill
description: One-line description of what this skill does
args: optional_argument
user_invocable: true
---

# Skill Title

Brief description of the skill's purpose.

## Steps

1. Use `mcp__zabbix__some_get` to ...
2. Use `mcp__zabbix__some_create` to ...
3. Present results as ...
```

### Key guidelines

- **`name`** — must start with `zabbix-` and use kebab-case
- **`description`** — one clear sentence, shown in slash command listings
- **`args`** — use `{{arg_name}}` placeholders in the body to reference arguments
- **`user_invocable: true`** — required for the skill to appear as a slash command
- **Steps** — reference specific `mcp__zabbix__*` tool names so the AI knows exactly which API calls to make
- **Output format** — define the expected output structure (tables, summaries, confirmations)

## Creating a New Skill

1. Create a new `.md` file in `skills/` following the [format above](#skill-format)
2. Test it against a live Zabbix instance through your AI client
3. Verify the AI produces structured, useful output
4. Add the skill to the appropriate table in `README.md`
5. Add a CHANGELOG entry

## Improving an Existing Skill

Common improvements:
- Better step-by-step instructions that reduce AI errors
- Additional output fields or formatting
- Edge case handling (e.g. empty results, permission errors)
- Support for more Zabbix versions

## Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b add-skill-xyz`)
3. Make your changes
4. Test the skill against a real Zabbix instance
5. Submit a pull request

## License

By contributing, you agree that your contributions will be licensed under AGPL-3.0.
