<p align="right">
  <a href="./README.md"><img src="./assets/flags/us.svg" width="16" align="absmiddle" alt="EN" /> EN</a>
  &nbsp;·&nbsp;
  <img src="./assets/flags/br.svg" width="16" align="absmiddle" alt="PT-BR" /> <strong>PT-BR</strong>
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

Engenheiro de software trabalhando principalmente com **Rust**, **C#/.NET** e **Python**. A maior parte dos projetos aqui são utilitários nativos para Windows, servidores MCP locais e experimentos de gráficos/jogos desenvolvidos e testados em uma máquina com 8 GB de RAM e Intel HD 630.

<p align="center">
  <a href="https://scarabelotdev.github.io/satisfying-physics-studio/"><img src="./assets/shots/satisfying-physics-studio.png" width="32.4%" alt="satisfying-physics-studio" /></a>
  <a href="https://scarabelotdev.github.io/fractal-piano/"><img src="./assets/shots/fractal-piano.png" width="32.4%" alt="fractal-piano" /></a>
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="slashfocus" /></a>
</p>

### Sistemas & Utilitários Windows

| Repositório | Stack | Resumo |
| :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | Engine voxel em 4 crates (greedy meshing, vertex AO, rede `lz4_flex`, áudio procedural) |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | Quatro daemons de bandeja (*Seer*, *Typer*, *Clipper*, *Ears*) gravando JSON/MD de 6h e Opus local |
| **[`win-desktop-switcher`](https://github.com/scarabelotdev/win-desktop-switcher)** | C# · Win32 · COM | Alternador de desktops virtuais do Windows 10 em 1 arquivo (`~18 KB` via `csc.exe`) com barra e 27 atalhos |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · FFmpeg | Ditado global por voz no Windows (`F8` -> Opus -> Gemini Flash -> `SendInput`), ~20 MB RAM |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · Win32 · MV3 | Bloqueador user-mode de processos no Windows, extensão contra YouTube Shorts e checklist local (`:7742`) |

### Ferramentas Locais de IA & MCP

| Repositório | Stack | Resumo |
| :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · `pywin32` | Servidor MCP de busca NTFS MFT via IPC do Voidtools Everything (`WinSta0\Default`, ~15 ms) |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | Agrega logs locais dos daemons, histórico Chromium, memória e grafos em JSON compacto |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI | Agente de terminal para APIs compatíveis com OpenAI (OpenAI, OpenRouter, Ollama, LM Studio) com `/undo` |

### Gráficos, Áudio & Gamedev

| Repositório | Stack | Resumo |
| :--- | :--- | :--- |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | Simulador GPU de partículas e gravidade com gravador 9:16 · **[Demo ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | Sintetizador de órbitas de Mandelbrot em 1 arquivo (~27 KB) · **[Demo ↗](https://scarabelotdev.github.io/fractal-piano/)** |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | Gerador procedural de armas 64×64 com validação de alpha binário e contorno (38 testes) |

---

**Links:** [Portfólio (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [Repositórios](https://github.com/scarabelotdev?tab=repositories)
