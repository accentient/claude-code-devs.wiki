## Glossary  
*A practical reference for AI-assisted and agentic development*

- `Agent` — An autonomous, specialized system powered by large language models (LLMs) that can reason, plan, and execute multi-step tasks to achieve specific goals.
- `Agentic Loop` — The recurring execution cycle of an AI agent: interpret the goal, plan next steps, use tools, observe results, update context, and continue until the task is complete or requires human input.
- `CLAUDE.md` — A project instruction file used by Claude Code to provide persistent context, coding standards, workflow rules, repository conventions, and project-specific guidance.
- `Context Window` — The maximum amount of information a model can consider at one time, measured in tokens. It includes user prompts, prior conversation, tool results, retrieved files, and generated output.
- `Few-shot Prompting` — A prompting technique that provides a small number of examples so the model can infer the desired pattern, format, tone, or behavior.
- `Grounding` — The practice of tying model outputs to reliable sources such as retrieved documents, tool results, repository files, test output, logs, or other verifiable data.
- `Guardrails` — Policy, security, quality, or workflow constraints that limit what an agent can do and help keep its behavior safe, compliant, and predictable.
- `Hallucination` — A model output that appears plausible but is incorrect, unsupported, fabricated, or inconsistent with available evidence.
- `Harness` — The runtime structure that surrounds an agent and manages its execution loop, context, tool access, error handling, permissions, logging, and result capture.
- `Harness Engineering` — The deliberate practice of designing and tuning everything around the model (skills, MCP servers, sub-agents, slash commands, hooks, rules, and permissions) so an agent performs reliably.
- `Headless Mode` — Running an AI tool or agent non-interactively through a CLI, script, API, or automation pipeline rather than through a human-driven chat interface.
- `Hook` — Configurable event that runs before, during, or after agent actions, often used to enforce checks, trigger tests, block unsafe operations, or automate workflow steps. [More](https://code.claude.com/docs/en/hooks).
- `Human-in-the-loop (HITL)` — A workflow design where humans review, approve, correct, or guide agent behavior at defined decision points.
- `MCP (Model Context Protocol)` — An open protocol that standardizes how AI applications connect to external tools, data sources, prompts, and services through MCP servers.
- `Plugin` — A shareable bundle that packages skills, sub-agents, slash commands, hooks, or MCP servers so a team can install a ready-made set of agent capabilities at once.
- `Prompt Engineering` — The practice of designing instructions, examples, constraints, context, and output formats to guide model behavior reliably.
- `RAG (Retrieval-Augmented Generation)` — A pattern where relevant external information is retrieved at runtime and added to the model context so responses are grounded in specific source material.
- `Specification-Driven Development (SDD)` — A development approach where a detailed specification defines requirements, behavior, interfaces, constraints, and acceptance criteria before code is generated or changed.
- `Skill` — A reusable instruction package that gives an agent specialized knowledge, procedures, examples, scripts, or resources for performing a particular kind of task. [More](https://code.claude.com/docs/en/skills).
- `Slash Commands` — Named command shortcuts, usually invoked with `/`, that expand into predefined workflows, prompts, or tool instructions.
- `Sub-agent` — A specialized agent invoked by a parent agent or orchestrator to handle a focused task, often with its own role, context, tools, or instructions.
- `System Prompt` — The highest-priority instruction layer that defines the model’s role, behavior, constraints, available tools, and interaction rules.
- `Temperature` — A model setting that controls output randomness. Lower values produce more consistent and deterministic responses; higher values produce more varied and creative responses.
- `Token` — A unit of text used by language models for processing input and output. Tokens may represent words, parts of words, punctuation, or whitespace.
- `Token Panic` — Informal term for degraded agent behavior that can occur when context becomes crowded, the remaining token budget is limited, or the model loses track of important information.
- `Tool Use` — The mechanism that allows a model or agent to invoke external capabilities such as reading files, running commands, calling APIs, querying databases, or executing code; also referred to as Function Calling