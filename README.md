<div align="center">

<img src="electron/assets/icon.png" alt="Matter" width="92" />

<h1>Matter</h1>

<p><em>A frameless war room for running parallel CLI coding agents side by side — with Git worktree isolation, live swarm chat, and a shared blackboard.</em></p>

<p>
  <a href="#the-four-war-room-primitives">Primitives</a>
  &nbsp;&middot;&nbsp;
  <a href="#daemon--desktop-architecture">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#agent-bridge-cli">agent-bridge CLI</a>
  &nbsp;&middot;&nbsp;
  <a href="#keyboard-shortcuts">Shortcuts</a>
  &nbsp;&middot;&nbsp;
  <a href="#run--package">Run &amp; Package</a>
</p>

</div>

```text
┌───────────────────────────────────────────────────────────────────────────────┐
│  MATTER   [ ● Gemini · wt/auth ]  [ ● Claude · wt/api ]   ● 2 Online   ⚡Auto │
├───────────────────────────────────────┬───────────────────────────────────────┤
│  $ gemini --yolo                      │  SWARM CHAT                           │
│  > Implementing JWT refresh guard...  │  You     : @Claude sync /api/auth DTO │
│  > Locked src/auth/tokens.ts          │  Claude  : Received. Updating schema. │
│  > @Claude auth payload contract set  │  Gemini  : Posted contract to board.  │
├───────────────────────────────────────┴───────────────────────────────────────┤
│  HUD (Ctrl+J) >  [ Allow (1) ]  [ Always (2) ]  [ Enter ]  [ Stop ]    Send   │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

Juggling Gemini CLI, Claude Code, Antigravity, and custom scripts across loose terminal windows falls apart the moment two agents edit the same file or stall on an interactive `(y/n)` menu. **Matter (`v1.1.0`)** wraps them in an ultra-minimalist **Electron 34 + React 18 + xterm.js** desktop canvas powered by an Express/WebSocket **`node-pty`** coordination daemon.

## The Four War-Room Primitives

1. **Zero-Collision Git Worktrees (`worktree-manager.ts`)** — Spawn each agent inside its own isolated Git worktree and branch so parallel edits never trigger index locks or clobber each other's changes.
2. **Bidirectional Swarm Group Chat (`AgentGroupChat.tsx`)** — Talk to one agent or broadcast to the entire room. Your prompts pipe straight into target PTY stdin, while raw terminal output is stripped of ANSI escape clutter and rendered as clean message cards with copyable code blocks. Mention `@AgentName` and Matter relays between agents autonomously.
3. **Sub-150ms Auto-Approval & Floating HUD (`ZenPromptHUD.tsx`)** — Toggle `Auto-Allow` to resolve interactive arrow-select permission menus and `(y/n)` prompts automatically, or drive terminals from the bottom-center glass HUD (`Ctrl+J`) with command history and one-click control chips.
4. **Shared Blackboard & File Locks (`blackboard.ts`)** — Agents coordinate contracts, claim tasks, and acquire/release exclusive file locks directly from inside their own shell via `agent-bridge`.

## Daemon & Desktop Architecture

```mermaid
flowchart LR
  Shell["Electron 34 Frameless App<br/>React 18 · xterm.js · Split Grid · Swarm Chat"]
  subgraph Daemon["server/ — Express + WebSocket + node-pty"]
    PTY["pty-manager.ts<br/>Interactive Agent PTYs"]
    Bus["message-bus.ts<br/>@Mention Relay & Broadcast"]
    Board["blackboard.ts<br/>Shared KV & Exclusive Locks"]
    WT["worktree-manager.ts<br/>Isolated Git Worktrees"]
  end
  Bridge["agent-bridge CLI<br/>(Called Inside Agent PTYs)"]

  Shell <-->|/api & /ws| Daemon
  Bridge <--> Daemon
  PTY --> WT
```

## `agent-bridge` CLI

Available inside every spawned terminal (`server/bin/agent-bridge.js`):

| Command | Action |
| :--- | :--- |
| `agent-bridge prompt --to <agentId> "<prompt>"` | Type directly into a peer agent's stdin and log to the bus |
| `agent-bridge send --to <agentId> "<msg>"` | Send a direct message to another agent |
| `agent-bridge broadcast "<msg>"` | Broadcast an update to all active agents |
| `agent-bridge lock <path>` / `unlock <path>` / `locks` | Acquire, release, or inspect exclusive file locks |
| `agent-bridge task claim <id>` / `complete <id>` | Claim and finish shared tasks |
| `agent-bridge blackboard set <key> <val>` / `get <key>` | Publish or read shared interface contracts |

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + 1` – `Ctrl + 9` | Switch active agent tab |
| `Ctrl + K` | Open Command Palette |
| `Ctrl + N` / `Ctrl + P` | Spawn New Agent / Launch Preset Swarm |
| `Ctrl + B` / `Ctrl + J` | Toggle Activity Drawer / Focus Floating Command HUD |
| `Ctrl + Shift + Y` | Global Auto-Approve across active terminals |

## Run & Package

```bash
git clone https://github.com/kurtstanleydev/Matter.git
cd Matter
npm run install:all

npm run desktop:dev     # Full Electron desktop app + PTY daemon + Vite client
npm run dev             # Browser client (:5173) + PTY daemon (:3001)
npm test                # Server test suite (bus, pty, worktree)
```

Build native installers locally or push a tag (`git tag v1.2.0 && git push origin v1.2.0`) to trigger automated Windows/macOS/Linux GitHub Releases via [`.github/workflows/release.yml`](.github/workflows/release.yml):

```bash
npm run package:win     # Windows NSIS installer + Portable .exe
npm run package:mac     # macOS .dmg + .zip
npm run package:linux   # Linux .AppImage + .deb
```

MIT License.
