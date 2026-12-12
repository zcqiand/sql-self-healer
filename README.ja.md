# sql-self-healer

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

自然言語から SQL への変換＋エラー自己修復（LangGraph）。『Codex 基礎から実プロジェクトまで』第4巻の付属リポジトリです。

## クイックスタート

```bash
pip install -e ".[dev]"    # 依存関係のインストール
pytest -q                   # 全テストを実行（FakeLLM、API キー不要）
```

## 機能

- **動的 Schema インジェクション**：実行時にスキーマを認識し、静的なテーブル構造に依存しない
- **自己修復ステートマシン**：SQL 実行失敗後の自動リトライと自動修正
- **HITL 安全ブレーカー**：Human-in-the-Loop による安全機構
- **非同期並行 API**：FastAPI による非同期 API 層

## 技術スタック

| 技術 | バージョン |
| :--- | :--- |
| Python | 3.11+ |
| LangGraph | 1.2.x |
| SQLAlchemy | 2.0 |
| SQLite（デフォルト） | — |
| テストフレームワーク | pytest 8.x |

> 依存バージョンは `version-lock.json` の `version_lock` と一致させており、lock 外のライブラリは導入しません。

## 書籍と章の対応

| 章 | トピック | 対応ソースファイル |
| :--- | :--- | :--- |
| 22 | 動的 Schema インジェクション | `schema.py` |
| 23 | 自己修復ステートマシン | `graph.py`, `nodes.py`, `state.py` |
| 24 | HITL 安全ブレーカー | `guardrail.py`, `graph.py`（`should_retry`） |
| 25 | 非同期並行 API | `api.py` |

### 書籍1『AIエージェント 基礎から実プロジェクトまで』（第4巻）

- 書籍原稿の位置づけ：xr-know-008。第22・23・24・25章の本文コードブロックは本リポジトリの `source=` アンカーに紐づく
- 対応バージョン：タグ凍結なし（過去のバインディング。registry の登録が正とする）

| 章 | 章題 | 対応ソースファイル |
| :--- | :--- | :--- |
| 22 | SQL 自己修復ケースの導入：動的 Schema インジェクション | `src/sql_self_healer/schema.py` |
| 23 | 自己修復ステートマシン：SQL のエラー後に自らを修正させる | `src/sql_self_healer/graph.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/state.py` |
| 24 | HITL 安全ブレーカー：自己修復ステートマシンにガードレールを取り付ける | `src/sql_self_healer/guardrail.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/graph.py` |
| 25 | 非同期並行 API：自己修復 Agent をサービスとしてデプロイする | `src/sql_self_healer/api.py` + `tests/test_api.py` |
## クイックリンク

- [功能规格文档.md](功能规格文档.md) — 機能名・説明・受け入れ基準
- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
