This lesson explores various Claude interfaces and compares how they behave with the same prompts and different models.

## Objective

Get comfortable moving between Claude Desktop, the VS Code extension, and the terminal CLI. Learn how to switch models and monitor your usage.

## Prerequisites

- Lesson 1 complete (all three interfaces installed and tested)
- A folder open in VS Code (use `c:\code` from Lesson 1)

## Same Prompt, Three Interfaces

Run the same prompt in each interface and notice the differences in response style, speed, and surrounding UI.

#### In Claude Desktop
1. Open **Claude Desktop** and start a new chat.
2. Ask: `Why is Python so popular for AI and data science? Answer in 3 sentences.`
3. Note the response and how it's formatted.

#### In the VS Code extension
1. In **Visual Studio Code**, open the **Claude Code** tab.
2. Ask the same question.
3. Note any differences in formatting, length, or tone.

#### In the terminal
1. In the VS Code integrated terminal, run `claude`.
2. Ask the same question.
3. Type `/exit` when done.

Take a moment to compare. The model is the same, but each interface presents responses differently and has different surrounding capabilities.

# HERE ...

## Switching Models

Claude offers several models with different strengths and costs. As of May 2026, here are the main models you'll see:

| Model | Best for |
|---|---|
| Opus 4.7 | Most capable, ambitious work and complex reasoning |
| Sonnet 4.6 | Everyday coding, balanced speed and quality |
| Haiku 4.5 | Quick lookups, simple edits, lowest cost |

Older models (Opus 4.6, Sonnet 4.5, Opus 3) are available under **More models** in Claude Desktop. You'll also see an **Adaptive thinking** toggle that lets Claude reason longer on complex tasks. Available models and toggles may differ slightly between Claude Desktop, the VS Code extension, and the terminal CLI.

#### In Claude Desktop
1. Click the **model selector** near the prompt input.
2. Switch to a different model.
3. Ask: `Write a haiku about debugging.`
4. Switch models again and ask the same question. Compare.

#### In the VS Code extension
1. In the Claude Code tab, click the **model selector** at the bottom of the prompt area.
2. Switch models and repeat the haiku prompt.

#### In the terminal
1. Run `claude` and type `/model` to see available models.
2. Select a different model and ask the same prompt.
3. Use `/model` again to switch back.

## Checking Your Usage

Different models consume your usage allowance at different rates. Knowing where you stand helps you pace your work during the class.

1. Open the usage page you bookmarked: https://claude.ai/settings/usage
2. Note your current usage percentage.
3. In the terminal, run `claude` and type `/status` to see session token info.
4. Type `/cost` to see the estimated cost of the current session.
5. Exit with `/exit`.

## Choosing the Right Interface

A quick rule of thumb:

- **Claude Desktop** for thinking, planning, drafting prose, asking general questions.
- **VS Code extension** for working with project files, reviewing diffs, multi-step coding tasks.
- **Terminal CLI** for scripted workflows, quick one-off questions inside an existing terminal session, and resuming prior sessions.

You'll use all three throughout the course, often within the same task.