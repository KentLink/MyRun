# ETL 資料梳理與 SQL 規範
- 確保作業具備**冪等性（Idempotency）**，重跑不會造成資料重複或遺失。
- SQL 避免 `SELECT *`，明確列出欄位名稱；處理 `NULL` 值比對與型別轉換（Implicit Conversion）效能陷阱。
- 大表關聯或批次寫入時，留意索引使用、暫存表/分區策略與 Transaction 邊界。