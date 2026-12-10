<p align="right">
  <a href="./README.md"><img src="./assets/flags/us.svg" width="16" align="absmiddle" alt="EN" /> EN</a>
  &nbsp;·&nbsp;
  <a href="./README.pt-BR.md"><img src="./assets/flags/br.svg" width="16" align="absmiddle" alt="PT-BR" /> PT-BR</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md"><img src="./assets/flags/jp.svg" width="16" align="absmiddle" alt="日本語" /> 日本語</a>
  &nbsp;·&nbsp;
  <img src="./assets/flags/cn.svg" width="16" align="absmiddle" alt="中文" /> <strong>中文</strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
  <img alt="Hiron Scarabelot — Systems, Local-First AI &amp; Game Engines" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

我在一台 **8 GB 内存 + 核显** 的机器上构建轻量、本地优先的软件。这种硬件约束决定了这里的每一行架构选择：如果一个托盘工具或快捷键工具需要 400 MB 的 Electron，我会用 Win32 或 C#/.NET 重写；如果 AI 代理在递归扫描文件或读取原始日志时浪费数万 Token，我会把 15ms NTFS MFT 检索或上下文压缩层挡在前面。

### 实际运行界面 *(真实截图 — 点击直达仓库)*

<p align="center">
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="SlashFocus Dashboard" /></a>
  <a href="https://github.com/scarabelotdev/foundry-omega"><img src="./assets/shots/foundry-omega.png" width="32.4%" alt="Foundry Omega Cockpit" /></a>
  <a href="https://github.com/scarabelotdev/ablit"><img src="./assets/shots/ablit.png" width="32.4%" alt="ablit Terminal Agent" /></a>
</p>

### 开源系统

#### Windows 原生工具与效率
| 仓库 | 技术栈 | 占用 / 延迟 | 解决的问题 |
| :--- | :--- | :--- | :--- |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · Gemini | `~20 MB` · `待机 0% CPU` | Windows 全局语音听写（`F8` → Gemini Flash → `Ctrl+V`），开源免费的 Wispr Flow 替代品。 |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | 单进程 `<20 MB` | 4 个原生托盘守护进程（*Seer*, *Typer*, *Clipper*, *Ears*），零云端 Windows Recall 开源替代。 |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · PWA · MV3 | `~20 MB` · 纯 `ctypes` | 面向 ADHD 开发者的 Ring-0 进程锁、24/7 YouTube Shorts 屏蔽扩展与 AI CLI 钩子。 |

#### 本地优先 AI 代理与 MCP 基础设施
| 仓库 | 技术栈 | 占用 / 延迟 | 解决的问题 |
| :--- | :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · NTFS IPC | `~15ms` 检索 | 基于 Voidtools Everything IPC 的极速 NTFS 文件搜索 MCP 服务器。 |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | `15x–1,500x` 压缩 | 在送入大模型前将本地遥测日志、浏览器历史、内存状态与 6 小时摘要极限压缩。 |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI · OpenAI API | 瞬间启动 | 适配 OpenAI、OpenRouter、Ollama、LM Studio 的超轻量终端编程代理，内置 8 项本地工具。 |
| **[`dot-cortex`](https://github.com/scarabelotdev/dot-cortex)** | Python · TUI · Web | `1ms` 内存保护 | 主动式本地后台 AI 进程，自动执行受限任务并将可审阅 Diff 投递到 `ok` / `nope` 收件箱。 |
| **[`foundry-omega`](https://github.com/scarabelotdev/foundry-omega)** | Python · CDP · Worktrees | `0-Token` 视觉门禁 | 多目标自治软件工厂，集成无头 Chromium CDP 真实截图门禁与权限隔离 Worktree。 |

#### 引擎、图形与一键浏览器演示
| 仓库 | 技术栈 | 亮点 | 简介 |
| :--- | :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | Intel HD 630 稳跑 `60 FPS` | 纯 Rust 4 Crate 体素 ARPG 引擎，支持贪婪网格合并、顶点 AO 与 LZ4 联机。 |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | **[在线演示 ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** | 内置 9:16 竖屏录制的 WebGL2 引力粒子与 WebAudio 和声工作室。 |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | **[在线演示 ↗](https://scarabelotdev.github.io/fractal-piano/)** | 仅 27 KB、零依赖单文件曼德勃罗分形网页乐器。 |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | `38/38` 自动测试 | 程序化 64×64 像素武器生成器，严守二值 Alpha 与 1px 描边。 |
| **[`unity-8gb-webgl-pipeline`](https://github.com/scarabelotdev/unity-8gb-webgl-pipeline)** | PowerShell · C# · Python | `-j 1` 防 OOM | 面向 8 GB 内存电脑的防崩溃 Unity IL2CPP WebGL 构建与 Itch.io 打包管线。 |

### 本地技术栈协作架构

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

**更多链接:** [个人主页 (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [全部仓库](https://github.com/scarabelotdev?tab=repositories)
