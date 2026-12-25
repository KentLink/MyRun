# API 與自動化服務規範 (Python)
- 強制標註 Type Hints，並使用結構化 Logging（避免直接 `print`）。
- 區分設定檔（`.env` / 環境變數）、路由層與核心商業邏輯。
- 外部 HTTP / DB 呼叫必須設定明確的 `timeout` 與例外重試/回退機制。