# 系統總說明

這份文件提供整套「准考證 / 職安課程結訓測驗查詢系統」的總覽，適合用在交接、安裝、上線與日常操作。

## 1. 系統功用

本系統的主要用途，是讓承辦人員匯入職安課程考試資料，並提供考生或 LINE 使用者查詢自己的測驗資訊。

系統由三個主要部分組成：

- Node.js 後台網站
  - 提供登入、資料查詢、PDF 匯入、統計、備份與系統控制
- Python LINE Webhook 服務
  - 接收 LINE 訊息，轉送查詢需求到 Node 後台
- SQLite 資料庫
  - 儲存考生測驗資料、匯入紀錄、查詢紀錄與系統設定

## 2. 系統組成

### 後台網站

- 執行檔：`server.js`
- 預設網址：`http://127.0.0.1:3000`
- 功能：
  - 密碼登入
  - 查詢考生資料
  - 匯入 PDF
  - 查看統計
  - 查看所有資料
  - 管理查詢設定
  - 備份與復原
  - 關閉後台服務

### LINE Webhook

- 執行檔：`line_webhook_service.py`
- 預設網址：`http://127.0.0.1:5056`
- 健康檢查：`http://127.0.0.1:5056/healthz`
- 功能：
  - 接收 LINE Webhook
  - 依使用者輸入文字觸發查詢
  - 透過內部 API 呼叫 Node 後台查詢資料

### 資料庫

- 預設路徑：`data/isha.sqlite`
- 主要資料表：
  - `training_exam_records`
    - 考生測驗資料主表
  - `training_import_batches`
    - 匯入批次紀錄
  - `training_import_errors`
    - 匯入錯誤紀錄
  - `training_query_logs`
    - 查詢紀錄
  - `training_system_config`
    - 系統設定
  - `shared_password_slots`
    - A / B / C 共用登入槽位

## 3. 登入與權限

目前實際登入使用的是 `shared_password_slots`，不是 `admin_accounts`。

### 槽位說明

- `A`
  - 角色：管理員
  - 權限：可登入後台、可重設其他槽位密碼、可使用備份與關閉服務功能
- `B`
  - 角色：一般使用者
  - 權限：可登入與變更自己的密碼
- `C`
  - 角色：一般使用者
  - 權限：可登入與變更自己的密碼

### 預設初始密碼

由 `.env` 或 `.env.example` 中這三個欄位控制：

```env
INITIAL_SLOT_A_PASSWORD=
INITIAL_SLOT_B_PASSWORD=
INITIAL_SLOT_C_PASSWORD=
```

## 4. 日常使用方式

### 啟動系統

最簡單的方式是直接執行：

- `啟動系統.bat`

它會自動：

- 檢查 Node.js
- 檢查 Python
- 補安裝 Flask / requests
- 檢查 `node_modules`
- 檢查資料庫是否存在
- 啟動 Node 後台
- 啟動 LINE Webhook
- 若 `.env` 有 Cloudflare Tunnel token，也會一併啟動 Tunnel

### 關閉系統

可用以下批次檔：

- `關閉 Node 後台服務.bat`
  - 只關閉 Node 後台
- `關閉所有附屬元件.bat`
  - 關閉 Node、LINE Webhook、Cloudflare Tunnel 相關程序
- `關閉 Cloudflare Tunnel 服務.bat`
  - 關閉 Windows 服務形式的 Tunnel

### 重設登入密碼

- `重設登入密碼.bat`
  - 用命令列重設 A / B / C 槽位密碼

## 5. 後台功能說明

登入後可使用以下主要功能：

### 前台查詢模擬

- 輸入姓名與完整身分證
- 系統會轉成遮罩格式後查詢資料庫
- 若同一人同職類有多梯次，前台只顯示最新梯次

### PDF 匯入

