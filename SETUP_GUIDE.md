# 企業級 AI Line@ 助理 - n8n 工作流程設定指南

## 架構總覽

```
Line 用戶 → Webhook → 即時回應200 → 解析事件 → 類型判斷
                                                    ├── 文字 → AI Agent → 判斷是否轉人工
                                                    ├── 圖片 → 下載圖片 → AI Agent ↗    ├── 成功 → Push 回覆
                                                    └── 其他 → 不支援提示                  └── 轉人工 → Push 通知 → AI 摘要 → Gmail + Sheets
```

## 匯入步驟

1. 開啟 n8n 管理介面
2. 點選 **Workflows → Import from File**
3. 選擇 `n8n-line-ai-chatbot-workflow.json`
4. 設定以下 Credentials（詳見下方）

## 必要 Credentials 設定

### 1. Line Channel Access Token
- **類型：** HTTP Header Auth
- **Header Name：** `Authorization`
- **Header Value：** `Bearer {YOUR_LINE_CHANNEL_ACCESS_TOKEN}`
- 取得位置：[Line Developers Console](https://developers.line.biz/) → Messaging API → Channel Access Token

### 2. Google Gemini API Key
- **類型：** Google Gemini API
- **API Key：** 從 [Google AI Studio](https://aistudio.google.com/apikey) 取得
- 用於 AI Agent 及摘要兩個節點

### 3. SerpAPI（Google 搜尋工具）
- **類型：** SerpAPI
- **API Key：** 從 [SerpAPI](https://serpapi.com/) 取得
- 選配：若不需要搜尋功能，可移除 Google 搜尋工具節點

### 4. Gmail OAuth2
- **類型：** Gmail OAuth2
- 需在 Google Cloud Console 設定 OAuth 同意畫面
- 用於發送人工轉接通知信

### 5. Google Sheets OAuth2
- **類型：** Google Sheets OAuth2
- 需事先建立 Google Sheets 並設定欄位：`時間戳 | 客戶ID | 原始訊息 | AI摘要 | 處理狀態`

## 需修改的設定值

| 節點 | 欄位 | 說明 |
|------|------|------|
| 發送 Gmail 通知 | `sendTo` | 改為您的業務負責人 Email |
| 寫入 Google Sheets | `documentId` | 改為您的 Google Sheet ID |
| 寫入 Google Sheets | `sheetName` | 改為您的工作表名稱（預設：轉接紀錄） |
| 所有 Credential ID | `id` / `name` | 匯入後需重新綁定各節點的 Credentials |

## Line Webhook 設定

1. 匯入 workflow 後，啟用 (Activate) 工作流程
2. 複製 Webhook URL（格式：`https://your-n8n-domain/webhook/line-webhook`）
3. 到 Line Developers Console → Messaging API → Webhook URL 貼上
4. 啟用 **Use webhook**
5. 關閉 **Auto-reply messages**（由 AI 接管回覆）

## 進階擴充建議

- **Vector Store 產品資料庫：** 可在 AI Agent 節點新增 Pinecone / Qdrant 等向量資料庫工具，讓 AI 能查詢您的產品目錄
- **多模態模型替換：** 若需更強的圖片辨識能力，可將 Gemini 替換為 `gpt-4o` 或 `claude-sonnet-4-20250514`
- **對話歷史持久化：** 可將 Window Buffer Memory 替換為 Redis / PostgreSQL Memory，避免 n8n 重啟後對話記憶消失
- **Slack 通知：** 可在 Gmail 旁並行加入 Slack 節點，同步通知團隊
