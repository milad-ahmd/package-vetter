> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/package-vetter)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/package-vetter/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🧪 package-vetter

**Vet npm or PyPI packages before install: typosquats, hallucinated names, install scripts, brand-new releases. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/package-vetter)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/package-vetter?style=social)](https://github.com/milad-ahmd/package-vetter)
![Category](https://img.shields.io/badge/category-Security%20%26%20Maintenance-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/package-vetter/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- package-vetter
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/package-vetter /tmp/package-vetter
mkdir -p ~/.claude/skills && cp -r /tmp/package-vetter/skills/package-vetter ~/.claude/skills/
```

**Per project:** copy `skills/package-vetter` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/package-vetter/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Is this npm package safe to install
Check the packages the AI suggested before I install them
```

The full workflow, rules and output format are in [`SKILL.md`](skills/package-vetter/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
