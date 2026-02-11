# Ableton MCP Test

Claude Code から [Ableton MCP](https://github.com/ahujasid/ableton-mcp) を介して Ableton Live を操作する実験プロジェクト。

## セットアップ

### 前提条件

- macOS
- Ableton Live（Suite / Standard）
- Ruby
- Python 3 / uvx

### 1. Remote Script のインストール

Ableton MCP を利用するには、Ableton Live に Remote Script をインストールする必要がある。本プロジェクトでは自動インストーラを用意している。

```sh
ruby bin/install-ableton-remote-script
```

スクリプトは以下を自動で行う:

1. GitHub から `AbletonMCP_Remote_Script/__init__.py` をダウンロード
2. MIDI Remote Scripts ディレクトリを自動検出（フォールバック順序）:
   - `~/Music/Ableton/User Library/Remote Scripts/`（Live 10.1.13+ 推奨）
   - `/Applications/Ableton Live *Suite.app/Contents/App-Resources/MIDI Remote Scripts/`
   - `~/Library/Preferences/Ableton/Live */User Remote Scripts/`
3. `AbletonMCP/` フォルダを作成しファイルを配置

インストール後、Ableton Live の設定 > Link, Tempo & MIDI > Control Surface で「AbletonMCP」を選択する。

### 2. MCP サーバー接続

`.mcp.json` で設定済み。Claude Code から自動的に `uvx ableton-mcp` が起動される。

## ディレクトリ構成

```
.
├── bin/
│   └── install-ableton-remote-script  # Remote Script 自動インストーラ（Ruby）
├── docs/
│   └── adr/                           # Architecture Decision Records
├── .mcp.json                          # MCP サーバー設定
├── CLAUDE.md                          # Claude Code 向けプロジェクト指示
├── Gemfile
└── README.md
```

## ADR

意思決定の記録は `docs/adr/` に格納。Jazz F ブルースセッションの構成仕様など、MCP 経由で構築したセッションの設定を一例として記録している。
