# sql-self-healer

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Natural language to SQL with error self-healing (LangGraph). Companion to Volume 4 of *Codex: From Basics to Real-World Projects*.

## Quick Start

```bash
pip install -e ".[dev]"    # Install dependencies
pytest -q                   # Run all tests (FakeLLM, no API key needed)
```

## Features

- **Dynamic Schema Injection**: runtime schema awareness, no dependency on static table structures
- **Self-Healing State Machine**: automatic retry and correction after SQL execution failures
- **HITL Safety Breaker**: human-in-the-loop (Human-in-the-Loop) safety mechanism
- **Async Concurrent API**: FastAPI async API layer

## Tech Stack

| Technology | Version |
| :--- | :--- |
| Python | 3.11+ |
| LangGraph | 1.2.x |
| SQLAlchemy | 2.0 |
| SQLite (default) | — |
| Test framework | pytest 8.x |

> Dependency versions match the `version_lock` in `version-lock.json`; no libraries outside the lock are introduced.

## Companion Book and Chapter Mapping

| Chapter | Topic | Source Files |
| :--- | :--- | :--- |
| 22 | Dynamic Schema Injection | `schema.py` |
| 23 | Self-Healing State Machine | `graph.py`, `nodes.py`, `state.py` |
| 24 | HITL Safety Breaker | `guardrail.py`, `graph.py` (`should_retry`) |
| 25 | Async Concurrent API | `api.py` |

### Book 1: *AI Agents: From Basics to Real-World Projects* (Volume 4)

- Book positioning: xr-know-008; the body code blocks of Chapters 22, 23, 24, and 25 anchor to this repo via `source=` tags
- Companion version: no frozen tag (historical binding; the registry entries are authoritative)

| Chapter | Chapter Title | Source Files |
| :--- | :--- | :--- |
| 22 | SQL Self-Healing Case Opener: Dynamic Schema Injection | `src/sql_self_healer/schema.py` |
| 23 | Self-Healing State Machine: Letting SQL Fix Itself After Errors | `src/sql_self_healer/graph.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/state.py` |
| 24 | HITL Safety Breaker: Adding Guardrails to the Self-Healing State Machine | `src/sql_self_healer/guardrail.py` + `src/sql_self_healer/nodes.py` + `src/sql_self_healer/graph.py` |
| 25 | Async Concurrent API: Deploying the Self-Healing Agent as a Service | `src/sql_self_healer/api.py` + `tests/test_api.py` |
## Quick Links

- [功能规格文档.md](功能规格文档.md) — feature names, descriptions, and acceptance criteria
- [CLAUDE.md](CLAUDE.md) — development conventions and coding standards
