# Touchline Football Match Center

A live-broadcast football match-day studio built with **Three.js**, procedural **Web Audio**, interactive **Tactical Board**, **Stadium Builder**, **Tournament Manager**, and **Multi-Screen Sync** — requiring zero build steps, zero sign-in, and zero paid services.

---

## Quick Start

Serve the folder over any static HTTP server (required for native ES modules):

### Option 1: Windows PowerShell (zero dependencies)
```powershell
powershell -ExecutionPolicy Bypass -File .\server.ps1 -Port 8090
```
Then open `http://localhost:8090/` in Chrome or Edge.

### Option 2: Python or Node (if installed)
```bash
python -m http.server 8090
# or
npx serve -l 8090
```

---

## Architecture

```text
touchline-match-center/
├── index.html                   # Semantic app shell, ARIA live region, print report container
├── styles/main.css              # Broadcast HUD, responsive layouts, accessibility & print styles
├── vendor/
│   ├── three.module.min.js      # Bundled Three.js r160.1 (MIT) for offline 3D rendering
│   └── OrbitControls.js         # Camera orbit/pan/zoom controls
├── server.ps1                   # Zero-dependency Windows static server
├── server/relay-server.mjs      # Optional Node.js WebSocket relay for multi-device remote sync
└── src/
    ├── main.js                  # Mode router (match, scoreboard, mobile, share), shortcuts, lifecycle
    ├── data/presets.js          # Original clubs, vector crests, squads, stadiums, atmospheres, chants
    ├── store/matchStore.js      # Reactive store, undo stack, clock engine, validated JSON backup/restore
    ├── audio/crowdAudio.js      # Procedural spatial Web Audio (crowd bed, cheers, goal roar, whistle)
    ├── sync/syncService.js      # BroadcastChannel multi-tab sync + optional WebSocket relay adapter
    ├── engine/
    │   ├── StadiumTextures.js   # Procedural pitch grass, 3D jumbotron, scrolling LED ribbons, scarves
    │   └── StadiumEngine.js     # 3D stadium, crowd/scarves/flags, lighting, raycasting, 2D Canvas fallback
    └── ui/
        ├── hudController.js     # Broadcast scorebug, commentary, walkout ceremony, goal replay slate
        ├── operatorPanel.js     # Clock, periods, events, shootout, manual stats, timeline, undo
        ├── setupAndIdentity.js  # Match Day setup flow & Team Crest/Kit/Scarf Identity Studio
        ├── stadiumAndVisuals.js # Stadium Builder, Atmospheres, Chant/Celebration/Visual/A11y editors
        ├── squadsAndTactics.js  # Interactive Tactical Board (drag, arrows, zones) & Squad Profiles
        └── tournamentAndExport.js # Tournament standings/brackets, PNG/WebM/CSV/JSON export, Print, Share
```

---

## Local Features vs. Backend-Required Features

| Feature | How it works today | Backend required? |
|---|---|---|
| **3D Stadium, HUD, Operator Console, Builders, Tactics, Tournament** | Runs 100% locally in the browser with `localStorage` persistence | No |
| **Multi-Screen Spectator (`?mode=scoreboard`) & Mobile Remote (`?mode=mobile`)** | Synchronizes in real time across tabs/windows on the same browser via `BroadcastChannel` | No (same device/browser) |
| **Read-Only Shareable Match Card (`?mode=share&data=...`)** | Encodes a privacy-filtered match snapshot into the URL hash + exports standalone PNG cards | Static hosting only to share across devices |
| **Multi-Device Remote Sync (separate phones/laptops)** | Connect to an optional WebSocket relay in **Tourney & Share → Multi-Screen & Remote Sync** | Yes — run `node server/relay-server.mjs` (`ws://HOST:8787`) |

> **Honest Demo Behavior:** Without a WebSocket relay URL connected, spectator reactions and multi-screen controls operate in **Local Multi-Screen Sync** mode and never fake remote server connectivity.

---

## Keyboard Shortcuts

- `Space` — Start / Pause match clock (when focus is outside form inputs)
- `Ctrl/Cmd + Z` — Undo last match action
- `1` – `5` — Switch broadcast camera views (`1` Wide TV, `2` Pitch-Side, `3` Goal Home, `4` Goal Away, `5` Scoreboard)
