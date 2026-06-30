# tool-guard

[![License: MIT](https://img.shields.io/github/license/Zavelinski/tool-guard)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Validate tool-call arguments before executing and verify tool output before acting on it: cuts the tool-misuse failures that dominate agent breakage.

## What you get

`/tool-guard` (skill): see [SKILL.md](skills/tool-guard/SKILL.md) for the method, the evidence behind it, compose-with, and honest limits. Skill-only by design: no always-on overlay, zero per-session cost.

## Install

### Option 1 - claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install tool-guard@claude-code-skills
```

### Option 2 - standalone marketplace

```bash
/plugin marketplace add Zavelinski/tool-guard
/plugin install tool-guard@tool-guard
```

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
