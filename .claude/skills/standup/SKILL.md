---
name: standup
description: 每日晨會。讀取任務與負責人決定，派工給 B（marketing）、C（engineer），驗收後寫日報。
---

1. 讀 `company/board/decisions.md`，套用負責人最新的決定（已處理的在該項後標註「✅ 已套用 <日期>」）。
2. 讀 `company/tasks/backlog.md`，挑出今天最多 3 件最有價值的任務
   （優先順序：付費客戶 > 會帶來客戶的事 > 內部改善）。
3. 行銷類交給 `marketing` 子代理人，開發類交給 `engineer` 子代理人；
   彼此無相依的任務可同時派出。派工時寫清楚目標、輸入檔案、產出位置、驗收條件。
4. 依 CLAUDE.md 的驗收檢查清單驗收每份產出，不合格就附具體理由退回一次。
5. 更新 backlog，寫 `company/reports/<今天日期 YYYY-MM-DD>.md`：
   - 今日完成 / 進行中 / 阻礙
   - **待負責人決定**（條列，每項附建議選項）
   - 待核准的對外草稿清單（`company/marketing/outbox/` 中的檔案）
