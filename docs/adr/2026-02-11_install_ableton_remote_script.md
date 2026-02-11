---
status: accepted
date: 2026-02-11
decision-makers:
  - kinushu
---

# Install Ableton Remote Script via bin/ Script

## Context and Problem Statement

Ableton MCP を利用するには、Ableton Live に Remote Script をインストールする必要がある。
[ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp) の README に記載された macOS 向け手順は以下の通り：

1. リポジトリから `AbletonMCP_Remote_Script/__init__.py` をダウンロード
2. Ableton の MIDI Remote Scripts ディレクトリを探す（バージョン・環境により場所が異なる）
3. `AbletonMCP` フォルダを作成し、`__init__.py` を配置
4. Ableton Live を起動し、設定画面でコントロールサーフェスを選択

この手順を手動で行うのは煩雑であり、特にディレクトリの場所がバージョンによって異なるため、自動化スクリプトの作成が有用である。

## Decision Drivers

* Remote Script のインストール手順が複数ステップあり、手動だとミスしやすい
* MIDI Remote Scripts ディレクトリの場所が Ableton のバージョンや環境で異なる
* チームメンバーやプロジェクト利用者が同じ手順を繰り返す手間を省きたい
* 本プロジェクトは Ruby を主要言語としており、Ruby で統一したい

## Considered Options

1. `bin/install-ableton-remote-script` Ruby スクリプトを作成し、ダウンロードからファイル配置までを自動化
2. Bash シェルスクリプトとして実装
3. README にコピペ用のワンライナーコマンドを記載するだけ

## Decision Outcome

選択: オプション 1 — `bin/install-ableton-remote-script` Ruby スクリプト

理由: プロジェクトが Ruby を主要言語としており、Gemfile も存在するため Ruby で統一する。Ruby の `Dir.glob`、`FileUtils`、`Net::HTTP` など標準ライブラリで必要な機能が揃っており、外部 gem への依存なしで実装可能。Bash よりも可読性・テスタビリティに優れる。

### スクリプトの仕様

| 項目 | 内容 |
|------|------|
| 配置場所 | `bin/install-ableton-remote-script` |
| 言語 | Ruby（`#!/usr/bin/env ruby`） |
| 対応 OS | macOS のみ |
| 依存ライブラリ | Ruby 標準ライブラリのみ（`net/http`, `fileutils`, `uri`） |
| 外部 gem | なし |
| 実行方法 | `ruby bin/install-ableton-remote-script` |
| エラー処理 | 例外処理と `abort` による明確なエラーメッセージ |

### スクリプトの責務

1. **Remote Script ファイルの取得**
   - GitHub リポジトリから `AbletonMCP_Remote_Script/__init__.py` を `Net::HTTP` でダウンロード
   - ダウンロード先: `tmp/AbletonMCP/__init__.py`（一時保存）

2. **MIDI Remote Scripts ディレクトリの検出（フォールバック順序）**
   - `Dir.glob` で以下の順序で検索し、最初に見つかったディレクトリを使用する:
     1. **User Library（Live 10.1.13+ 推奨）**: `~/Music/Ableton/User Library/Remote Scripts/`
     2. **App Bundle 内**: `/Applications/Ableton Live *Suite.app/Contents/App-Resources/MIDI Remote Scripts/`
     3. **User Remote Scripts**: `~/Library/Preferences/Ableton/Live */User Remote Scripts/`
   - いずれも見つからない場合は `abort` でエラーメッセージを表示して終了
   - User Library の `Remote Scripts/` フォルダが存在しない場合は自動作成する

3. **ファイルの配置**
   - `FileUtils.mkdir_p` で検出されたディレクトリ内に `AbletonMCP/` フォルダを作成
   - `FileUtils.cp` で `__init__.py` をコピー
   - 既存ファイルがある場合は `$stdin.gets` で上書き確認を行う

4. **セットアップ案内の表示**
   - スクリプト完了後、手動で行う残りの手順（Ableton 設定画面での操作）を `puts` で案内表示

## Consequences

### Good

* Remote Script のインストールが 1 コマンドで完了する
* ディレクトリ検出の自動化により、ユーザーが手動でパスを探す手間が省ける
* エラーハンドリングにより、問題発生時に明確なフィードバックが得られる

### Bad

* macOS のみ対応（Windows は対象外）
* Ableton Live のバージョンアップ時にパスが変更される可能性がある
* App Bundle 内への書き込みには権限が必要な場合がある（sudo は使わず、権限不足時はエラーで案内）

## More Information

* フォールバック順序: User Library → App Bundle 内 → User Remote Scripts
* User Library 方式は Live 10.1.13 以降で追加された[公式推奨の方法](https://help.ableton.com/hc/en-us/articles/209072009-Installing-third-party-remote-scripts)で、App Bundle に触れず安全
* Live 11 以降は Python 3 が必要（ahujasid/ableton-mcp の `__init__.py` は Python 3 対応済み）
* 参照元:
  - https://github.com/ahujasid/ableton-mcp/blob/main/README.md
  - https://help.ableton.com/hc/en-us/articles/209072009-Installing-third-party-remote-scripts
  - https://remotify.io/install-midi-remote-scripts-ableton/
