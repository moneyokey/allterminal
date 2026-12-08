# AllTerminal architecture

This document explains how AllTerminal is put together and why. Sections 1 to 5 cover the process model, shared sessions, upgrades, usage-limit failover and verification.

## 1. Process model

Each machine runs a host and a gateway.

The host creates and keeps the pseudo-terminals. On Windows these are ConPTY sessions and on macOS they are tmux sessions. Agents run inside them, so the host is treated as something that must stay up for as long as any session is alive.

The gateway serves the web app and the API, and it relays requests to other machines. It can restart at any time. Because of this split, almost all day-to-day changes go out without touching a running agent.

The only public entrance runs on an always-on server. It is reachable only inside a private network. It forwards each request to the first machine in an ordered list that answers. The Windows PC is first on that list, and a Mac takes over when the PC is off.

```mermaid
flowchart TB
  subgraph Entrance[Always-on server]
    E[Reverse proxy, private network only]
  end
  subgraph Win[Windows PC]
    GW[Gateway] --> HW[Host]
    HW --> A1[Agent sessions in ConPTY]
  end
  subgraph Mac[Mac]
    GM[Gateway] --> HM[Host]
    HM --> A2[Agent sessions in tmux]
  end
  E --> GW
  E -.fallback.-> GM
  GW <-.relay.-> GM
```

## 2. One session, many screens

A phone and a desk can watch the same terminal at the same moment. Both attach over WebSocket to the host that owns it, and both see the same output stream.

Screen size is the hard part. A phone fits about 50 columns and a desktop over 200, and two clients resizing the same terminal can fight forever. The rule is that whoever types takes the size. When the desktop widens the terminal, the phone shows it scaled down and doesn't answer back. The moment someone types on the phone, the terminal switches to the phone's width and stays there until the desktop is used again.

A dropped connection reattaches to the same terminal, and anything typed in the input box but not yet sent is kept. Switching to a different terminal clears it.

## 3. Upgrading without killing agents

```mermaid
sequenceDiagram
  participant G as Gateway
  participant O as Old host
  participant N as New host
  Note over N: Started next to the old host
  G->>N: New sessions go here
  O-->>G: Existing sessions keep running
  Note over O: Exits after its last session ends
```

The gateway reads an ordered list of hosts. To upgrade, a new host starts on a new port and is placed first in that list. Then the gateway restarts while the old host keeps running. Existing sessions stay on the old host until they end on their own.

## 4. Usage-limit failover

```mermaid
sequenceDiagram
  participant A as Agent window
  participant T as AllTerminal
  participant Q as Account quota
  A->>T: Stops on a usage-limit screen
  T->>Q: Which account still has quota?
  Q-->>T: Account ranked first with quota left
  T->>A: Restart the same conversation under that account
  T->>A: Type "continue"
```

The person can set the order of accounts and pin a window so it never moves. Automatic switching can be turned off in settings.

## 5. Verification

A change counts as done only after it passes on the real thing.

An hourly job runs a phone-sized browser through the main paths. It opens the list and starts a shell. It types Korean and deletes an emoji. It stops a command with Ctrl+C and recalls the previous one. Then it copies text and reloads the page to confirm nothing was lost. Every failure a person actually hits in daily use is logged with the moment it happened, and the target is zero a day. Screen changes are checked on a real iPhone and in Safari on an iOS simulator before release.

| Target | Goal |
|---|---|
| Session list after opening the link | within 3 s at p95 |
| Typed key reaches the screen | median 0.1 s |
| New terminal attaches | within 5 s |
| Reconnect returns to the same terminal | within 3 s, no reload |
| Ctrl+C stops the command | every time |
| Failures a person hits | zero a day |
