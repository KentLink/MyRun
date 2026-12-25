# 純前端 Web 開發規範 (HTML / CSS / JavaScript)

## HTML 與無障礙 (Accessibility)
- 使用語意化標籤（如 `<header>`, `<nav>`, `<main>`, `<section>`, `<button>`），避免全部用 `<div>` 綁定點擊事件。
- 表單輸入欄位必須有對應的 `<label>` 或 `aria-label`，並善用原生 HTML5 驗證屬性（`required`, `type="email"`, `pattern` 等）。

## JavaScript 邏輯與防禦
- 優先使用 `const` / `let` 與明確的函式拆分，避免污染全域變數（Global Scope）。
- 操作 DOM 前確認元素存在，避免 `null` 參考錯誤；非同步請求（`fetch`）必須處理 `try...catch` 與 HTTP 非 2xx 狀態（`!res.ok`）。
- 針對高頻觸發事件（如 `scroll`, `resize`, `input`）視情況加上 debounce / throttle。

## 前端資安底線
- **嚴禁將未經淨化的使用者輸入直接寫入 `innerHTML`、`outerHTML` 或 `document.write`**（防範 XSS）；純文字一律使用 `textContent`。
- 外部連結開啟新分頁（`target="_blank"`）時，加上 `rel="noopener noreferrer"`。
- 敏感憑證、API Secret 或私鑰絕不可寫在前端 JS 檔案中。

## 效能與樣式 (CSS)
- 避免大量行內樣式（inline style），統一由 CSS Class 與變數（CSS Custom Properties）管理。
- 圖片加上 `alt` 屬性與明確的尺寸/比例，減少版面跳動（CLS）。