# API

請求與回應皆為 JSON，錯誤格式為 `{"error": "訊息"}`。登入狀態存在 session cookie；未登入呼叫 `/api/` 會得到 401，開啟頁面則導向 `/login`。

## 登入

| 方法與路徑 | 用途 |
| --- | --- |
| `POST /api/auth/send-otp` | 寄送驗證碼 |
| `POST /api/auth/resend-otp` | 重寄驗證碼 |
| `POST /api/auth/verify-otp` | 驗證並登入 |
| `POST /api/auth/set-name` | 首次登入設定名稱，最多 50 字 |
| `GET /api/auth/me` | 目前使用者 |
| `POST /api/auth/logout` | 登出 |

## 房間、支出與結算

以下路徑省略 `/api/rooms` 前綴。

| 方法與路徑 | 用途 | 權限 |
| --- | --- | --- |
| `GET`、`POST`（前綴本身） | 列出、建立房間 | 登入者 |
| `GET /<id>` | 房間資料 | 成員、管理員 |
| `DELETE /<id>` | 刪除房間 | 擁有者、管理員 |
| `POST /<id>/invite` | 以 Email 邀請成員 | 成員、管理員 |
| `GET`、`POST /<id>/expenses` | 列出、新增支出 | 成員、管理員 |
| `PUT`、`DELETE /<id>/expenses/<expense_id>` | 修改、刪除支出 | 成員、管理員 |
| `GET /<id>/settlement` | 餘額與付款建議 | 成員、管理員 |
| `GET /<id>/export/expenses` | 匯出支出 CSV | 成員、管理員 |
| `GET /<id>/export/settlement` | 匯出結算 CSV，含支出、餘額與付款建議 | 成員、管理員 |

## 管理員

管理員是 `ADMIN_EMAIL` 指定的帳號，或 `admins` 資料表內的使用者。

| 方法與路徑 | 用途 |
| --- | --- |
| `GET /admin` | 管理頁面 |
| `GET`、`POST /admin/users` | 列出、新增使用者 |
| `PUT`、`DELETE /admin/users/<email>` | 修改、刪除使用者 |
| `POST`、`DELETE /admin/users/<email>/admin` | 授予、移除管理員身分 |
| `GET /admin/export/database` | 下載 SQLite 資料庫 |
