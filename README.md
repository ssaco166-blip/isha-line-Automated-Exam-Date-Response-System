# 職安課程結訓測驗查詢系統 MVP

## 📋 專案概述

這是「社團法人中華民國工業安全衛生協會」職安課程結訓測驗查詢系統的 MVP（最小可行化產品）版本。

系統分為：
- **前台**：考生查詢自己的測驗資訊（姓名 + 身分證 → 查詢結果）
- **後台**：承辦人員上傳 PDF 成績單、檢視統計資訊

## 🚀 快速開始

### 1. 安裝依賴

```bash
npm install
```

### 2. 初始化資料庫

```bash
npm run init-db
```

這會建立 SQLite 資料庫並建立所有必要的表格。

### 3. 啟動伺服器

```bash
npm start
```

伺服器會在 `http://localhost:3000` 啟動。

## 🧪 運行測試

### 身分證遮蔽測試

```bash
npm run test:id
```

測試身分證轉換邏輯：`A123456789` → `A12XXXXX89`

### 查詢邏輯測試

```bash
npm run test:query
```

測試梯次去重規則：
- 同一人同職類多梯次 → 只保留最新梯次
- 同一人不同職類 → 全部顯示

### 全部測試

```bash
npm run test
```

## 📱 前後台檢查界面

訪問 `http://localhost:3000` 會看到完整的前後台檢查工具：

### 📱 前台查詢

模擬考生在 LINE 上查詢自己的測驗資訊。

**測試資料：**
- 姓名：`王小明`
- 身分證：`A123456789` 或 `A12XXXXX89`

### ⚙️ 後台管理

1. **資料統計** - 查看資料庫統計資訊
2. **PDF 上傳** - 上傳職安課程成績單簽收總表
3. **查詢所有記錄** - 後台檢視所有考生資料

### 🧪 API 測試

直接測試 API 端點，查看回應格式。

## 📚 API 文件

### 查詢考生資料

```http
POST /api/training/query
Content-Type: application/json

{
  "name": "王小明",
  "fullId": "A123456789"
}
```

**回應示例：**

```json
{
  "success": true,
  "records": [
    {
      "record_id": 1,
      "name": "王小明",
      "id_masked": "A12XXXXX89",
      "exam_date": "2026-04-25",
      "exam_start_time": "10:20",
      "exam_end_time": "12:00",
      "classroom": "第一電腦教室",
      "seat_no": "0101",
      "admission_no": "115N05204020101",
      "course_code": "02030",
      "course_full_name": "丙種職業安全衛生業務主管安全衛生教育訓練",
      "batch_no": "第04梯次"
    }
  ]
}
```

### 上傳 PDF

```http
POST /api/training/upload
Content-Type: multipart/form-data

file: [PDF file]
```

**回應示例：**

```json
{
  "success": true,
  "summary": {
    "totalRecords": 150,
    "activeCount": 148,
    "duplicateCount": 2,
    "errors": 0
  },
  "errors": []
}
```

### 取得統計資訊

```http
GET /api/training/statistics
```

**回應示例：**

```json
{
  "success": true,
  "statistics": {
    "total": 150,
    "active": 148,
    "expired": 0,
    "superseded": 0,
    "duplicate": 2
  }
}
```

### 查詢所有記錄

```http
GET /api/training/records?name=王&status=active
```

**參數：**
- `name` - 按姓名模糊查詢
- `status` - 按狀態篩選 (active/expired/superseded/duplicate)
- `batch` - 按梯次篩選

## 🗂️ 專案結構

```
ISHA-Training-MVP/
├── server.js                    # Express 主程式
├── package.json                 # 依賴管理
├── .env.example                 # 環境變數範本
│
├── data/
│   ├── init-db.js              # 資料庫初始化
│   └── isha.sqlite             # SQLite 資料庫 (自動建立)
│
├── src/
│   ├── utils/
│   │   └── id-masking.js       # 身分證遮蔽工具
│   │
│   ├── services/
│   │   ├── db.js               # 資料庫操作
│   │   ├── training-pdf-parser.js        # PDF 解析
│   │   └── training-query-service.js     # 查詢邏輯
│   │
│   └── routes/
│       └── api-training.js     # API 路由
│
├── public/
│   ├── index.html              # 前後台界面
│   └── js/
│       └── app.js              # 前端邏輯
│
└── tests/
    ├── test-id-masking.js      # 身分證測試
    └── test-query-logic.js     # 查詢邏輯測試
```

## 🔧 核心功能詳解

### 1. 身分證遮蔽 (src/utils/id-masking.js)

將完整身分證 → 遮蔽格式用於資料庫查詢

```javascript
A123456789  // 輸入
A12XXXXX89  // 儲存和查詢使用
```

### 2. PDF 解析 (src/services/training-pdf-parser.js)

- ✅ 逐頁解析考試日期、時間、教室
- ✅ 提取考生姓名、身分證、座號、准考證
- ✅ 自動識別和整理職類代碼

### 3. 查詢邏輯 (src/services/training-query-service.js)

**梯次去重規則：**

```
同一人同一職類多梯次
↓
只保留最新梯次給考生看
↓
舊梯次仍保存在後台（status = superseded）
```

**範例：**
- 王小明 丙種業務主管 第04梯次 2026/04/25
- 王小明 丙種業務主管 第A9梯次 2026/04/28
- ↓
- 前台只顯示：第A9梯次 2026/04/28

## 📊 資料庫架構

### 核心表格

| 表格名稱 | 用途 |
|--------|------|
| `training_exam_records` | 職安課程測驗記錄（主表） |
| `training_course_codes` | 職類代碼對照表 |
| `training_import_batches` | PDF 匯入批次紀錄 |
| `training_import_errors` | 匯入錯誤日誌 |
| `training_query_logs` | 考生查詢紀錄 |
| `training_system_config` | 系統設定 |

### 記錄狀態

- `active` - 可用（未過期）
- `expired` - 已過期
- `superseded` - 已被新梯次取代
- `duplicate` - 重複資料
- `manual_check` - 需人工確認

## 🔐 安全特性

✅ 身分證完整號碼不儲存在資料庫中  
✅ 資料庫使用 SHA256 雜湊和遮蔽格式  
✅ 前台查詢結果隱名顯示（王○明）  
✅ PDF 上傳檔案自動清理  

## 🐛 常見問題

### Q: 如何新增測試資料？

A: 使用 `tests/test-query-logic.js` 作為範例，該測試檔案會建立測試資料庫並插入樣本資料。

### Q: PDF 解析失敗怎麼辦？

A: 檢查 PDF 格式是否符合「成績單簽收總表」標準。如有問題，控制台會顯示詳細的解析日誌。

### Q: 如何備份資料庫？

A: SQLite 資料庫檔案位於 `data/isha.sqlite`，直接複製即可備份。

### Q: 可以改成 MySQL 或 PostgreSQL 嗎？

A: 可以，只需修改 `src/services/db.js` 和資料庫初始化邏輯。

## 📈 後續開發計畫

### Phase 2: LINE 整合

- [ ] LINE Bot Webhook 實作
- [ ] 自然語言查詢識別
- [ ] 定時通知機制

### Phase 3: 管理員系統

- [ ] JWT 認證
- [ ] 雙因素認證 (2FA)
- [ ] 操作稽核日誌
- [ ] 角色權限管理

### Phase 4: 完整功能

- [ ] 技能檢定查詢整合
- [ ] 電子郵件通知
- [ ] 定時自動清理過期資料
- [ ] 資料匯出報表


## 📝 授權

MIT License

---

**版本**: 0.1.0 (MVP)  
**最後更新**: 2026-05-08
