# Split-Wise

給一起出遊或合租、需要分攤花費的一群人：在共用的「房間」裡記錄誰付了多少、由誰分攤，就能得到每人的餘額與建議的付款方式。以 Flask 與 SQLite 撰寫的網頁應用程式，用 Email 驗證碼登入。

## 快速開始

需要 Python 3，以及一組可寄信的 SMTP 帳號。登入驗證碼只會用 Email 寄出，沒有 SMTP 就無法登入。

```bash
git clone https://github.com/JW-Albert/Split-Wise.git && cd Split-Wise
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp ENV/.env.example ENV/.env   # 填入下表的值
python src/app.py
```

開啟 <http://localhost:5000>，輸入 Email、收信取得 6 位數驗證碼，首次登入再設定顯示名稱。資料表會在啟動時建立，請固定從專案根目錄執行，因為 `splitwise.db` 會建立在目前的工作目錄。

| 變數 | 說明 |
| --- | --- |
| `SMTP_HOST`、`SMTP_PORT` | 寄信伺服器 |
| `SMTP_USER`、`SMTP_PASS` | 寄信帳號與密碼，缺少時登入會回 500 |
| `ADMIN_EMAIL`、`ADMIN_NAME` | 管理員的 Email 與顯示名稱 |
| `SECRET_KEY` | 簽署登入 session，請換成隨機字串 |

以模擬資料測試：登入、建立房間、邀請、記帳、結算、CSV 匯出與管理員功能，使用 Flask 測試用戶端並以假的寄信函式取代 SMTP。真實寄信、瀏覽器畫面與部署腳本尚未驗證。

## 架構

```mermaid
flowchart LR
    B[瀏覽器<br/>Alpine.js] -->|JSON API| A[src/app.py<br/>路由與權限]
    A --> L[src/auth.py<br/>驗證碼與 session]
    L --> M[src/mailer.py] --> S[SMTP]
    A --> C[src/calculations.py<br/>結算]
    A --> D[(splitwise.db)]
    C --> D
```

| 目錄 | 用途 |
| --- | --- |
| `src/` | 後端程式，頁面在 `src/templates/`，前端腳本在 `src/static/` |
| `ENV/` | 環境變數範本與實際設定 |
| `boot/` | Linux 與 Windows 的開機啟動檔 |

資料表與結算流程見 [docs/architecture.md](docs/architecture.md)。

## 關鍵設計決策

**用 Email 驗證碼取代密碼**
- 問題：臨時一起分帳的人不想為此多記一組密碼。
- 選擇：每次登入寄出 6 位數驗證碼，10 分鐘內有效。
- 代價：完全依賴 SMTP，信件延遲或寄送失敗就無法登入。

**金額只用整數，除不盡的部分由付款人吸收**
- 問題：浮點數會產生誤差，除不盡時總和對不起來。
- 選擇：金額存成整數，分攤時無條件捨去。例如 100 元三人分，每人負擔 33 元。
- 代價：付款人會少收餘數（上例為 1 元），也無法記錄小數。

**結算以最大債權人配對最大債務人**
- 問題：逐筆互相還款會產生很多次轉帳。
- 選擇：先算每人淨額，再依金額由大到小依序配對。
- 代價：能減少轉帳次數，但不保證是最少的次數。

**付款人可以不在分攤名單內**
- 問題：有人只是代墊，自己沒有參與該筆消費。
- 選擇：付款人與參與者分開記錄。
- 代價：新增支出時必須另外勾選參與者。

## 限制

- 受邀者首次登入時設定的名稱不會存下來，畫面仍顯示 Email。
- 不支援多幣別，也不支援不等額分攤。
- 刪除使用者會一併刪除其擁有的房間與成員資格，但部分支出與參與者紀錄會留下。
- 匯出的 CSV 開頭有重複的 BOM，部分軟體可能會在第一欄顯示多餘字元。
- 前端從 CDN 載入 Tailwind CSS 與 Alpine.js，離線時畫面無法正常運作。
- **`deploy.sh` 會刪除 `splitwise.db`**，也會升級整台主機的套件，已有資料時請勿執行，見[部署說明](docs/deployment.md)。
- repo 內沒有自動化測試，也未經公開部署審查。

## 文件

- [API](docs/api.md)
- [資料表與結算](docs/architecture.md)
- [部署與開機啟動](docs/deployment.md)
- [開發慣例](docs/development.md)
- [版本紀錄](CHANGELOG.md)

## 授權

[MIT](LICENSE)
