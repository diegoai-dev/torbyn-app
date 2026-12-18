# Torbyn

**The trust layer for coding agents.**

![Latest version](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=version)

[Español](README.es.md) · [Website](https://torbyn.com/en) · [Request early access](https://torbyn.com/en/acceso-anticipado) · [Daily log](diario/README.md)

> [!IMPORTANT]
> **Torbyn is under construction.** The desktop app exists and is published.
> Blocking dangerous actions and the signed receipt are being built now:
> **you can't use them yet.**

**What Torbyn was before is preserved [here](docs/historia/README.md).**

## Who it's for

People who let coding agents work on their projects and want the speed
without having to take on faith what the agent did.

## The problem

A coding agent can delete files, rewrite history or run a command you would
never have approved. You often find out afterwards, and the only account of
what happened is the agent's own.

## What Torbyn is building

Torbyn decides what an agent may do **before it does it**, and leaves a
**signed, verifiable receipt** of every decision.

When it works, it looks like this:

1. You say what your agents may and may not touch.
2. An agent attempts a dangerous action, including one run through the
   terminal (Bash). Torbyn stops it before anything happens.
3. You see what was attempted and why it was stopped.
4. You keep a receipt that you, or anyone you hand it to, can check for
   tampering.

This is the goal, not a description of today's app.

## What exists today

A Windows desktop app, in early access, that opens your coding agents in one
window. The part of it that already points in this direction:

- **Claude Code:** you reserve paths, and Torbyn blocks its edits to a path
  reserved for someone else.
- **Other tools:** reserved paths are only an instruction; Torbyn warns you
  afterwards if an agent stepped out, when each agent has its own folder
  with git.
- **Not stopped in any tool:** what an agent changes with terminal commands
  (Bash).
- **No receipt yet.**

![The desktop app with four agents. In a Claude Code cell, a notice says an edit to a path reserved for another agent was blocked.](docs/capturas/app-rutas-y-contrato-en.png)

*Demo screenshot of version 0.1.9, not a real session: sample project and
terminals simulated with a stand-in program. The block notice was produced by
Torbyn on a test edit.*

The app is frozen apart from fixes and a visual redesign in progress.
New development goes into blocking and receipts.

## Try the app

The app is in early access: [request it at torbyn.com](https://torbyn.com/en/acceso-anticipado).
Installers and signed updates are distributed from the
[Releases of diegoai-dev/torbyn-releases](https://github.com/diegoai-dev/torbyn-releases/releases/latest);
the latest one includes `SHA256SUMS.txt`.

- Requires 64-bit Windows 11 (Windows 10 not yet tested), the agent tools you
  use (with your own account) and Git for Windows.
- The installer isn't code-signed yet, so Windows may warn you. Check the
  file before opening it with `Get-FileHash <file> -Algorithm SHA256` and
  compare it with `SHA256SUMS.txt`. If it doesn't match, don't open it.
- Your code and your context don't leave your computer for any Torbyn server,
  and Torbyn includes no AI.
- Changes in each version: [changelog](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.md).

## Follow the work

- [Daily log](diario/README.md): what was done and decided, day by day (in
  Spanish, with a one-line summary in English).
- [History](docs/historia/README.md): what changed, and when.

## Contact and legal

<hello@torbyn.com> · [Security policy](SECURITY.md) · All rights reserved, see
[LICENSE](LICENSE).

Claude Code, Codex, Gemini CLI, OpenCode and Droid are trademarks of their
respective owners. Torbyn is an independent product: it is not affiliated
with, endorsed by, or sponsored by them.
