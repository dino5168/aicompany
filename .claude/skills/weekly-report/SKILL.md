---
name: weekly-report
description: 產生本週營運週報，含財務與 Token 使用，並建議是否升級方案或擴編。
---

彙整本週 `company/reports/*.md` 與 `company/finance/ledger.md`，
寫 `company/reports/week-<年>-W<週次>.md`：

- 本週成果（上線網站、新潛在客戶、提案數）
- 收入 / 支出 / 淨額；額度是否經常不夠用
- 下週目標（最多 3 個）
- 升級與擴編建議，依下列門檻：
  - 額度經常在月中用完 → 建議用收入升級 Claude 方案
  - 月收入穩定超過方案費用 3 倍 → 建議新增 D 品管代理人、購買自有網域
  - 維護月費客戶 10 個以上 → 評估 API 用量計費與夜間批次自動化
