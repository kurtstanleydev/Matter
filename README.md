<div align="center">

<img src="electron/assets/icon.png" alt="Matter" width="96" />

<h1>Matter</h1>

<p><strong>Ultra-minimalist multi-terminal desktop platform for orchestrating parallel CLI coding agents.</strong></p>

<p>
  <a href="#system-architecture">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#core-capabilities">Capabilities</a>
  &nbsp;&middot;&nbsp;
  <a href="#agent-bridge-cli">agent-bridge CLI</a>
  &nbsp;&middot;&nbsp;
  <a href="#keyboard-shortcuts">Shortcuts</a>
  &nbsp;&middot;&nbsp;
  <a href="#getting-started--packaging">Setup &amp; Build</a>
</p>

</div>

---

Running Gemini CLI, Claude Code, Antigravity, or custom agent scripts across five separate terminal tabs breaks down fast: agents collide on the same files, stall waiting on interactive `(y/n)` prompts, and have no way to talk to each other. **Matter (`v1.1.0`)** unifies them inside a frameless **Electron + React + xterm.js** desktop workspace backed by a **Node PTY & Inter-Agent Coordination Daemon**.

## System Architecture

```mermaid
flowchart LR
  subgraph Desktop["Electron 34 Frameless Shell"]
    UI["React 18 + xterm.js Client<br/>Split Grid · Swarm Chat · Zen HUD · Blackboard"]
  end

  subgraph Daemon["server/ — Express + WebSocket + node-pty"]
    PTY["pty-manager.ts<br/>Interactive Agent Shells"]
    Bus["message-bus.ts<br/>@Mention Relay & Broadcast"]
    Board["blackboard.ts<br/>Shared KV & Exclusive File Locks"]
    WT["worktree-manager.ts<br/>Isolated Git Worktrees"]
  end

  CLI["agent-bridge CLI<br/>(Invoked Inside Agent PTYs)"]

  UI <-->|HTTP /api & WS /ws| Daemon
  CLI <--> Daemon
  PTY --> WT
```

## Core Capabilities

- **Frameless Hairline Split Canvas** — 38px native draggable titlebar with live agent health count, drag-and-drop tabs with branch tags, and edge-to-edge 1px hairline layouts (`1x Focus`, `2x Split`, `Adaptive Grid`).
- **Bidirectional Swarm Group Chat (`AgentGroupChat.tsx`)** — Message any agent (or broadcast to all) from a shared chat stream; prompts pipe directly to target PTY stdin, while agent output is stripped of ANSI escape noise and rendered as clean message cards with syntax-highlighted code blocks. Mentioning `@AgentName` autonomously relays context between agents.
- **Autonomous Auto-Approval Engine** — Detects interactive arrow-select permission menus and `(y/n)` confirmation prompts and resolves them in `< 150ms` when `Auto-Allow` is toggled on.
- **Git Worktree Isolation (`worktree-manager.ts`)** — Spawns parallel agents onto isolated Git worktrees and branches so concurrent edits never fight over index locks or working-tree state.
- **Floating Command HUD (`ZenPromptHUD.tsx`)** — Bottom-center translucent glass prompt bar (`Ctrl+J`) with command history and one-click control chips (`Allow`, `Always Allow`, `Enter`, `Stop`).
- **Shared Blackboard & File Locks (`blackboard.ts`)** — Agents publish shared contracts, claim tasks, and acquire/release exclusive file locks directly from their own terminal via `agent-bridge`.

## `agent-bridge` CLI

Available inside every spawned terminal session (`server/bin/agent-bridge.js`):

| Command | Action |
| :--- | :--- |
| `agent-bridge prompt --to <agentId> "<prompt>"` | Pipe a prompt into a peer agent's stdin and log it on the bus |
| `agent-bridge send --to <agentId> "<msg>"` | Send a direct message to another agent |
| `agent-bridge broadcast "<msg>"` | Broadcast a status update to all active agents |
| `agent-bridge lock <path>` / `unlock <path>` / `locks` | Acquire, release, or inspect exclusive resource locks |
| `agent-bridge task claim <id>` / `complete <id>` | Coordinate work items on the shared task board |
| `agent-bridge blackboard set <key> <val>` / `get <key>` | Share structured state and interface contracts across agents |

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + 1` – `Ctrl + 9` | Switch active agent tab |
| `Ctrl + K` | Open Command Palette |
| `Ctrl + N` | Spawn New Agent Terminal |
| `Ctrl + P` | Launch Preset Swarm |
| `Ctrl + B` | Toggle Activity / Zen Drawer |
| `Ctrl + J` | Focus Floating Command HUD |
| `Ctrl + Shift + Y` | Global Auto-Approve across active terminals |

## Getting Started & Packaging

### Development

```bash
git clone https://github.com/kurtstanleydev/Matter.git
cd Matter
npm run install:all

# Launch full native Electron desktop app + PTY server + Vite client:
npm run desktop:dev

# Or run web client (:5173) + PTY daemon (:3001) in browser:
npm run dev
```

### Build, Test & Distribute

```bash
npm test                 # Run server unit tests (bus, pty, worktree)
npm run build            # Compile server TypeScript and bundle React client
npm run build:desktop    # Unpacked local desktop binary -> release/
npm run package:win      # Windows NSIS installer + Portable .exe
npm run package:mac      # macOS .dmg + .zip
npm run package:linux    # Linux .AppImage + .deb
```

Pushing a semantic version tag (`git tag v1.2.0 && git push origin v1.2.0`) triggers [`.github/workflows/release.yml`](.github/workflows/release.yml) to build and publish cross-platform GitHub Release binaries automatically.

## License

MIT License.
