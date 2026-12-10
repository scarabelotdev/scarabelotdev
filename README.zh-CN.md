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
  <img alt="Hiron Scarabelot" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

主要使用 **Rust**、**C#/.NET** 与 **Python** 开发。这里收录的是在 8 GB 内存 + Intel HD 630 核显上实测构建的 Windows 原生工具、本地 MCP 服务器以及图形/游戏实验项目。

<p align="center">
  <a href="https://scarabelotdev.github.io/satisfying-physics-studio/"><img src="./assets/shots/satisfying-physics-studio.png" width="32.4%" alt="satisfying-physics-studio" /></a>
  <a href="https://scarabelotdev.github.io/fractal-piano/"><img src="./assets/shots/fractal-piano.png" width="32.4%" alt="fractal-piano" /></a>
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="slashfocus" /></a>
</p>

### 系统与 Windows 工具

| 仓库 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | 4 Crate 体素引擎（贪婪网格合并、顶点 AO、`lz4_flex` 联机、程序化音频） |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | 4 个 Windows 托盘守护进程，按 6 小时写入本地 JSON/Markdown 与 Opus 音频 |
| **[`win-desktop-switcher`](https://github.com/scarabelotdev/win-desktop-switcher)** | C# · Win32 · COM | 单文件 Windows 10 虚拟桌面切换器（`csc.exe` 约 18 KB，悬浮条 + 27 组热键） |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · FFmpeg | 单文件 Windows 全局语音听写（`F8` -> Opus -> Gemini Flash -> `SendInput`），约 20 MB |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · Win32 · MV3 | 用户态 Windows 进程拦截、YouTube Shorts 扩展与本地打卡面板（`:7742`） |

### 本地 AI 工具与 MCP

| 仓库 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · `pywin32` | 基于 Voidtools Everything IPC 的 NTFS MFT 搜索 MCP 服务器（约 15 ms） |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | 将本地守护进程日志、Chromium 历史、系统内存与图谱汇总为紧凑 JSON |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI | 适配 OpenAI 兼容接口的终端编程代理，支持彩色 Diff 与 `/undo` 回滚 |

### 图形、音频与游戏开发

| 仓库 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | GPU 粒子与引力模拟，内置 9:16 录制 · **[在线演示 ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | 单文件（约 27 KB）曼德勃罗分形轨道合成器 · **[在线演示 ↗](https://scarabelotdev.github.io/fractal-piano/)** |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | 程序化 64×64 像素武器生成器，附带二值 Alpha 与轮廓校验（38 项测试） |

---

**链接:** [个人主页 (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [全部仓库](https://github.com/scarabelotdev?tab=repositories)
