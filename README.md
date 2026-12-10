<p align="right">
  <img src="./assets/flags/us.svg" width="16" align="absmiddle" alt="EN" /> <strong>EN</strong>
  &nbsp;·&nbsp;
  <a href="./README.pt-BR.md"><img src="./assets/flags/br.svg" width="16" align="absmiddle" alt="PT-BR" /> PT-BR</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md"><img src="./assets/flags/jp.svg" width="16" align="absmiddle" alt="日本語" /> 日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.zh-CN.md"><img src="./assets/flags/cn.svg" width="16" align="absmiddle" alt="中文" /> 中文</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
  <img alt="Hiron Scarabelot — Systems, Local-First AI &amp; Game Engines" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

I build fast, local-first software on an **8 GB RAM machine with an integrated GPU**. That hardware constraint is the filter behind everything here: if a desktop tool wants 400 MB of Electron just to hold a hotkey or tray icon, I rewrite it in Win32 or C#/.NET. If an AI agent burns tens of thousands of tokens scanning files or raw logs, I put a 15ms NTFS MFT server or compression layer in front of it.

### Inside the Tools *(real screenshots — click to open)*

<p align="center">
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="SlashFocus Dashboard" /></a>
  <a href="https://github.com/scarabelotdev/foundry-omega"><img src="./assets/shots/foundry-omega.png" width="32.4%" alt="Foundry Omega Cockpit" /></a>
  <a href="https://github.com/scarabelotdev/ablit"><img src="./assets/shots/ablit.png" width="32.4%" alt="ablit Terminal Agent" /></a>
</p>

### Open-Source Systems

#### Native Windows & Productivity
| Repository | Stack | Footprint / Speed | What it does |
| :--- | :--- | :--- | :--- |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · Gemini | `~20 MB` · `0% idle CPU` | Global Windows voice dictation (`F8` → Gemini Flash → `Ctrl+V`). Open-source alternative to Wispr Flow. |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | `<20 MB` per daemon | Four local tray daemons (*Seer*, *Typer*, *Clipper*, *Ears*) — zero-cloud alternative to Recall / ActivityWatch. |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · PWA · MV3 | `~20 MB` · pure `ctypes` | Zero-credit dopamine gatekeeper for ADHD devs: Ring-0 process locker, 24/7 YouTube Shorts blocker & AI CLI hook. |

#### Local-First AI Agents & MCP Infrastructure
| Repository | Stack | Footprint / Speed | What it does |
| :--- | :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · NTFS IPC | `~15ms` query latency | System-wide NTFS search MCP server via Voidtools Everything — replaces slow recursive `find`/`grep` scans. |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | `15x–1,500x` smaller | Compresses desktop logs, Chromium history, system vitals & 6h digests into tiny payloads for LLM agents. |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI · OpenAI API | Instant startup | Ultra-light terminal coding agent for OpenAI, OpenRouter, Ollama & LM Studio with 8 direct file/shell tools. |
| **[`dot-cortex`](https://github.com/scarabelotdev/dot-cortex)** | Python · TUI · Web | `1ms` Win32 RAM guard | Proactive local daemon that runs bounded background tasks and stages reviewable diffs in an `ok` / `nope` inbox. |
| **[`foundry-omega`](https://github.com/scarabelotdev/foundry-omega)** | Python · CDP · Worktrees | `0-token` visual gate | Autonomous software factory with headless Chromium CDP screenshot checks & permission-firewalled Git worktrees. |

#### Engines, Graphics & 1-Click Browser Demos
| Repository | Stack | Highlight | What it does |
| :--- | :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | `60 FPS` on Intel HD 630 | Modular 4-crate voxel ARPG engine with greedy meshing, vertex AO & LZ4 co-op protocol. |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | **[Live Demo ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** | Procedural GPU gravity wells & harmonic collision synth with built-in 9:16 video recorder. |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | **[Live Demo ↗](https://scarabelotdev.github.io/fractal-piano/)** | Single-file 27 KB zero-dependency Mandelbrot fractal instrument in the browser. |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | `38/38` QA tests | Procedural 64×64 pixel-art weapon sprite generator enforcing binary alpha & 1px outlines. |
| **[`unity-8gb-webgl-pipeline`](https://github.com/scarabelotdev/unity-8gb-webgl-pipeline)** | PowerShell · C# · Python | `-j 1` OOM-safe | Crash-proof Unity IL2CPP WebGL build & Itch.io packaging pipeline for 8 GB RAM PCs. |

### How the Local Stack Connects

```mermaid
flowchart LR
    W[Windows Desktop] --> D[win-sensory-daemons
Seer · Typer · Clipper · Ears]
    W --> E[everything-mft-mcp
15ms NTFS Search]
    D --> C[context-diet-mcp
15x–1500x Compression]
    E --> C
    C --> X[dot-cortex
Proactive Daemon + Inbox]
    C --> A[ablit
Terminal Coding Agent]
    X --> F[foundry-omega
CDP Visual Gatekeeper]
```

---

**Elsewhere:** [Portfolio (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [All Repositories](https://github.com/scarabelotdev?tab=repositories)
