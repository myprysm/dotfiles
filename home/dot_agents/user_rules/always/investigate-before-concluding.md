# Investigate before concluding

When a tool, a launch or a build breaks, investigate before you state a cause or propose a bug report. In this order:

1. Read the changelogs of every tool in the chain (e.g. Claude Code, then Orca) for the versions in use.
2. Search the public issues of those tools for the exact error message.
3. Only then inspect binaries, configs and files, looking for what those sources point at.

Propose a bug report only once the cause is shown, and only after checking it is not already reported.

Why: on 2026-12-21 an Orca launch of Claude Code was refused. The agent guessed at folder trust, offered a bug report, then dug through binaries at random. The cause, a stray `~/Library/Application\ Support` folder, was a known Claude Code issue (anthropics/claude-code#118583) that the issue search found at once.
