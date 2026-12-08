---
name: new-site
description: 啟動一個新網站案。參數為客戶名稱，例如 /new-site 小巷咖啡。
---

客戶：$ARGUMENTS

1. 建立 `sites/clients/$ARGUMENTS/`。
2. 請 `marketing` 依 `company/marketing/leads.md` 的資料寫 `spec.md`
   （目標、頁面清單、文案大綱、參考網站、交期、預算）。
3. 你（A）檢查規格書；資訊不足時列出要問客戶的問題，寫進今日日報後停止。
4. 規格完整時，請 `engineer` 從 `templates/` 挑選最接近的模板開發，
   請 `marketing` 同步寫文案。
5. 驗收：手機版、連結、SEO 標籤、錯字。通過後寫進日報「待核准上線」。
6. 在 backlog 新增此案的後續任務。
