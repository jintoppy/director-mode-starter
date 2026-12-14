# Director Mode Starter

**An owl thinks the moon fell into a pond. What’s your opening shot?**

Start on the owl and it’s a cute story. Start underwater, with a silver moon breaking into ripples, and you’ve got a mystery.

[**▶ Watch the 30-second mystery on the Director Mode website**](https://director-mode-fawn.vercel.app/?film=moon)

The film was made with the paid desktop edition. **Starter is free** and helps you decide what goes on screen, second by second, in Claude Code or local Codex.

## Try directing the first six seconds

> Make a 30-second vertical bedtime mystery about an owl who thinks the moon fell into a pond. Hide the sky until the last shot. Tell the story without dialogue.

One way to open it

| Time | What we see | What we hear |
| --- | --- | --- |
| 0–2s | A perfect silver circle floats in black water. | One drop. |
| 2–4s | The circle shatters. Two wide eyes appear in the ripples. | A startled hoot. |
| 4–6s | A tiny wing tries to scoop the pieces back together. | A splash, then silence. |

Now ask, **“Keep the same shots, but make it funny.”** Compare the timing and sound cues. That’s a quick way to test two openings before you animate, shoot or edit anything.

Use the same approach for a Reel, a product launch or a short film. [Explore the film gallery](https://director-mode-fawn.vercel.app/) · [Desktop setup guide](https://director-mode-fawn.vercel.app/start.html)

## What runs here

No renderer or account is bundled.
The skill contains instructions only and makes no external calls. The host assistant processes
your prompt. Keep private information out of it.

## Install from GitHub

For Claude Code, start from a folder where you can keep the checkout.

    git clone --depth=1 https://github.com/jintoppy/director-mode-starter.git
    cd director-mode-starter
    claude plugin install director-mode-starter --marketplace ./

For local Codex with its CLI installed, the marketplace can be added directly.

    codex plugin marketplace add jintoppy/director-mode-starter
    codex plugin add director-mode-starter@director-mode-community

## Install from an existing checkout

From this marketplace folder, use the commands for your client.

Claude Code with marketplace support

    claude plugin install director-mode-starter --marketplace ./

For older Claude Code versions

    claude plugin marketplace add ./
    claude plugin install director-mode-starter@director-mode-community

Codex CLI

    codex plugin marketplace add .
    codex plugin add director-mode-starter@director-mode-community

Restart the client and start a new session. In Claude Code use
`/director-mode-starter:director-storyboard`. In local Codex use `$director-storyboard`.

Try asking for a 30-second vertical story about a night owl mistaking a reflection
for the moon. Check the timestamps, captions and spoken lines before production.


## Setup help

Ask "Set up Director Mode" for step-by-step help with an existing desktop copy.
In Claude Code use `/director-mode-starter:director-setup-help` or in Codex use
`$director-setup-help`. This guide answers in chat. It cannot install software,
access files, collect keys or activate a licence. Keep your licence out of chat.
Storyboarding works independently without a desktop copy.

## Free use

Use Starter free of charge for personal and client projects. You can sell or share your finished work. To share the plugin, send the [official repository link](https://github.com/jintoppy/director-mode-starter). The [licence](plugins/director-mode-starter/LICENSE) prohibits redistributing or reselling the plugin itself.
