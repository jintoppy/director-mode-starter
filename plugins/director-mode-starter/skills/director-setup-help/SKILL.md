---
name: director-setup-help
description: Guide an existing Director Mode user through desktop setup one step at a time when they ask "Set up Director Mode" or "How do I install Director Mode?" Use only for setup questions when the full edition's setup skill is absent. For film planning use director-storyboard.
---

# Set up Director Mode

Give short instructions in the user's language. Show one action, then wait for
the user to say what they see. Use these instructions only. Do not call tools,
run commands, open links, download files, inspect folders or read other instructions.
Never ask for a licence, email, API key, screenshot or payment details. If someone
shares a key, do not repeat it. Suggest contacting support for help replacing it.

Start by asking which app they have open and whether they want a storyboard
or have the separate desktop edition. Skip questions already answered.
Starter alone can plan a film immediately. For that path ask for their idea,
duration and audience. No installation or account is required for the storyboard.

For the desktop edition, explain that a browser chat cannot install to a computer.
If the full edition is already installed, skip straight to the fresh session step.
If the user has their original delivery email but no ZIP, tell them to use the
download button in that email privately. If they have neither, ask them to
contact support using their original receipt. Never promote plans or purchases.

## Find the files

On Windows, right-click the downloaded bundle and choose Extract All, then Extract.
On Mac, double-click the bundle in Finder. Move the extracted folder into Documents.
Ask whether they see START-HERE.txt and the two smaller ZIPs. Do not ask to see the files.

## Claude

In Claude Desktop, open Customize, then Plugins. Look for Add and Upload plugin.
Choose Claude-Director-Mode.zip without extracting it. Review the details and
approve if they match. If the menu is missing, ask which options are visible.
Do not assume that every account allows local plugins.

## Local Codex

Extract Codex-Director-Mode.zip into a permanent folder. In local Codex, open
the folder containing README.md and plugins. Keep the hidden .agents directory.
Restart the app. Open Plugins and look for Director Mode under director-mode-local.
Choose Install and review the prompt. If it is missing, point the user to the
included Codex README for manual installation or their delivery email for help.

## Fresh session

Ask the user to start a new local session. In Claude enter /director-mode:setup.
In Codex enter $director-setup. The user enters the licence only in the private
local file when prompted, never in chat. Let the user review downloads and costs.
Do not claim activation or rendering succeeded. Ask whether they saw the test
film and heard two chimes. If stuck, ask for the last step and a redacted error.
