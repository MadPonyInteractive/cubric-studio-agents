---
name: cubric-studio
description: Make, edit and look at images, video and GIFs in the Cubric Studio app on this computer - projects, models, generations, gallery cards. Use whenever the user mentions Cubric Studio or wants images or video made in it. Its tools come from the `cubric-studio` MCP server that the app connects; this skill also tells the user how to connect it when it is missing.
---

# Cubric Studio

Cubric Studio is driven ONLY through the `cubric-studio` MCP server's tools. Never open it in a
browser, and never call its HTTP API from the shell: the tools carry the price check and the
waits that the raw API does not.

The tools may be deferred, so search your tool list for `cubric`.

## The tools are there

Start with `status`. If it says the app is not running, ask the user to open Cubric Studio.
Then follow the tools' own descriptions. Before the first prompt for a model, read its guide
with `read_knowledge` (the ids are in `describe_model`).

## The tools are missing

This copy of the plugin comes from Claude's directory and holds this skill only. The tools are
installed from the Cubric Studio app itself. Tell the user how to connect it, in these words or
close to them, and do not install anything or change any setting yourself:

- **Claude Code** (the terminal, or the Code tab of the Claude desktop app) **and chat in the
  Claude desktop app**, on the computer where Cubric Studio runs: open Cubric Studio 2.2.3 or
  newer, go to **Settings > Connect an agent**, and press **Connect** next to Claude Code or
  Claude Desktop. Then start a new Claude Code session, or follow the install screen Claude
  Desktop opens.
- **By hand in Claude Code**, the same thing the button does:
  `/plugin marketplace add https://github.com/MadPonyInteractive/cubric-studio-agents.git`
  then `/plugin install cubric-studio@cubric-studio`, then start a new session.
- **Claude on the web or on a phone** runs in the cloud and cannot reach an app on a computer.
  The user needs Claude Code or the Claude desktop app on the computer where Cubric Studio runs.

If the user has already connected and the tools are still missing, the app was probably closed
when this session started: ask them to open Cubric Studio, then start a new session.

Full install steps for every agent: https://github.com/MadPonyInteractive/cubric-studio-agents#install
