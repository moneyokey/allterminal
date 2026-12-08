# AllTerminal (올터미널)

**One link to every terminal on every machine I own, so I can run my AI coding agents from my phone.**

I work with several AI coding agents at once (Claude Code, Codex, Devin, OpenCode, a local Qwen) across a Windows PC and a few Macs. AllTerminal lets me open any of those live terminal sessions from a phone, a laptop or a tablet, and keep working in the *same* process. I can read the agent's output, answer its permission prompts, type the next instruction, interrupt it, or switch to another machine's window. The work doesn't move: the processes keep running where they are, and the screen follows me.

<p align="center">
  <img src="docs/phone.png" width="300" alt="AllTerminal on a phone: sessions grouped by project, with agent, model and status per session">
  &nbsp;
  <img src="docs/desktop.png" width="520" alt="AllTerminal on desktop: the same session list next to the terminal pane">
</p>

## Why another remote-agent tool

There are good open-source tools for driving one coding agent from a phone. My problem was different: I run many agents at once, on Windows and macOS, across several accounts that hit usage limits during the day. AllTerminal is built around that:

1. **Windows and Mac in one list behind one address.** Native Windows ConPTY sessions and macOS tmux sessions show up side by side, and the entrance falls back to another machine when one is off.
2. **Usage-limit failover that keeps the conversation.** When an agent window stops on a usage limit, it moves to an account with quota left and continues the same conversation, including typing "continue" for me.
3. **Upgrades never kill a running agent.** The process that owns the terminals is replaced by draining it, never by restarting it.
4. **Judged by real failures, not demos.** Every failure a person actually hit is logged, the target is zero a day, and releases are checked on a real iPhone.

## Shipping pace

| | |
|---|---|
| First commit | 18 Sep 2026 |
| Commits | 1,992 (about 166 a week over the last 12 weeks) |
| Test files | 497 |
| Used daily | since September 2026 |

## What it does

- **Same terminal, not a copy.** It attaches to the real PTY (tmux on macOS, ConPTY on Windows), so what I type on the phone goes into the process my desktop is running, and both screens stay in sync.
- **Every machine behind one address.** A single entrance proxies to whichever machine owns a session, and falls back to another machine when one is off. There is no per-device URL to remember.
- **Built for agents, not just shells.** Each session shows which agent, model and account it runs, and whether it is working, waiting for approval, finished, or blocked on a usage limit. When an account hits its limit, the session can move to another account and continue the same conversation.
- **Phone-first input.** Korean IME composition, voice input, swipe-up history drawn by the real terminal renderer, Ctrl+C and arrow keys from a touch keyboard.
- **Installable.** A PWA on the phone (push notifications for "approval needed" and "agent replied") and a small Tauri desktop app with a tray badge and a global shortcut.

## How it is built

```mermaid
flowchart LR
  subgraph Clients
    P[Phone PWA]
    L[Laptop browser]
    D[Desktop app - Tauri]
  end
  P & L & D -->|HTTPS + WebSocket, private network only| E[Single entrance<br/>reverse proxy on an always-on server]
  E --> G1[Gateway - Windows PC]
  E -.fallback.-> G2[Gateway - Mac]
  G1 --> H1[Host: owns PTYs<br/>ConPTY sessions]
  G2 --> H2[Host: owns PTYs<br/>tmux sessions]
  H1 --> A1[Claude Code / Codex / Devin / OpenCode]
  H2 --> A2[Claude Code / Codex / local Qwen]
```

- **Host and gateway are separate processes.** The host owns the PTYs and is never restarted, because restarting it would kill every running agent. The gateway serves the UI, the API and cross-machine relaying, and can be restarted at any time.
- **Upgrades without killing sessions.** A new host starts next to the old one. New sessions go to the new host, and the old one drains and exits only after its last session ends.
- **Private by default.** It is reachable only inside my private network (Tailscale). Access keys stay in each device's app storage, never in links that get shared or in the repository.
- **Stack.** Python (aiohttp) for the host and gateway, xterm.js for the front end, and Tauri 2 for the desktop app.

## How I measure "it works"

I don't call a change done until it passes on the real thing, not just in unit tests:

| Gate | Target |
|---|---|
| Open the link, the session list appears | within 3 s |
| A typed key shows on screen | median 0.1 s |
| A new window attaches | within 5 s |
| Reconnect after a drop lands in the same window | within 3 s, no reload |
| Ctrl+C interrupts | every time |
| Korean, emoji, arrows, copy | every time |
| Agent chat round trip from a phone | reply arrives |

An hourly health check drives a phone-sized browser through these steps. Releases are also checked on a real iPhone and an iOS simulator (real Safari), and every failure a person actually hit is logged and counted toward a daily target of zero.

## Status

The source is private for now, and this repository describes the project.

## Next, with Grok

AllTerminal already treats agents as interchangeable lanes: a session can be started with any agent, and a conversation can continue in a different one. Next I want to add Grok Build as a first-class lane, so it can run side by side with the others and pick up a task when another agent hits its usage limit.
