---
title: "Harness engineering: my quick notes"
description: "A lightweight cheat sheet of the pieces around an AI agent: specs, AGENTS.md, skills and the harness."
pubDatetime: 2026-11-14T23:00:00+01:00
tags: [AI-Engineering]
level: intro
readingTime: 2
# linkedin: https://www.linkedin.com/posts/...
---

## Overview

After experimenting with several projects built with AI, I've gathered the key elements of what is known as
_harness engineering_: designing an environment that helps AI agents work more reliably, with instructions, tools, limits and ways to check the result. This doesn't guarantee they'll always behave the same way or replace human review.

From instructions you don't want to keep repeating in prompts, such as "Act as a senior Java developer",
to specifications to implement (specs), here are the basic elements, broken down.

My goal is twofold: to practice and absorb the concepts, and to leave a dated
snapshot to see how this constantly changing technology evolves.

## Where everything lives

This is an illustrative example: paths and files depend on the agent and the project.

```text
<project-root-folder>/        # the project
├── AGENTS.md                 # instructions for compatible agents
└── docs/specs/blog.md        # the spec: what to build and why

~/.agents/skills/             # reusable skills, shared across projects
├── find-skills/
└── show-me/

~/.<agent-folder>/            # example of a tool's local data
├── checkpoints/              # summaries of what was done and decided
├── files/                    # possible session artifacts
└── research/                 # notes gathered while investigating
```

## What each piece is

- **Spec**: a document describing what to build and its requirements. It can guide the agent's work; here I wrote it afterwards.
- **`AGENTS.md`**: a README for compatible agents. It tells them how to work in the repository: commands, conventions and documentation.
- **Skills**: reusable instructions for specific tasks that can also include scripts and references. An agent may load them when they're relevant.
- **Commands**: shortcuts in some tools, such as `/name`, that launch predefined instructions or actions. How they work depends on the tool.
- **Harness**: the environment around the model, including tools, permissions, context management and ways to check results.
- **Checkpoints**: summaries that some tools save to recover context during a long session. There is no universal format or location.
- **MCP**: an open protocol connecting AI applications to external tools, data and workflows.

## References

- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [AGENTS.md](https://agents.md)
- [Agent Skills](https://agentskills.io)
- [Model Context Protocol](https://modelcontextprotocol.io)
