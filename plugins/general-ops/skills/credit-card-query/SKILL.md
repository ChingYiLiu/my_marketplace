---
name: credit-card-query
description: "Use when the user asks which of their own credit cards gives the best cashback/rewards — 「哪張信用卡回饋比較高」「刷哪張卡好」「XX 消費刷哪張」; asks which card has spending limits/restrictions or whether a specific card has one — 「哪張卡有設定刷卡限制」「某張卡有沒有限制」; or asks to refresh card reward info — 「幫我更新信用卡(回饋)資訊」. Reads the user's Notion database 信用卡回饋 as the source of truth and only ever considers cards listed there."
---

# Credit Card Query

使用者的信用卡資料記錄在 Notion database「信用卡回饋」，所有回答與更新都以這份資料為準。

- Database：https://app.notion.com/p/0446bf30286d4908bcacff2908a84727?v=b432e48262104fdca631fe8b1babb139
- Data source：`collection://b6d3ec99-1b7d-4cad-b954-51a6428ce0e2`

## 欄位

| 欄位 | 型別 | 用途 |
|---|---|---|
| 信用卡 | title | 卡名。**使用者持有的卡只限這一欄列出的卡** |
| 不分通路 | text | 一般消費回饋 |
| 指定通路 | text | 特定通路／類別的加碼回饋 |
| 特殊備註 | text | 刷卡限制、上限、門檻等注意事項 |
| 優惠期間 | text | 活動適用期限 |
| 目前方案 | text | 有多種方案可選時，使用者目前選用的方案 |

## 讀取資料

1. 用 Notion `notion-fetch` 讀 data source，再用 `notion-query-data-sources` 取出所有列；若 query 工具無法使用，改為 fetch database 頁面並逐一 fetch 各列頁面。
2. 欄位內容不足時，fetch 該列頁面看內文是否有更詳細的紀錄。

## 情境一：哪張卡回饋比較高 / 刷哪張卡好

1. 依使用者描述的消費情境（通路、類別、金額、線上/實體、海外等），比對每張卡的「不分通路」「指定通路」，有「目前方案」的卡只看該方案。
2. 同時檢查「特殊備註」（上限、門檻、排除項目）與「優惠期間」（已過期的優惠不能算，要明講）。
3. **回饋資訊以 Notion 紀錄為優先**。只有在 Notion 無法確認回饋內容（沒寫、寫得不清楚、或優惠已過期）時，才上網查該卡最新資訊，並註明哪些是網路查到的、來源連結。
4. **只能推薦 Notion 列出的卡**，不可推薦或比較使用者沒有的卡，即使網路上有更好的卡。
5. 回答格式：先給結論（推薦哪張、回饋 %），再簡短列出其他候選卡比較與需要注意的限制。

## 情境二：刷卡限制

使用者問「哪張卡有設定刷卡限制」或「某張卡有沒有限制」時，查看「特殊備註」欄位回答：

- 問全部：列出「特殊備註」有記錄限制的卡與其內容。
- 問特定卡：回答該卡「特殊備註」的內容；欄位空白就說 Notion 沒有記錄限制，不要自行上網補。
- 卡名比對採模糊比對（例如「國泰」對到「國泰 CUBE 卡」）；對到多張或對不到時，列出候選讓使用者確認。

## 情境三：幫我更新信用卡(回饋)資訊

1. 讀取全部卡片，依今天日期判斷「優惠期間」**已經到期**的卡，只處理這些卡。「優惠期間」空白或無法判讀日期的卡不更新，在最後回報中列出。
2. 對每張到期卡上網查詢最新回饋資訊（優先官方網站），並嚴格遵守：
   - **「目前方案」有值**：只查、只更新該方案，其他方案一律不寫入。
   - **「目前方案」空白且有多種方案**：全部方案一起整理，但只寫重點——通路、限制、回饋 %。
   - **新戶優惠、新戶活動一律忽略**，不寫入。
3. 用 `notion-update-page` 更新該列的「不分通路」「指定通路」「特殊備註」「優惠期間」；不修改「信用卡」與「目前方案」。內容維持原本的簡短寫法風格。
4. 查不到明確新資訊的卡不要亂改，保留原值並在回報中註明。
5. 完成後回報：每張更新的卡列出欄位的「舊值 → 新值」與資料來源連結，以及未更新的卡與原因。
