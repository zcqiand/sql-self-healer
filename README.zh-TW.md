# sql-self-healer

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

自然語言轉 SQL + 報錯自愈（LangGraph）。配套《Codex 從入門到專案實踐》卷四。

## 快速開始

```bash
pip install -e ".[dev]"    # 安装依赖
pytest -q                   # 跑全部测试（FakeLLM，无需 API Key）
```

## 功能特性

- **動態 Schema 注入**：執行時 schema 感知，無靜態表結構依賴
- **自愈狀態機**：SQL 執行失敗後自動重試與修正
- **HITL 安全熔斷**：人工介入（Human-in-the-Loop）安全機制
- **非同步併發介面**：FastAPI 非同步 API 層

## 技術棧

| 技術 | 版本 |
| :--- | :--- |
| Python | 3.11+ |
| LangGraph | 1.2.x |
| SQLAlchemy | 2.0 |
| SQLite（預設） | — |
| 測試框架 | pytest 8.x |

> 依賴版本與 `version-lock.json` 的 `version_lock` 一致，不引入 lock 外的庫。

## 配套書籍及章節對映

| 章 | 主題 | 對應原始檔 |
| :--- | :--- | :--- |
| 22 | 動態 Schema 注入 | `schema.py` |
| 23 | 自愈狀態機 | `graph.py`, `nodes.py`, `state.py` |
| 24 | HITL 安全熔斷 | `guardrail.py`, `graph.py`（`should_retry`） |
| 25 | 非同步併發介面 | `api.py` |

### 書一《AI智慧體從入門到專案實踐》（卷四）

- 書稿定位：xr-know-008，第 22、23、24、25 章正文程式碼塊掛本倉 `source=` 錨點
- 配套版本：未凍結 tag（歷史繫結，以 registry 登記為準）

| 章 | 章題 | 對應原始檔 |
| :--- | :--- | :--- |
| 22 | SQL 自愈案例開篇：動態 Schema 注入 | `src/sql_self_healer/schema.py` |
| 23 | 自愈狀態機：讓 SQL 報錯後自己改自己 | `src/sql_self_healer/graph.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/state.py` |
| 24 | HITL 安全熔斷：給自愈狀態機裝上護欄 | `src/sql_self_healer/guardrail.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/graph.py` |
| 25 | 非同步併發介面：把自愈 Agent 部署成服務 | `src/sql_self_healer/api.py` + `tests/test_api.py` |
## 快速連結

- [功能規格檔案.md](功能規格檔案.md) — 功能名稱、描述與驗收標準
- [CLAUDE.md](CLAUDE.md) — 開發約定與編碼規範
