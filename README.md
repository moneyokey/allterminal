# AllTerminal

One private link that opens every live terminal on every machine I own. I built it so I could answer my AI coding agents from my phone.

<p align="center">
  <img src="docs/demo.gif" width="300" alt="Phone screens from the session list to an agent reply">
</p>

The recording above is made from real screens of the full phone test, run on 8 December 2026 at phone size. It starts Claude Code on the Windows PC from the phone and sends a prompt. The reply comes back about 30 seconds later. Internal counts and file paths are blurred.

## The problem

I keep many agents running at once (Claude Code, Codex, Devin, OpenCode and a local Qwen) on a Windows PC and three Macs. They often stop and wait for me while I'm away from the desk. Remote desktop on a phone is unusable for this.

## How it works

Each machine runs two processes. The host creates and keeps the terminals (ConPTY on Windows, tmux on macOS) and is never restarted, because restarting it would kill every agent inside. The gateway serves the web app and the API and relays requests to other machines, and it can restart at any time. The one entrance runs on an always-on server and forwards to whichever machine is up.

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

## Scorecard

AllTerminal has to pass eight checks before I sell it. I wrote the goals before measuring, and a check passes only if it holds for 7 days in a row. Most results come from an hourly job that runs a phone-sized browser through the main paths. G7 comes from the failure log the app writes during real use, and G8 from a daily chat test that runs the whole path from phone to agent. Window: 1 to 7 December 2026.

| | Check | Goal | Result | Status |
|---|---|---|---|---|
| G1 | Session list after opening the link | 95% within 3 s | 133 of 161 within 3 s (median 2.0 s, p95 6.5 s) | not yet |
| G2 | Typed key reaches the screen | median 0.1 s, none over 1.5 s | median 48 ms, but 87 of 9,072 keys took over 1 s | not yet |
| G3 | New terminal attaches | within 5 s | 114 of 114 | pass |
| G4 | Reconnect returns to the same terminal | within 3 s, no reload | 112 of 114 within 3 s, never reloaded | not yet |
| G5 | Ctrl+C stops the command | every time | 114 of 114 | pass |
| G6 | Korean, emoji delete, history, copy | every time | Korean 111 of 114, the other three 114 of 114 | not yet |
| G7 | Failures a person actually hits | zero a day | 693 in 7 days. The largest group, 244, is the Mac app failing to reach the server | not yet |
| G8 | Agent chat round trip from the phone | reply arrives | 5 of 5 daily runs, reply in 7 to 24 s | pass |

Three of eight pass. The slow first opens in G1 happen when the PC is busy and the gateway's event loop stalls for a few seconds, so that is what I am fixing now. The largest G7 group is the Mac app failing to reach the server, and I have not confirmed why yet. Over the same week the PC was unreachable for 37 of 10,080 minutes. Screen changes are also checked on a real iPhone and in Safari on an iOS simulator before release.

## Still moving

AllTerminal changes every day because I use it every day. Anything that gets in my way on the phone is logged with a screenshot, and most of those are fixed in the same week.

| Week (2026) | Commits |
|---|---|
| 2 to 8 Nov | 93 |
| 9 to 15 Nov | 123 |
| 16 to 22 Nov | 190 |
| 23 to 29 Nov | 264 |
| 30 Nov to 6 Dec | 197 |

The biggest change in the two weeks to 8 December was account failover. A window that stops on a usage limit now moves to an account with quota left and keeps going, and I can move every open window to another account in one step. Pins and names now follow a conversation when the agent clears or forks it, so the list no longer shows a ghost copy.

The phone got most of the rest. A long press now selects text the way iOS does. The session list answers "not modified" when nothing changed; before that, an idle phone downloaded 4.3 MB every 15 seconds. A new check renders the same live list at four screen sizes and scores each one.

The project started on 18 September 2026. It has 1,992 commits, about 166 a week over the last twelve weeks (counted on 8 December), and 497 test files. I use it every day. The source is private for now.

Text and images © 2026 OddLab. All rights reserved.
