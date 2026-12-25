# Web 與應用軟體開發規範 (C# / .NET)
- 確認目標版本（例如 .NET Framework 4.5/4.7 或 .NET 8+），避免使用該版本不支援的語法或 API。
- 注意 Web 安全設定（如 `SameSite`、`HttpOnly`、`Secure` Cookie 屬性與 CSRF 防護）。
- 資料存取使用 `using` 確保連線與資源釋放，並採參數化查詢。