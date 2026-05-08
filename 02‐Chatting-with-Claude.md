This lesson explores various Claude interfaces and compares how they behave with the same prompts and different models.

## Objective

Get comfortable moving between Claude Desktop, the VS Code extension, and the terminal CLI. Learn how to switch models and monitor your usage.

## Prerequisites

- Lesson 1 complete (all three interfaces installed and tested)
- A folder open in VS Code (use `c:\code` from Lesson 1)

## Same Prompt, Three Interfaces

Run the same prompt in each interface and notice the differences in response style, speed, and surrounding UI.

#### In Claude Desktop
Claude Desktop is a standalone chat app that also supports research, projects, and connector-driven workflows beyond plain conversation.

1. Open **Claude Desktop** and start a new chat.
2. Ask: `Why is Python so popular for AI and data science? Answer in 3 sentences.`
3. Note the response and how it's formatted.

#### In the VS Code extension
The Claude Code extension is an agentic coding tool inside Visual Studio Code, with a chat panel that can read, edit, and execute files in your open project.

1. In **Visual Studio Code**, open the **Claude Code** tab.
2. Ask the same question.
3. Note any differences in formatting, length, or tone.

#### In the terminal
The terminal CLI is the same agentic coding tool in your shell, well-suited for quick tasks, scripted workflows, and remote sessions over SSH.

1. In the VS Code integrated terminal, run `claude`.
2. Ask the same question.
3. Type `/exit` when done.

Take a moment to compare. The model is the same, but each interface presents responses differently and has different surrounding capabilities.

## Switching Models

Claude offers several models with different strengths and costs. As of May 2026, here are the main models you'll see:

| Model | Best for |
|---|---|
| Opus 4.7 | Most capable, ambitious work and complex reasoning |
| Sonnet 4.6 | Everyday coding, balanced speed and quality |
| Haiku 4.5 | Quick lookups, simple edits, lowest cost |

Different models consume your usage at different rates, with more powerful models burning through your limit faster than simpler ones. Match the model to the task to get the most out of your subscription.

#### In Claude Desktop

1. Click the model selector near the prompt input.
2. Switch to a different model.

   Which model did you choose? _______________________________________________________________________________________________________________________

3. Prompt: `Write a limerick about agentic AI.`
4. Switch models again and give the same prompt. Compare speed and content.

#### In the VS Code extension

1. In the **Claude Code** tab, enter `/model`.
2. Switch to a different model.

   Which model did you choose? _______________________________________________________________________________________________________________________

3. Give the same prompt.
4. Switch models again and give the same prompt.  Compare speed and content.

#### In the terminal

1. Open a new terminal window.
2. Run `claude`.
3. Type `/model` and select a different model.

   Which model did you choose? _______________________________________________________________________________________________________________________

4. Give the same prompt.
5. Switch models again and give the same prompt.  Compare speed and content.

# HERE

## Checking Your Usage

Different models consume your usage allowance at different rates. Knowing where you stand helps you pace your work during the class.

1. Open the usage page you bookmarked: https://claude.ai/settings/usage
2. Note your current usage percentage.

   What is your current use (%)? _______________________________________________________________________________________________________________________

   When does the usage reset? ________________________________________________________________________________________________________________________

3. In the terminal, run `claude` and type `/status` to see session token info.
4. Type `/cost` to see the estimated cost of the current session.
5. Exit with `/exit`.

## Choosing the Right Interface

A quick rule of thumb:

- **Claude Desktop** for thinking, planning, drafting prose, asking general questions.
- **VS Code extension** for working with project files, reviewing diffs, multi-step coding tasks.
- **Terminal CLI** for scripted workflows, quick one-off questions inside an existing terminal session, and resuming prior sessions.

You'll use all three throughout the course, often within the same task.