> **Archived.** This is how Torbyn was presented until 2026-12-17. [Current page](../../../README.md).

# Torbyn

**The trust layer for your AI workspace.**

![Latest version](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=version)

[Español](README.es.md) · [Website](https://torbyn.com/en) · [Request early access](https://torbyn.com/en/acceso-anticipado)

![Torbyn with four agents in a grid of terminals. In the cell of the “web” agent, a Claude Code, a notice reads “web tried to edit src/payments/charge.ts (owned by payments): blocked”. All four cells say “Contract: met”; the two Claude Code cells say “Measured”, and the Codex and Gemini CLI cells say “Delivered · not measured” and “Paths: instruction only”. Each terminal shows the text of a stand-in program.](capturas/app-rutas-y-contrato-en.png)

*Demo screenshot, not a real session: a sample project, a `demo@example.com`
account and terminals simulated with a filler program instead of the real
tools. The block notice was produced by Torbyn, on a test edit by the “web”
agent to `src/payments/charge.ts`, a path reserved for “payments”.*

**Contents:** [What it is](#what-it-is) · [How it works](#how-it-works) ·
[What it does](#what-it-does) · [What it doesn't do](#what-it-doesnt-do) ·
[Privacy](#privacy) · [Screenshots](#screenshots) ·
[Installation](#installation) · [Updates](#updates) ·
[FAQ](#frequently-asked-questions) ·
[Contact](#early-access-and-contact)

## What it is

Torbyn is a Windows desktop app that opens your coding agents in real
terminals, all in one window and with the same project context.

It is for people who work with several coding agents at once on the same
project and already use those tools with their own account. Torbyn includes
no AI: each tool signs in with your account, in its own terminal.

With separate terminals, you explain the project to each agent, keep their
folders apart by hand and watch what each one touches. And when several
agents work in the same folder, they overwrite each other: the last one to
write wins.

## How it works

```mermaid
flowchart LR
    P([You])
    subgraph local["On your computer"]
        T["Torbyn"]
        A1["Claude Code"]
        A2["Codex · Gemini CLI<br/>OpenCode · Droid"]
        C[("Each agent's<br/>folder or worktree")]
    end
    subgraph fuera["Outside your computer"]
        S["Each tool's<br/>own service"]
        B["Torbyn server"]
        R["Torbyn's public<br/>releases"]
    end
    P -- "context, paths<br/>and contract" --> T
    T -- "its own<br/>rules file" --> A1
    T -- "AGENTS.md /<br/>GEMINI.md" --> A2
    A1 & A2 --> C
    C -- "git, read on<br/>your computer" --> T
    T -- "changes and contract<br/>per agent" --> P
    A1 & A2 -. "your account" .-> S
    T -. "your Torbyn<br/>account only" .-> B
    T -. "updates" .-> R
```

1. **You create a project**, in a new folder or an existing one, with or
   without git.
2. **You write the context** once: what the project is about and its rules.
3. **You launch the team:** which tools, how many agents of each and where
   each agent works.
4. **You assign paths** to an agent or to yourself, in the launcher or later.
5. **You review** what each agent changed and whether it kept to its
   contract.

## What it does

- **The context, once.** You write it; Torbyn doesn't summarise it and
  captures nothing on its own. It delivers it in the rules file each tool
  reads when it starts, and if you change it, you deliver it to all of them
  with one click.
- **A folder per agent.** In the launcher, each agent chooses where it works:
  the project folder, its own worktree on its own branch, a new folder or an
  existing one. With a repository that already has commits, the first agent
  uses the project folder and the rest get a worktree each, so they don't
  overwrite each other.
- **Reserved paths.** You assign parts of the project to an agent or to
  yourself; for example, `src/payments/` only for the payments agent.
- **Work contract.** Three lists per project: paths reserved for an agent,
  read-only paths and, if you want, the only paths an agent may write in.
  Torbyn checks it with git against the commit the agent's folder had when it
  was launched.
- **Each agent's changes**, file by file.
- **Your Claude Code quota:** how much is left of the five-hour one and the
  weekly one.
- **In English and Spanish**, following Windows or the language you choose.

> [!IMPORTANT]
> **In Claude Code**, reserved paths and the contract are enforced: Torbyn
> blocks the edit, also if the path was assigned after the agent opened. It
> needs Git for Windows.
>
> **In the other tools** they are an instruction, and Torbyn warns you if an
> agent steps out.
>
> **In none of them** is what an agent changes with terminal commands (Bash)
> stopped.

### Tools

| Tool | Where it gets the context | Context | Paths and contract |
|:---|:---|:---|:---|
| Claude Code | Its own rules file | Measured | Enforced |
| Codex | `AGENTS.md` | Delivered · not measured | Instruction |
| OpenCode | `AGENTS.md` | Delivered · not measured | Instruction |
| Droid | `AGENTS.md` | Delivered · not measured | Instruction |
| Gemini CLI | `GEMINI.md` | Delivered · not measured | Instruction |

“Measured” means it was measured that Claude Code uses the delivered
context. With the others, the context is delivered but has not been
measured. Each cell in the app says so in those same words.

Context is only delivered to tools whose rules file is verified in their
official documentation. You can also open a plain terminal, which gets no
context.

### Contract states

| In the cell | What it means |
|:---|:---|
| “Contract: met” | Torbyn checked the agent's changes and none falls outside the contract. |
| “Contract: 1 breach” (or more) | Some changes fall outside the contract. |
| “Contract: not checked” | Torbyn couldn't check it, and says why. |

## What it doesn't do

- It only runs on 64-bit Windows 11 (Windows 10 not yet tested).
- It includes no AI: each tool uses your own account.
- It doesn't stop what an agent changes with terminal commands (Bash).
- Without Git for Windows, paths are not enforced in Claude Code.
- To warn you with the other tools, each agent has to work in its own folder
  with git. If they share a folder, or there is no git, Torbyn can't tell who
  changed what.
- It doesn't put the agents' work together: you do that, with git.

## Privacy

- **Your code, your context and your keys don't leave your computer** for
  any Torbyn server.
- **It doesn't read your terminals**, nor store or send them.
- **No telemetry:** the app carries no analytics or crash reporting.

<details>
<summary>What it connects to, what it stores and how to delete your account</summary>

- **What it connects to.** The app connects to Torbyn only for your account
  (sign in, create the account, see your sessions, sign out and delete the
  account) and to check for updates. Each tool talks to its own service,
  under its own terms.
- **Terminals.** What happens in a terminal goes from the tool to the window
  without Torbyn reading, storing or sending it. There is one exception: the
  cursor position (two numbers, never the text), to know when to remove the
  “Opening…” notice.
- **The website** loads no analytics library.
- **Your keys.** Torbyn doesn't store your tools' keys: each one signs in in
  its own terminal. For Torbyn it stores your session, encrypted with
  Windows' protection, and never your password.
- **Your repository.** Reading it runs nothing from it: to show you the
  changes and check the contract, Torbyn uses git on your computer, without
  running hooks, filters or other programs the repository has configured.
- **What it records** stays on your computer, and only what's needed. For
  example, the Claude Code quota or, when it blocks an edit, the time, the
  tool, the path, its owner and the decision.
- **Deleting your account.** From “Settings”. Your account and its data are
  deleted from the server; your projects are left untouched. Database
  backups may keep that data for a limited time, until they are rotated.
- **Uninstalling.** What Torbyn stores on your computer (your session, your
  project list and your settings) is not deleted: you remove it by hand, by
  deleting Torbyn's data folder from your Windows profile.

</details>

## Screenshots

Same conditions as the screenshot at the top: sample data and terminals
simulated with a filler program. In the app, each tool runs there with your
own account.

| | |
|:---:|:---:|
| ![The welcome screen: the Torbyn logo, “The trust layer for your AI workspace”, and the “Sign in” and “Create account” buttons](capturas/app-bienvenida-en.png) | ![The launcher: four agents, each with its tool, its model, its reserved and allowed paths and where it works; src/payments/ is in “Reserved paths” for “payments”](capturas/app-lanzador-en.png) |
| The welcome screen | The launcher: each agent's tool, model, paths and where it works |
| ![A team of four agents in a grid: two Claude Code marked “Measured”, Codex and Gemini CLI marked “Delivered · not measured”, all with “Contract: met”](capturas/app-equipo-en.png) | ![The context drawer: the project context, the “Team” switch, and src/payments/ in “Assigned paths” for “payments”, with what it covers and what it doesn't](capturas/app-contexto-y-rutas-en.png) |
| A team of four agents, each in its own terminal | The project context and the assigned paths |
| ![The “web” agent's changes: one modified file and one new file, compared with the commit its folder had when it was launched](capturas/app-cambios-en.png) | ![“Settings”, “Terminal” page: “Text size”, “Font”, “Scrollback”, “Cursor style” and “Cursor blink”](capturas/app-ajustes-en.png) |
| What one agent changed, file by file | “Settings”, “Terminal” page |

What each screenshot shows, and how it was made, in
[`capturas/`](capturas/README.md).

## Installation

> [!NOTE]
> The download isn't public. Torbyn is onboarding its first users: request
> early access at <https://torbyn.com/en/acceso-anticipado> and we'll send
> you the installer.

| Requirement | What for |
|:---|:---|
| 64-bit Windows 11 | Windows 10 not yet tested |
| The tools you want to use | Installed and signed in with your account |
| Git for Windows | The worktrees, and reserved paths being enforced in Claude Code |

> [!WARNING]
> The installer isn't code-signed yet, so Windows SmartScreen may warn that
> the publisher is unknown. Check its SHA-256 before opening it; if it
> doesn't match, don't open it and write to us.

1. **Request early access.** We send you the installer,
   `Torbyn-Setup-X.Y.Z.exe`, together with its `SHA256SUMS.txt`.
2. **Check its SHA-256.** In PowerShell, from the folder where you saved it:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   The result must match that file's line in the `SHA256SUMS.txt` you
   received with the installer.
3. **Open it.** If SmartScreen shows “Windows protected your PC” and the
   SHA-256 matches, choose “More info” and then “Run anyway”.
4. **Installing takes one click** and is for your user only. When it
   finishes, Torbyn opens: sign in, or create your account with your email
   and a password.

## Updates

Torbyn updates itself from the releases repository and checks the integrity
and signature of each update before installing it; if either check fails, it
doesn't install it.

What changes in each version: in the
[changelog](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.md).

## Frequently asked questions

<details>
<summary>Does Torbyn include AI?</summary>

No. Each tool uses your own account and signs in in its own terminal.
Torbyn doesn't store their keys.

</details>

<details>
<summary>Does Torbyn see my code or what happens in the terminals?</summary>

No. Your code and your context don't leave your computer for any Torbyn
server, and what happens in a terminal is not read, stored or sent. Details
in [Privacy](#privacy).

</details>

<details>
<summary>What happens if two agents touch the same file?</summary>

If they share a folder, they overwrite each other: the last one to write
wins. That's why, with a repository that already has commits, each agent
works in its own worktree by default. With reserved paths you also decide
which parts each one can touch: in Claude Code they are enforced; in the
other tools they are an instruction.

</details>

<details>
<summary>Do I need git?</summary>

Torbyn opens projects with or without git. Git for Windows is needed for the
worktrees, for reserved paths to be enforced in Claude Code, and for Torbyn
to tell you what each agent changed and whether it kept to its contract.

</details>

<details>
<summary>Why does Windows warn me when installing it?</summary>

Because the installer isn't code-signed yet, and SmartScreen warns that the
publisher is unknown. Check its SHA-256 as explained in
[Installation](#installation) before opening it. Code signing is pending.

</details>

<details>
<summary>Does it run on macOS or Linux?</summary>

No. Today it only runs on 64-bit Windows 11; Windows 10 is not yet tested.

</details>

<details>
<summary>How much does it cost?</summary>

One plan at $30 a month, with no AI included. It can't be bought yet: you'll
be able to when the download opens.

</details>

## Roadmap

A direction, not a commitment to dates.

- **More tools.** Listed on the website as “Coming soon”: Cursor Agent,
  GitHub Copilot, Grok Build, Kimi Code and Amp.
- **Agent mode:** several agents coordinated with each other.
- **Code signing** for the installer.
- **The trust layer:** guarantees around a team of agents, such as restore
  points, review and merge, verification and continuing in another tool.
  Today, assigned paths, the work contract and a folder per agent exist.
  Summary in [`capa-de-confianza.md`](capa-de-confianza.md).

## Early access and contact

| | |
|:---|:---|
| **Access** | Early access: request it at <https://torbyn.com/en/acceso-anticipado> |
| **Modes** | **Code**, the workspace with the agents, is available. **Agent**: “Coming soon” |
| **Price** | One plan at $30 a month, with no AI included. It can't be bought yet: you'll be able to when the download opens. |
| **Contact** | <hello@torbyn.com> · <https://torbyn.com/en> |

## Security

If you find a vulnerability, don't post it in an issue: follow
[SECURITY.md](../../../SECURITY.md).

## Trademarks and legal notices

All rights reserved. See [LICENSE](../../../LICENSE).

Claude Code, Codex, Gemini CLI, OpenCode, Droid, Cursor, GitHub Copilot, Grok
Build, Kimi Code and Amp are trademarks of their respective owners. Torbyn is
an independent product: it is not affiliated with, endorsed by, or sponsored
by them. Names are used only to identify the tools it works with.