- 上傳職安課程成績單簽收總表 PDF
- 系統會解析：
  - 姓名
  - 身分證遮罩
  - 測驗日期
  - 報到時間
  - 座號
  - 教室
  - 准考證號
  - 職類代碼與名稱

### 資料統計

- 查看總資料量
- 查看 active / expired / superseded / duplicate 數量

### 查詢設定

- 控制是否允許查詢已過考試日期的資料
- 設定立即生效，不需重啟服務

### 備份與復原

- 支援手動建立備份
- 支援每日自動備份
- 支援從後台還原指定備份

## 6. 設定說明

### `.env` 主要欄位

#### 服務與資料庫

```env
PORT=3000
FLASK_PORT=5056
DB_PATH=./data/isha.sqlite
NODE_QUERY_BASE_URL=http://127.0.0.1:3000
SESSION_SECRET=change-me-session-secret
```

#### 槽位密碼

```env
INITIAL_SLOT_A_PASSWORD=
INITIAL_SLOT_B_PASSWORD=
INITIAL_SLOT_C_PASSWORD=
```

#### LINE 設定

```env
LINE_CHANNEL_SECRET=
LINE_CHANNEL_ACCESS_TOKEN=
LINE_TRIGGER_TEXT=我要查詢考試時間
```

#### Cloudflare Tunnel

```env
CLOUDFLARED_PATH=C:\Program Files (x86)\cloudflared\cloudflared.exe
CLOUDFLARED_TUNNEL_TOKEN=
CLOUDFLARE_ADMIN_HOSTNAME=
CLOUDFLARE_LINE_HOSTNAME=
```

### 系統設定表 `training_system_config`

這些設定存在資料庫中：

- `expiration_days`
  - 考試日期後幾天標記為 expired
- `show_expired_days`
  - 前台顯示未來或過去資料限制
- `auto_cleanup_months`
  - 自動清理幾個月前的 expired 資料
- `max_upload_size_mb`
  - PDF 上傳大小限制
- `disable_past_exam_query`
  - `1` 代表已過考試日期不可查詢

## 7. Cloudflare Tunnel 與 LINE 對外服務

如果需要對外開放：

- 後台網站：建議對應 `lineadmin.ishacheck.org`
- LINE Webhook：建議對應 `line.ishacheck.org`

相關操作請看：

- [CLOUDFLARE_TUNNEL_SETUP.md](/D:/Users/USER/Desktop/1+1/准考證API/docs/CLOUDFLARE_TUNNEL_SETUP.md)
- [NEW_PC_TUNNEL_CHECKLIST.md](/D:/Users/USER/Desktop/1+1/准考證API/docs/NEW_PC_TUNNEL_CHECKLIST.md)

LINE Developers 的 Webhook URL 應設定為：

```text
https://line.你的網域/callback
```

## 8. GitHub 公開版

如果要產生不含真實資料、可公開上傳 GitHub 的版本，請執行：

```bash
npm run export:github-clean
```

輸出資料夾：

```text
publish/github-clean
```

詳情請看：

- [SANITIZED_SETUP.md](/D:/Users/USER/Desktop/1+1/准考證API/docs/SANITIZED_SETUP.md)

## 9. 建議的操作順序

### 第一次安裝

1. 安裝 Node.js
2. 安裝 Python
3. 準備 `.env`
4. 執行 `啟動系統.bat`
5. 測試 `http://127.0.0.1:3000`
6. 測試 `http://127.0.0.1:5056/healthz`

### 要上線到外網

1. 先確認本機兩個服務可正常啟動
2. 設定 Cloudflare Tunnel token
3. 測試前景 Tunnel
4. 安裝 Cloudflare Tunnel Windows 服務
5. 在 LINE Developers 設定 Webhook URL

### 要上 GitHub

1. 執行 `npm run export:github-clean`
2. 進入 `publish/github-clean`
3. 確認內容無 `.env`、無真實 PDF、無真實備份
4. 以乾淨版資料夾建立或更新 GitHub repo
