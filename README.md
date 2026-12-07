# Torbyn

**The trust layer for your AI workspace.**

![Latest version](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=version)

[Español](README.es.md) · [Website](https://torbyn.com/en) · [Request early access](https://torbyn.com/en/acceso-anticipado)

![Four agents in Torbyn: Claude Code blocked an edit in another agent's path, and every cell shows its contract](docs/capturas/app-rutas-y-contrato-en.png)

## What it is and who it's for

Torbyn is a Windows desktop app that opens your coding agents (Claude Code,
Codex, Gemini CLI, OpenCode and Droid) in real terminals, all in one window
and with the same project context. It is for people who work with several
coding agents at once on the same project and already use those tools with
their own account. Torbyn includes no AI.

## What it does

```mermaid
flowchart LR
    P([You]) -- "context, paths<br/>and contract" --> T["Torbyn<br/>(desktop app, on your computer)"]
    T -- "its own rules file" --> A1["Claude Code"]
    T -- "AGENTS.md / GEMINI.md" --> A2["Codex · Gemini CLI<br/>OpenCode · Droid"]
    A1 --> C1[("its folder<br/>or its worktree")]
    A2 --> C2[("its folder<br/>or its worktree")]
    C1 & C2 -- "git, read on your computer" --> V["Changes and contract<br/>per agent"]
    V --> P
    A1 & A2 -. "your account" .-> S["each tool's<br/>own service"]
    T -. "your Torbyn account only" .-> B["Torbyn server"]
    T -. "signed updates" .-> R["Torbyn's public releases"]
```

- **The context, once.** You write it (Torbyn doesn't summarise it and
  captures nothing on its own), and Torbyn delivers it in the rules file each
  tool reads when it starts: Claude Code in its own file; Codex, OpenCode and
  Droid in `AGENTS.md`; Gemini CLI in `GEMINI.md`. With Claude Code it was
  measured that it uses it, and its cell says **“Measured”**; with the others
  it is delivered but not measured, and the cell says **“Delivered · not
  measured”**.
- **A folder per agent.** In the launcher, each agent chooses where it works:
  the project folder, its own worktree on its own branch, a new folder or an
  existing one. With a repository that already has commits, the first agent
  uses the project folder and the rest get a worktree each, so they don't
  overwrite each other.
- **Reserved paths.** You assign parts of the project to an agent or to
  yourself, for example `src/payments/` only for the payments agent.
  - **In Claude Code they are enforced:** Torbyn stops an agent from editing
    what belongs to another, also if the path was assigned after it opened.
    It needs Git for Windows.
  - **In the other tools they are an instruction:** the agent is told, and
    Torbyn warns you if it steps out.
- **Work contract.** Three lists per project: paths reserved for an agent,
  read-only paths and, if you want, the only paths an agent may write in. In
  Claude Code it is enforced; in the other tools it is delivered as an
  instruction. Each cell says **“Contract: met”**, **“Contract: 1 breach”**
  (or more) or **“Contract: not checked”** with the reason, checked with git
  against the commit the agent's folder had when it was launched.
- **Each agent's changes**, file by file. Putting several agents' work
  together is up to you, with git.
- **Your Claude Code quota**: how much is left of the five-hour one and the
  weekly one.
- **In English and Spanish**, following Windows or the language you choose.

### What it doesn't do

- It only runs on 64-bit Windows 11 (Windows 10 not yet tested).
- It includes no AI: each tool uses your own account and signs in in its own
  terminal.
- What an agent changes with terminal commands (Bash) is not stopped.
- To warn you with the other tools, each agent has to work in its own folder
  with git. If they share a folder, or there is no git, Torbyn can't tell who
  changed what.
- It doesn't put the agents' work together.

### Privacy by design

- **Your code, your context and your keys don't leave your computer for any
  Torbyn server.** The app connects to Torbyn only for your account (sign
  in, create the account, see your sessions, sign out and delete the
  account) and to check for updates. Each tool talks to its own service,
  under its own terms.
- **It doesn't read your terminals.** What happens in a terminal goes from
  the tool to the window without Torbyn reading, storing or sending it. There
  is one exception: the cursor position (two numbers, never the text), to
  know when to remove the “Opening…” notice.
- **No telemetry.** The app carries no analytics or crash reporting, and the
  website loads no analytics library.
- **It doesn't store your tools' keys.** For Torbyn it stores your session,
  encrypted with Windows' protection, and never your password.
- **Reading your repository runs nothing from it.** To show you the changes
  and check the contract, Torbyn uses git on your computer, without running
  hooks, filters or other programs the repository has configured.
- **What it records stays on your computer, and only what's needed.** For
  example, the Claude Code quota or, when it blocks an edit, the time, the
  tool, the path, its owner and the decision.
- **You can delete your account** from “Settings”. Your account and its data
  are deleted from the server; your projects are left untouched.
  - Database backups may keep that data for a limited time, until they are
    rotated.
  - What Torbyn stores on your computer (your session, your project list and
    your settings) **is not deleted when you uninstall**: you remove it by
    hand, by deleting Torbyn's data folder from your Windows profile.

### Screenshots

Screenshots of the desktop app with sample data: a test project (an online
store) made only for these screenshots, and a `demo@example.com` account. The
terminals run a stand-in program instead of the real tools, and say so on
screen; in the app, each tool runs there with your own account.

| | |
|---|---|
| ![The welcome screen: the Torbyn logo, “The trust layer for your AI workspace”, and the “Sign in” and “Create account” buttons](docs/capturas/app-bienvenida-en.png) | ![The launcher: four agents, each with its tool, its model, its reserved and allowed paths and where it works; src/payments/ is in “Reserved paths” for “payments”](docs/capturas/app-lanzador-en.png) |
| The welcome screen | The launcher: each agent with its tool, its model, its paths and where it works |
| ![A team of four agents in a grid: two Claude Code marked “Measured”, Codex and Gemini CLI marked “Delivered · not measured”, all with “Contract: met”](docs/capturas/app-equipo-en.png) | ![The context drawer: the project context, the “Team” switch, and src/payments/ in “Assigned paths” for “payments”, with what it covers and what it doesn't](docs/capturas/app-contexto-y-rutas-en.png) |
| A team of four agents, each in its own terminal | The project context and the assigned paths |
| ![The “web” agent's changes: one modified file and one new file, compared with the commit its folder had when it was launched](docs/capturas/app-cambios-en.png) | ![“Settings”, “Terminal” page: “Text size”, “Font”, “Scrollback”, “Cursor style” and “Cursor blink”](docs/capturas/app-ajustes-en.png) |
| What one agent changed, file by file | “Settings” |

The screenshot at the top shows the same team after the “web” agent, a
Claude Code, tried to edit `src/payments/charge.ts`, which belongs to
“payments”: Torbyn blocked it. More screenshots in
[`docs/capturas/`](docs/capturas/README.md).

## Installation

**Requirements:** 64-bit Windows 11 (Windows 10 not yet tested); the tools
you want to use, installed and signed in with your account; and Git for
Windows, for the worktrees and for reserved paths to be enforced in Claude
Code.

1. **Request early access** at <https://torbyn.com/en/acceso-anticipado>. The
   download isn't public: we send you the installer,
   `Torbyn-Setup-X.Y.Z.exe`, together with its `SHA256SUMS.txt`.
2. **Check its SHA-256** before opening it. In PowerShell, from the folder
   where you saved it:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   The result must match that file's line in the `SHA256SUMS.txt` you
   received with the installer. If it doesn't match, don't open it and
   write to us.
3. **Open it.** The installer isn't code-signed yet, so Windows SmartScreen
   may show “Windows protected your PC”. If the SHA-256 matches, choose “More
   info” and then “Run anyway”.
4. **Installing takes one click** and is for your user only. When it
   finishes, Torbyn opens: sign in, or create your account with your email
   and a password.

## Updates

Torbyn updates itself from the releases repository and checks the integrity
and signature of each update before installing it; if either check fails, it
doesn’t install it.

What changes in each version: [changelog](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.md).

## Early access and contact

- **Access:** Torbyn is onboarding its first users. Request early access at
  <https://torbyn.com/en/acceso-anticipado> and we'll send you the installer.
- **Modes:** **Code**, the workspace with the agents, is available; **Agent**
  and **Chat** are marked “Coming soon”.
- **Price:** a single plan at $30 a month, with no AI included. It can't be
  bought yet: you'll be able to when the download opens.
- **Contact:** <hello@torbyn.com> · <https://torbyn.com/en>

### Roadmap

A direction, not a commitment to dates.

- **More tools.** Listed on the website as “Coming soon”: Cursor Agent,
  GitHub Copilot, Grok Build, Kimi Code and Amp.
- **Agent mode:** several agents coordinated with each other.
- **Chat mode:** talk to your tool without opening a terminal.
- **Code signing** for the installer.
- **The trust layer:** guarantees around a team of agents. Restore points,
  review and merge, verification and continuing in another tool. Today,
  assigned paths, the work contract and a folder per agent exist. Summary in
  [`docs/capa-de-confianza.md`](docs/capa-de-confianza.md).

## Security

If you find a vulnerability, don't post it in an issue: follow
[SECURITY.md](SECURITY.md).

## Trademarks and legal notices

All rights reserved. See [LICENSE](LICENSE).

Claude Code, Codex, Gemini CLI, OpenCode, Droid, Cursor, GitHub Copilot, Grok
Build, Kimi Code and Amp are trademarks of their respective owners. Torbyn is
an independent product: it is not affiliated with, endorsed by, or sponsored
by them. Names are used only to identify the tools it works with.
