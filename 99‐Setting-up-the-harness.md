Everything you configure around the model, the skills, servers, commands, and rules it can reach, is the harness. This page explains what a harness is, what it means to engineer one, and how to lay out a project so the pieces are easy to find and maintain.

## What is a harness?
`The structure around the model`

The model is the intelligence. The **harness** is everything that surrounds it at runtime: the execution loop, the context it sees, the tools it can call, the permissions that gate those calls, and the logging that captures results. The model decides; the harness determines what the model is allowed to know and do.

A bare model answers questions. A model in a well-built harness can read your repository, run your tests, call your services, and carry a multi-step task to completion. Same intelligence, very different capability, and the difference is the harness.

See the [Glossary](Glossary) for the formal definitions of `Harness`, `Agentic Loop`, and `Tool Use`.

## What is harness engineering?
`Designing the structure on purpose`

**Harness engineering** is the deliberate practice of building and tuning that surrounding structure so the agent behaves reliably. Instead of hoping the model figures things out from a single prompt, you shape its environment:

- **Give it knowledge** it would otherwise lack, through skills, `CLAUDE.md` rules, and retrieved files.
- **Give it reach** into your systems, through MCP servers and tools.
- **Give it shortcuts** for repeated work, through slash commands and subagents.
- **Give it guardrails**, through permissions, hooks, and human-in-the-loop checkpoints.

Done well, harness engineering turns a general assistant into a dependable teammate that fits your codebase and your workflow. Most of the time you spend getting strong results from Claude Code is harness work, not prompt wording.

## The pieces of a harness
`What you assemble, and where it lives`

| Piece | What it adds | Where it lives |
|------|--------------|----------------|
| `CLAUDE.md` | Persistent project instructions and conventions | Project root (and `~/.claude/` for global) |
| Settings | Permissions, environment, model, and config | `.claude/settings.json` |
| Skills | Reusable instruction packages for specific kinds of work | `.claude/skills/<name>/SKILL.md` |
| MCP servers | Connections to external tools, data, and services | `.mcp.json` |
| Subagents | Focused agents with their own context and tools | `.claude/agents/<name>.md` |
| Slash commands | Named shortcuts that expand into a prompt or workflow | `.claude/commands/<name>.md` |
| Hooks | Event-triggered checks and automation | `.claude/settings.json` |
| Plugins | Bundles that package any of the above for sharing | `.claude/plugins/` |

## A sample harness folder structure

A typical project keeps its harness under a `.claude/` directory, with MCP servers and the top-level rules at the repository root:

```
your-project/
├── CLAUDE.md                       # project rules and conventions
├── .mcp.json                       # MCP server connections
└── .claude/
    ├── settings.json               # shared permissions, env, hooks
    ├── settings.local.json         # personal overrides (not committed)
    ├── skills/
    │   ├── release-notes/
    │   │   └── SKILL.md             # how to draft release notes
    │   └── sql-review/
    │       └── SKILL.md             # how to review SQL changes
    ├── agents/
    │   ├── code-reviewer.md         # subagent for focused reviews
    │   └── test-writer.md           # subagent for generating tests
    ├── commands/
    │   ├── deploy.md                # /deploy slash command
    │   └── changelog.md             # /changelog slash command
    └── plugins/
        └── team-standards/          # an installed plugin bundle
```

The exact set is up to you. Start small, a `CLAUDE.md` and one or two skills, and add pieces as you find work worth packaging. A harness grows with the project, and keeping it organized is what lets the next person (or the next agent) pick it up quickly.
