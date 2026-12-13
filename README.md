# Director Mode Starter

Make a timed storyboard in Claude Code or local Codex. No renderer or account is bundled.
The skill contains instructions only and makes no external calls. The host assistant processes
your prompt. Keep private information out of it.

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
