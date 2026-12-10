<p align="right">
  <a href="./README.md"><img src="./assets/flags/us.svg" width="16" align="absmiddle" alt="EN" /> EN</a>
  &nbsp;·&nbsp;
  <a href="./README.pt-BR.md"><img src="./assets/flags/br.svg" width="16" align="absmiddle" alt="PT-BR" /> PT-BR</a>
  &nbsp;·&nbsp;
  <img src="./assets/flags/jp.svg" width="16" align="absmiddle" alt="日本語" /> <strong>日本語</strong>
  &nbsp;·&nbsp;
  <a href="./README.zh-CN.md"><img src="./assets/flags/cn.svg" width="16" align="absmiddle" alt="中文" /> 中文</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
  <img alt="Hiron Scarabelot" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

主に **Rust**・**C#/.NET**・**Python** で開発しています。Windows ネイティブツール、ローカル MCP サーバー、グラフィックス／ゲーム実験を RAM 8 GB・Intel HD 630 環境で検証・公開しています。

<p align="center">
  <a href="https://scarabelotdev.github.io/satisfying-physics-studio/"><img src="./assets/shots/satisfying-physics-studio.png" width="32.4%" alt="satisfying-physics-studio" /></a>
  <a href="https://scarabelotdev.github.io/fractal-piano/"><img src="./assets/shots/fractal-piano.png" width="32.4%" alt="fractal-piano" /></a>
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="slashfocus" /></a>
</p>

### システム & Windows ツール

| リポジトリ | スタック | 概要 |
| :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | 4 クレート構成のボクセルエンジン（Greedy Meshing・頂点 AO・`lz4_flex` 通信・合成音声） |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | 6 時間単位でローカル JSON/MD と Opus 音声を記録する 4 つの常駐トレイアプリ |
| **[`win-desktop-switcher`](https://github.com/scarabelotdev/win-desktop-switcher)** | C# · Win32 · COM | 単一 C# ファイルの Windows 10 仮想デスクトップ切替ツール（`csc.exe` 約 18 KB・27 ホットキー） |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · FFmpeg | 単一ファイルの Windows 音声入力（`F8` -> Opus -> Gemini Flash -> `SendInput`・約 20 MB） |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · Win32 · MV3 | ユーザーモードのプロセス制御、YouTube ショート拡張、ローカルチェックリスト（`:7742`） |

### ローカル AI & MCP

| リポジトリ | スタック | 概要 |
| :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · `pywin32` | Voidtools Everything IPC 経由の NTFS MFT 検索 MCP サーバー（約 15 ms） |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | ローカルログ・ブラウザ履歴・メモリ状況・グラフを要約して返す MCP サーバー |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI | OpenAI 互換 API 向けターミナルコーディングエージェント（`/undo` バックアップ付） |

### グラフィックス & ゲーム開発

| リポジトリ | スタック | 概要 |
| :--- | :--- | :--- |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | 9:16 録画機能付き GPU 粒子物理シミュレーター · **[デモ ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | 単一ファイル（約 27 KB）マンデルブロ軌道シンセ · **[デモ ↗](https://scarabelotdev.github.io/fractal-piano/)** |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | 2 値アルファ・輪郭検証（38 テスト）付き 64×64 武器ドット絵生成器 |

---

**リンク:** [ポートフォリオ (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [リポジトリ一覧](https://github.com/scarabelotdev?tab=repositories)
