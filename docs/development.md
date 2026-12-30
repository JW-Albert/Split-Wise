# 開發慣例

- SQL 的值一律以 `?` 參數傳入，不使用 f-string 組 SQL。條件數量不固定時，只動態產生 `?`，不拼接值。
- API 錯誤以 JSON 回傳，格式為 `{"error": "訊息"}`，並附上對應的 HTTP 狀態碼。
- 敏感設定只放在 `ENV/.env`，該檔已列入 `.gitignore`；新增變數時同步更新 `ENV/.env.example`。
- 結算邏輯集中在 `src/calculations.py`，流程見[資料表與結算](architecture.md)。
- repo 內沒有自動化測試。
