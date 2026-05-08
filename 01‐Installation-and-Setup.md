This page gets you ready to start working with Claude Code.

## Objective

Set up your environment and run your first interaction.

## Prerequisites

- Anthropic account with Claude Code [plan](https://support.claude.com/en/articles/11049762-choosing-a-claude-plan) (Pro minimum; Max recommended for sustained use during class)
- Familiarity with Visual Studio Code
- Familiarity with coding in any language

## Installation

#### Download and install Visual Studio Code
Visual Studio Code is a free, lightweight code editor from Microsoft, and it's where you'll be writing code and interacting with Claude Code throughout this course.

1. Download from https://code.visualstudio.com.
2. Run the installer and accept the defaults.
3. Leave "Add to PATH" checked (default).

#### Download and install Claude Code extension
The Claude Code extension brings Claude directly into Visual Studio Code, so you can have it read, write, and edit files in your project without leaving the editor.

1. Open **Visual Studio Code**.
2. Press **Ctrl + Shift + X** to open the Extensions panel.
3. Search for **Claude Code for VS Code** and install the one published by Anthropic.
4. Sign in with your Claude.ai subscription.

#### Download and install Claude Desktop
Claude Desktop is the standalone chat app for Claude — useful for brainstorming, asking questions, and working through ideas outside of a codebase, whereas the VS Code extension is where Claude actually edits your project files.

1. Go to https://claude.ai/download and download the correct installer.
2. Run the installer and accept the defaults.
3. Launch **Claude** from the Start menu.
4. Sign in with your Claude.ai subscription.

## Testing the Setup

#### Claude Desktop

1. Open **Claude Desktop** and start a new chat.
2. Ask: `What version of Claude am I talking to?` to confirm the model is responding.
3. Ask: `When was this model trained?`
4. Ask: `Say hello in three languages. One must be Klingon` to confirm responses come back cleanly.
5. Browse to https://claude.ai/settings/billing and verify your **plan**.

   Which plan are you on? ____________________________________________________________________________________________________________________________
   Which model did you choose? _______________________________________________________________________________________________________________________

6. Browse to https://claude.ai/settings/usage and see your **usage**. Bookmark this page.

   Which is your current usage? ______________________________________________________________________________________________________________________
   Which model did you choose? _______________________________________________________________________________________________________________________

#### Visual Studio Code

1. Open **Visual Studio Code**.
2. Find the **Claude Code** tab.
3. Ask: `What version of Claude am I talking to?`.
4. Select **File** > **Open Folder** and select `c:\code`, creating it if necessary.
5. Open a **New Terminal** window.
- On Windows this opens PowerShell by default, which is fine.
6. Run `claude` to start Claude Code in the terminal.
- The first time you run `claude`, it walks you through a brief setup (theme, terminal settings, folder trust, login, etc.). Use the arrow keys to navigate and press **Enter** to accept the default selection at each prompt.
7. Ask: `Version?`.
8. Type `/` to see the list of built-in slash commands. Use the arrow keys to scroll through them. These are shortcuts for common actions like clearing context or getting help.
9. Select `/exit` to end the session.
- When you exit, Claude Code prints a session ID you can use to resume the conversation later with `claude --resume <id>`. Sessions are stored locally so you can pick up where you left off with full context intact.

 
