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
  <img alt="Hiron Scarabelot — Systems, Local-First AI &amp; Game Engines" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

Construo software rápido e local-first em uma máquina com **8 GB de RAM e GPU integrada**. Essa restrição física guia todas as decisões aqui: se um utilitário de desktop pede 400 MB de Electron só para escutar uma tecla de atalho ou ficar na bandeja, eu reescrevo em Win32 ou C#/.NET. Se um agente de IA queima dezenas de milhares de tokens varrendo arquivos ou logs brutos, eu coloco um servidor NTFS MFT de 15ms ou uma camada de compressão na frente dele.

### Por Dentro das Ferramentas *(prints reais — clique para abrir)*

<p align="center">
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="SlashFocus Dashboard" /></a>
  <a href="https://github.com/scarabelotdev/foundry-omega"><img src="./assets/shots/foundry-omega.png" width="32.4%" alt="Foundry Omega Cockpit" /></a>
  <a href="https://github.com/scarabelotdev/ablit"><img src="./assets/shots/ablit.png" width="32.4%" alt="ablit Terminal Agent" /></a>
</p>

### Sistemas Open-Source

#### Windows Nativo & Produtividade
| Repositório | Stack | Peso / Velocidade | O que resolve |
| :--- | :--- | :--- | :--- |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · Gemini | `~20 MB` · `0% CPU idle` | Ditado global por voz no Windows (`F8` → Gemini Flash → `Ctrl+V`). Alternativa open-source ao Wispr Flow. |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | `<20 MB` por daemon | Quatro daemons nativos de bandeja (*Seer*, *Typer*, *Clipper*, *Ears*) — alternativa local ao Recall / ActivityWatch. |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · PWA · MV3 | `~20 MB` · `ctypes` puro | Trava Ring-0 sob regra do zero-crédito pra devs: bloqueio de processos, Shorts 24/7 e hook de CLI IA. |

#### Agentes de IA Local-First & Infraestrutura MCP
| Repositório | Stack | Peso / Velocidade | O que resolve |
| :--- | :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · NTFS IPC | `~15ms` por busca | Servidor MCP de busca NTFS via Voidtools Everything — elimina varreduras recursivas lentas de agentes. |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | `15x–1.500x` menor | Comprime logs de desktop, histórico do navegador, vitais de RAM e digests de 6h antes de enviar pra LLMs. |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI · OpenAI API | Abertura instantânea | Agente de código ultraleve no terminal para OpenAI, OpenRouter, Ollama e LM Studio com 8 tools diretas. |
| **[`dot-cortex`](https://github.com/scarabelotdev/dot-cortex)** | Python · TUI · Web | Guard RAM `1ms` | Daemon proativo local que executa pesquisas/fixes em background e entrega diffs revisáveis (`ok` / `nope`). |
| **[`foundry-omega`](https://github.com/scarabelotdev/foundry-omega)** | Python · CDP · Worktrees | Gate visual `0-token` | Fábrica autônoma com verificação real de screenshots via Chromium CDP e Git worktrees sob firewall. |

#### Engines, Gráficos & Demos 1-Clique no Navegador
| Repositório | Stack | Destaque | O que faz |
| :--- | :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | `60 FPS` na Intel HD 630 | Engine ARPG voxel modular em 4 crates com greedy meshing, vertex AO e rede co-op LZ4. |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | **[Demo ao Vivo ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** | Simulador procedural GPU + sintetizador harmônico com gravador vertical 9:16 embutido. |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | **[Demo ao Vivo ↗](https://scarabelotdev.github.io/fractal-piano/)** | Instrumento fractal de Mandelbrot em 1 único arquivo HTML de 27 KB e zero dependências. |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | `38/38` testes QA | Gerador procedural de armas 64×64 em pixel art com alpha binário e contorno 1px. |
| **[`unity-8gb-webgl-pipeline`](https://github.com/scarabelotdev/unity-8gb-webgl-pipeline)** | PowerShell · C# · Python | `-j 1` anti-OOM | Pipeline Unity IL2CPP WebGL à prova de crash para máquinas de 8 GB RAM + pacote Itch.io. |

### Como a Stack Local se Conecta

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

**Outros canais:** [Portfólio (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [Todos os Repositórios](https://github.com/scarabelotdev?tab=repositories)
