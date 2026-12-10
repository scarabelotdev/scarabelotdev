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
  <img alt="Hiron Scarabelot" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

Software engineer working mostly in **Rust**, **C#/.NET**, and **Python**. Most projects here are native Windows utilities, local MCP servers, and graphics/game experiments built and tested on an 8 GB RAM / Intel HD 630 machine.

<p align="center">
  <a href="https://scarabelotdev.github.io/satisfying-physics-studio/"><img src="./assets/shots/satisfying-physics-studio.png" width="32.4%" alt="satisfying-physics-studio" /></a>
  <a href="https://scarabelotdev.github.io/fractal-piano/"><img src="./assets/shots/fractal-piano.png" width="32.4%" alt="fractal-piano" /></a>
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="slashfocus" /></a>
</p>

### Systems & Windows Utilities

| Repository | Stack | Notes |
| :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | Four-crate voxel engine (greedy meshing, vertex AO, `lz4_flex` co-op, procedural audio) |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | Four Windows tray daemons (*Seer*, *Typer*, *Clipper*, *Ears*) logging 6h local JSON/MD & Opus |
| **[`win-desktop-switcher`](https://github.com/scarabelotdev/win-desktop-switcher)** | C# · Win32 · COM | Single-file Windows 10 virtual desktop switcher (`~18 KB` `csc.exe` build) with floating bar & 27 hotkeys |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · FFmpeg | Single-file Windows voice dictation (`F8` -> Opus -> Gemini Flash -> `SendInput`), ~20 MB RAM |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · Win32 · MV3 | User-mode Windows process blocker, YouTube Shorts extension & local HTTP checklist (`:7742`) |

### Local AI Tooling & MCP

| Repository | Stack | Notes |
| :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · `pywin32` | NTFS MFT search MCP server over Voidtools Everything IPC (`WinSta0\Default` safe, ~15 ms) |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | Aggregates local daemon logs, Chromium history, system vitals & graphs into compact JSON |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI | Terminal coding agent for OpenAI-compatible APIs (OpenAI, OpenRouter, Ollama, LM Studio) with `/undo` |

### Graphics, Audio & Game Dev

| Repository | Stack | Notes |
| :--- | :--- | :--- |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | GPU particle/gravity simulator with 9:16 `MediaRecorder` · **[Live Demo ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | Single-file (~27 KB) Mandelbrot orbit synthesizer · **[Live Demo ↗](https://scarabelotdev.github.io/fractal-piano/)** |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | Procedural 64×64 RPG weapon sprites with binary-alpha & outline QA (38 unit tests) |

---

**Links:** [Portfolio (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [Repositories](https://github.com/scarabelotdev?tab=repositories)
