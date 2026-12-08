# AllTerminal

One private link that opens every live terminal on every machine I own. I built it so I could answer my AI coding agents from my phone.

<p align="center">
  <img src="docs/demo.gif" width="300" alt="Phone: session list, starting a Claude Code session on the Windows PC, and the agent's reply">
</p>

The recording above is made from real screens of the end-to-end phone test, run on 8 December 2026 at phone size. It opens the session list, starts Claude Code on the Windows PC, sends a prompt, and gets the reply about 30 seconds later. Internal counts and file paths are blurred.

## The problem

I keep many agents running at once (Claude Code, Codex, Devin, OpenCode and a local Qwen) on a Windows PC and three Macs. They stop to ask for approval, finish a task, or hit a usage limit, usually when I'm away from the desk. Remote desktop on a phone is unusable for this.

## How it works

Each machine runs two processes. The host owns the terminals (ConPTY on Windows, tmux on macOS) and is never restarted, because restarting it would kill every agent inside. The gateway serves the web app and the API and relays requests to other machines, and it can restart at any time. An always-on server holds the single entrance and forwards to whichever machine is up.

```mermaid
flowchart LR
  P[Phone] --> E[Single entrance on an always-on server]
  L[Laptop] --> E
  D[Desktop app] --> E
  E --> GW[Gateway on the Windows PC]
  E -.if the PC is off.-> GM[Gateway on a Mac]
  GW --> HW[Host: ConPTY terminals]
  GM --> HM[Host: tmux terminals]
```

Upgrading the host means starting a new one next to it. New sessions go to the new host, and the old one exits only after its last session ends. When an agent stops on a usage limit, AllTerminal restarts the same conversation under an account that still has quota and types "continue" for me. The full design, with sequence diagrams for both, is in [docs/architecture.md](docs/architecture.md).

<p align="center">
  <img src="docs/new-session.png" width="260" alt="New session screen: pick a machine, an agent and a model">
</p>

## Measured

An hourly job drives a phone-sized browser through the main paths. These numbers come from its log for 1 to 8 December 2026.

| Check | Result |
|---|---|
| Ctrl+C stops a running command | 119 of 119 runs |
| Korean input arrives intact | 116 of 119 runs |
| Typed key appears on screen, median | 48 ms |
| Session list on first open | 2.0 s median, 6.5 s at p95 |
| Minutes the PC was unreachable, 1 to 7 Dec | 37 of 10,080 |

My target for the first open is 3 seconds at p95, and it is still missing that. Releases are also checked on a real iPhone and in Safari on an iOS simulator.

The project started on 18 September 2026. It has 1,992 commits, about 166 a week over the last twelve weeks, and 497 test files. I use it every day. The source is private for now.
