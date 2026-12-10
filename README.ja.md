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
  <img alt="Hiron Scarabelot — Systems, Local-First AI &amp; Game Engines" src="./assets/masthead-dark.svg" width="100%">
</picture>

<br/>

**RAM 8 GB・内蔵 GPU** の環境で高速に動作するローカルファーストなソフトウェアを開発しています。ホットキー待機や常駐トレイのためだけに 400 MB の Electron を消費するツールは Win32 / C# (.NET 10) で書き直し、AI エージェントが再帰スキャンや生ログでトークンを浪費する場面には 15ms の NTFS MFT 検索や圧縮 MCP レイヤーを挟んでいます。

### 実際の画面 *(スクリーンショット — クリックで各リポジトリへ)*

<p align="center">
  <a href="https://github.com/scarabelotdev/slashfocus"><img src="./assets/shots/slashfocus.png" width="32.4%" alt="SlashFocus Dashboard" /></a>
  <a href="https://github.com/scarabelotdev/foundry-omega"><img src="./assets/shots/foundry-omega.png" width="32.4%" alt="Foundry Omega Cockpit" /></a>
  <a href="https://github.com/scarabelotdev/ablit"><img src="./assets/shots/ablit.png" width="32.4%" alt="ablit Terminal Agent" /></a>
</p>

### オープンソース・システム

#### Windows ネイティブ & 生産性ツール
| リポジトリ | スタック | メモリ / 速度 | 概要 |
| :--- | :--- | :--- | :--- |
| **[`fala-dictate`](https://github.com/scarabelotdev/fala-dictate)** | Python · Win32 · Gemini | `~20 MB` · `待機CPU 0%` | Windows グローバル音声入力（`F8` → Gemini Flash → `Ctrl+V`）。Wispr Flow の無料 OSS 代替。 |
| **[`win-sensory-daemons`](https://github.com/scarabelotdev/win-sensory-daemons)** | C# · .NET 10 · WASAPI | 各 `<20 MB` | 4 つのローカル常駐デーモン（*Seer*, *Typer*, *Clipper*, *Ears*）。クラウド不要の Recall 代替。 |
| **[`slashfocus`](https://github.com/scarabelotdev/slashfocus)** | Python · PWA · MV3 | `~20 MB` · `ctypes` | ADHD 開発者向け Ring-0 プロセスロック、YouTube ショート 24 時間遮断、AI CLI フック。 |

#### ローカルファースト AI エージェント & MCP
| リポジトリ | スタック | メモリ / 速度 | 概要 |
| :--- | :--- | :--- | :--- |
| **[`everything-mft-mcp`](https://github.com/scarabelotdev/everything-mft-mcp)** | Python · MCP · NTFS IPC | `~15ms` | Voidtools Everything IPC による高速 NTFS 検索 MCP サーバー。 |
| **[`context-diet-mcp`](https://github.com/scarabelotdev/context-diet-mcp)** | Python · MCP · SQLite | `15x–1,500x` 圧縮 | 操作ログ・ブラウザ履歴・システム状態・6 時間要約を圧縮して LLM へ供給。 |
| **[`ablit`](https://github.com/scarabelotdev/ablit)** | Python · CLI · OpenAI API | 即時起動 | OpenAI / OpenRouter / Ollama / LM Studio 対応の超軽量ターミナルコーディングエージェント。 |
| **[`dot-cortex`](https://github.com/scarabelotdev/dot-cortex)** | Python · TUI · Web | `1ms` RAM 監視 | バックグラウンドで自律調査・修正を行い、`ok` / `nope` 受信箱に差分を届けるデーモン。 |
| **[`foundry-omega`](https://github.com/scarabelotdev/foundry-omega)** | Python · CDP · Worktrees | `0-token` 視覚検証 | Chromium CDP 実スクリーンショット検証と権限ファイアウォール付き自律ソフトウェア工場。 |

#### エンジン・グラフィックス & ブラウザデモ
| リポジトリ | スタック | ハイライト | 概要 |
| :--- | :--- | :--- | :--- |
| **[`wgpu-voxel-arpg-core`](https://github.com/scarabelotdev/wgpu-voxel-arpg-core)** | Rust · `wgpu` 24 · `cpal` | Intel HD 630 で `60 FPS` | Greedy Meshing・頂点 AO・LZ4 Co-op を備えた純 Rust 4 クレート ARPG エンジン。 |
| **[`satisfying-physics-studio`](https://github.com/scarabelotdev/satisfying-physics-studio)** | WebGL2 · WebAudio | **[ライブデモ ↗](https://scarabelotdev.github.io/satisfying-physics-studio/)** | 9:16 縦動画レコーダー内蔵の GPU 粒子物理＆和音シンセスタジオ。 |
| **[`fractal-piano`](https://github.com/scarabelotdev/fractal-piano)** | HTML5 · WebAudio | **[ライブデモ ↗](https://scarabelotdev.github.io/fractal-piano/)** | 27 KB 単一 HTML・依存ゼロのマンデルブロ音楽楽器。 |
| **[`pixel-weapon-forge`](https://github.com/scarabelotdev/pixel-weapon-forge)** | Python · Pillow | `38/38` 自動テスト | 2 値アルファ・1px 輪郭をテスト保証する 64×64 武器ドット絵ジェネレーター。 |
| **[`unity-8gb-webgl-pipeline`](https://github.com/scarabelotdev/unity-8gb-webgl-pipeline)** | PowerShell · C# · Python | `-j 1` 低メモリ | 8 GB RAM 環境向けクラッシュ防止 Unity IL2CPP WebGL ビルドパイプライン。 |

### ローカルスタック連携構成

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

**リンク:** [ポートフォリオ (scarabelotdev.github.io)](https://scarabelotdev.github.io) · [YouTube (@BarraModoCriativo)](https://www.youtube.com/@BarraModoCriativo) · [Itch.io — Grindalla Origin](https://cosma-apes-origin.itch.io/grindalla-origin) · [全リポジトリ](https://github.com/scarabelotdev?tab=repositories)
