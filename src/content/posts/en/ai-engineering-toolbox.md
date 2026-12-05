---
title: "Agentic engineering: my quick notes"
description: "A lightweight cheat sheet of the pieces around an AI agent: specs, AGENTS.md, skills and the harness."
pubDatetime: 2026-11-14T23:00:00+01:00
tags: [AI-Engineering]
level: intro
readingTime: 2
# linkedin: https://www.linkedin.com/posts/...
---

## Overview

After experimenting with several projects built with AI, I've gathered some useful pieces for _agentic engineering_: developing software with the help of agents. One part of that work is _harness engineering_, which involves designing an environment that helps agents work more reliably, with instructions, tools, limits and ways to check the result. This doesn't guarantee they'll always behave the same way or replace human review.

From instructions you don't want to keep repeating in prompts, such as "Act as a senior Java developer",
to specifications to implement (specs), here are the basic elements, broken down.

My goal is twofold: to practice and absorb the concepts, and to leave a dated
snapshot to see how this constantly changing technology evolves.

## Where everything lives

One possible way to organise files used when working with agents is:

```text
<project-root>/
├── AGENTS.md                 # instructions for compatible agents
├── docs/
│   └── specs/
│       └── feature.md        # what to build and how to verify it
├── skills/
│   └── skill-name/
│       ├── SKILL.md          # skill instructions
│       └── scripts/          # optional scripts
└── commands/
    └── review.md             # example of reusable instructions
```

This is an illustrative layout, not a standard structure or this blog's actual layout. `AGENTS.md` is a convention supported by several agents, and `SKILL.md` is part of the open Agent Skills format. Specs, skills and command locations depend on the project and tool: the example's `skills/` and `commands/` folders don't guarantee that an agent will discover them automatically.

For example, Copilot in VS Code supports `.github/skills/` for project skills and `~/.copilot/skills/` for personal skills. Check your tool's documentation for where to put skills and how to define its commands.

Session data, summaries and checkpoints also depend on the tool: there is no universal folder structure.

## What each piece is

- **Spec**: a document describing what to build and its requirements. It can guide the agent's work; here I wrote it afterwards.
- **`AGENTS.md`**: a README for compatible agents. It tells them how to work in the repository: commands, conventions and documentation.
- **Skills**: reusable instructions for specific tasks that can also include scripts and references. An agent may load them when they're relevant.
- **Commands**: shortcuts in some tools, such as `/name`, that launch predefined instructions or actions. How they work depends on the tool.
- **Harness**: the environment around the model, including tools, permissions, context management and ways to check results.
- **Checkpoints**: points saved by some tools to recover session state or restore changes, depending on their implementation. There is no universal format or location.
- **MCP**: an open protocol connecting AI applications to external tools, data and workflows.

## References

- [Agentic engineering patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [AGENTS.md](https://agents.md)
- [Agent Skills](https://agentskills.io)
- [Skill locations in VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations)
- [Checkpointing in Claude Code](https://code.claude.com/docs/en/checkpointing)
- [Model Context Protocol](https://modelcontextprotocol.io)
