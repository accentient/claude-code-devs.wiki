`Claude` is the overall AI platform and model family from Anthropic, while `Claude Code` refers to using Claude’s capabilities specifically for software development tasks through interfaces such as IDE integrations, CLI tools, APIs, or web applications.

## Models
`The intelligence`

Core LLMs from Anthropic.

| Model | Purpose | Introduced | Status |
|------|---------|:----------:|--------|
| Haiku | Fastest, lowest cost | 2024 (Claude 3 family) | Current |
| Sonnet | Balanced performance | 2024 (Claude 3 family) | Current |
| Opus | Highest reasoning capability | 2024 (Claude 3 family) | Current |
| Claude 3.5 Sonnet | Improved reasoning and coding vs Claude 3 | 2024 | Current (versioned update) |
| Claude 3 Opus | Earlier flagship reasoning model | 2024 | Historic |
| Claude 2 | Major advance in long context (100k tokens) | 2023 | Historic |
| Claude Instant | Early fast, lower-cost model tier | 2022–2023 | Retired |
| Claude 1 | First public Claude model | 2022 | Retired |

Key characteristics of the current Haiku, Sonnet, and Opus models include strong coding ability, large context windows (100k–200k+ tokens), tool usage support, and strong reasoning performance. These capabilities enable Claude to analyze complex inputs, work across entire codebases, and support multi-step problem solving.

Note: Claude models are not exclusive to Anthropic’s own interfaces and may also be available through third-party AI tools and IDE integrations such as GitHub Copilot, Cursor, Windsurf, and other multi-model developer platforms.

## Interfaces
`How you access Claude`

| Interface | Description | Examples |
|----------|-------------|----------|
| Web app | Browser-based chat interface | Claude.ai |
| Mobile apps | Phone-based chat interface | iOS, Android |
| API | Programmatic access to models | Backend services, automation |
| CLI | Terminal-based interaction | Local development workflows |
| IDE integrations | Editor-based assistance | See below |
| Collaboration tools | Team interaction surface | Slack |

## IDE & Editor Integrations
`Where you build software`

| IDE / Editor | Integration Type | Notes |
|-------------|------------------|------|
| Visual Studio Code | Extension | Dominant IDE across most languages |
| JetBrains IDEs | Plugin | Popular for Java, .NET, Python, JS |
| Cursor | Built-in AI editor | Rapidly growing AI-first editor |
| Windsurf (Codeium) | Built-in AI editor | Strong momentum in AI-native editing |
| Replit | Cloud IDE | Popular for quick environments and demos |
| Zed | Built-in AI support | Emerging high-performance editor |
| Continue.dev | Extension framework | Flexible OSS AI coding integration |
| Vim / Neovim | Community plugins | Strong niche among advanced users |
| Emacs | Community plugins | Smaller but dedicated user base |

Note: Some IDE environments (for example VS Code with GitHub Copilot Chat) may allow selecting Claude models alongside models from other providers.

## Product Experiences
`What the AI is optimized to do`

| Experience | Purpose | Typically accessed via |
|-----------|---------|------------------------|
| Claude Chat | General writing, reasoning, analysis | Web, Mobile |
| Claude Code | Software development workflows | IDE, CLI, API, Web tools |
| Agents / tool workflows | Multi-step automation and reasoning | API, Integrations |

## How a Scrum Team would use Claude

Claude Code is not a separate client like the web or mobile app. It is a developer-focused capability accessed through IDEs, CLI tools, web interfaces, and APIs.

| Role | Primary Claude Interface | How They Use It | Example Outcomes |
|------|--------------------------|-----------------|------------------|
| Product Owner | Web app, collaboration tools | Refine user stories, acceptance criteria, summarize research, identify gaps | Clearer backlog items, better-defined acceptance criteria |
| Scrum Master | Web app, collaboration tools | Generate retrospective questions, facilitation ideas, summarize team feedback | Improved retrospectives, clearer team insights |
| Developers (incl. testers, UI, DB) | IDE integrations, CLI, web app | Write and refactor code, generate tests, draft SQL, improve UI text, explore edge cases, understand unfamiliar code | Faster development, improved code quality, broader test coverage |
| Whole team | Claude Code via IDEs, CLI, connected tools | Understand repository, propose multi-file changes, interact with git, issues, and internal systems | Shared AI-assisted development workflow |
| DevOps / pipeline workflows | API, CLI, CI/CD integrations | Generate release notes, summarize pull requests, automate documentation, assist build and deployment workflows | Reduced manual effort, consistent outputs, faster pipelines |

Key development capabilities commonly associated with Claude Code include:
- Repository understanding
- Multi-file refactoring
- Test generation
- Architecture explanation
- DevOps workflow assistance