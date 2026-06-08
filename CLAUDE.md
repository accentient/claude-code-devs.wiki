# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **GitHub Wiki** for the `claude-code-devs` repository (Accentient). It contains the course
materials for a two-day, hands-on course on building agentic AI systems with Claude Code. It is content
only: Markdown pages, no source code, no build, no tests, no lint. Authoring happens locally and is pushed
to the wiki remote, where each page renders as a wiki page.

There is no build/test/run step. "Working in this repo" means editing Markdown.

## Page structure and navigation

- `Home.md` is the landing page. `_Sidebar.md` defines the navigation tree shown on every wiki page.
- `_Sidebar.md` contains many bracketed entries with **no link target** (e.g. `[Subscriptions]`,
  `[IDE Integration]`, `[Database Generation]`). These are planned pages that do not exist yet. When you
  create one of those pages, wire it up by turning the placeholder into a real link.
- Pages fall into two kinds:
  - **Reference pages** (`Concepts`, `Glossary`, `Claude-Code-Overview`, `Usage-Patterns`,
    `Course-Outline`) — explanatory prose, tables, and definition lists.
  - **Activity pages** (`01‐Installation-and-Setup`, `02‐Chatting-with-Claude`) — hands-on lab exercises.
    `Activities.md` is the index for these and they are meant to be worked through in order, each building
    on the last.

## Conventions to follow exactly

- **Wiki links, not file paths.** Link to other pages by page name with spaces as hyphens and **no `.md`
  extension**: `[Course Outline](Course-Outline)`, `[Home](Home)`. Do not use Markdown relative file links.
- **Numbered activity filenames use U+2010 (‐ HYPHEN), not the ASCII hyphen (-).** The numbered activity
  files are named like `01‐Installation-and-Setup.md` where the character between the number and the title
  is U+2010, matching the wiki page title `01‐Installation and Setup`. When creating a new numbered
  activity, reproduce this exact character or the page will not match the sidebar entry. The hyphens that
  replace spaces within the title are ordinary ASCII hyphens.
- **Activity page template.** Follow the established structure: a one-line intro, then `## Objective`,
  `## Prerequisites`, the numbered hands-on steps (often grouped under `#### <interface>` subheadings), and
  a closing `## Retrospective`. Some activities include fill-in-the-blank prompts written as a question
  followed by a long underscore rule for the participant to complete.

## Voice

Course material is written in direct second person ("you'll install...", "ask Claude..."), instructional
and hands-on. Match that tone when adding or editing course content.

## Commits

GitHub's wiki editor generates commit messages in the form `Updated <Page Title> (markdown)`. Recent
history follows that pattern. There is no requirement to imitate it for local commits, but be aware that
is what wiki-side edits look like in the log.
