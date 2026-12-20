---
title: "ScrapeGraphAI"
repository: ScrapeGraphAI/Scrapegraph-ai
category: 開發工具與效率
tags: [網頁資料整理, 內容提取與爬蟲]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 194055e203afce41ed4e70365dbc416bad756115
tested: false
confidence: 中
feature_count: 7
score: 80
priority: P2
---

# ScrapeGraphAI｜用自然語言從不同版型的網頁擷取同一組欄位

**80 / 100 · P2 · ★★★★**　[官方專案](https://github.com/ScrapeGraphAI/Scrapegraph-ai) · [分類導覽](../dashboard/dev.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [單頁問答式擷取](#單頁問答式擷取)
- [多頁共用欄位](#多頁共用欄位)
- [探索候選來源](#探索候選來源)
- [本機與雲端模型](#本機與雲端模型)
- [從固定範例產生程式](#從固定範例產生程式)
- [文字轉音訊](#文字轉音訊)
- [執行位置與用量](#執行位置與用量)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/ScrapeGraphAI/Scrapegraph-ai/blob/194055e203afce41ed4e70365dbc416bad756115/README.md) · [發行頁](https://github.com/ScrapeGraphAI/Scrapegraph-ai/releases) |
| 類型 | 網頁資料整理 |
| 平台 | Python 套件，動態網頁可搭配 Playwright |
| 費用 | 本機版另計模型與運算，代管 API 另有方案 |
| 中文 | 視模型而定，中英文名稱建議分欄保留 |
| 離線 | 本機檔案搭配本機模型可評估離線處理，讀網頁需連線 |
| 硬體 | 自行部署模型時依模型需求，動態頁另需瀏覽器資源 |
| 維護 | 2026-10-06，可查[變更紀錄](https://github.com/ScrapeGraphAI/Scrapegraph-ai/commits/194055e203afce41ed4e70365dbc416bad756115/) |

## 02. 專案介紹

想將十款工具的介紹頁整理成一張表，最耗時的通常是各站把支援平台、付費條件和下載入口寫在不同地方。ScrapeGraphAI 讓使用者直接描述想找的欄位，再由模型從單頁或多個來源整理結果。官方提供自行執行的 Python 套件，也提供代管服務，兩種方式的資料去向與維護成本不同。

拿來整理 Stars 時，最好把來源網址與對應原句也列為輸出欄位。若頁面只說支援桌面版，不能推論一定有 Windows 版本。第一輪故意挑一篇沒寫平台的文件，檢查工具能否把缺值留空。

## 03. 功能詳細介紹

### 單頁問答式擷取

SmartScraperGraph 接受一個來源和一段需求。可以要求只列出產品名、支援系統、最後更新日和對應短句。先逐格查回原頁，特別留意頁尾版權年份有沒有被放進更新日期。

### 多頁共用欄位

SmartScraperMultiGraph 可讓指定網址清單共用同一份問題。將產品頁和使用手冊放在不同列，保留原網址、文件日期與抓取日期，後續才分得出同一工具在不同時間的說法。

### 探索候選來源

SearchGraph 可以先取搜尋結果再整理。適合還不知道哪一頁有答案的題目，先將搜尋結果視為候選名單，確認網域和作者後，才把正式文件放進長期維護的資料表。

### 本機與雲端模型

官方單頁示例使用 Ollama 與 JSON 輸出，也列出多種託管模型。可用同一份自有 HTML 比較兩個模型，分開記錄漏欄、誤填、處理時間和費用。自行執行套件時仍要核對模型端點。

### 從固定範例產生程式

ScriptCreatorGraph 和多頁版本可產生 Python 程式。對固定版型的自有頁面，可用它評估重複工作的規則是否容易保存。若只想使用現成工具，先採單頁或多頁整理就能完成比較。

### 文字轉音訊

SpeechGraph 可把單頁資訊轉成音檔。適合將已核對的介紹頁轉成通勤時聆聽的內容。遇到型號、版本和網址，應一併保留文字版，避免從讀音猜測英數組合。

### 執行位置與用量

自管版需自行設定瀏覽器和模型，代管版由服務處理。README 另說明套件會蒐集匿名使用資訊，可依需求以 `SCRAPEGRAPHAI_TELEMETRY_ENABLED=false` 關閉。這項設定與選擇模型服務是兩件事。

## 04. 實際應用情境

1. 比較三份開源工具介紹，輸出支援平台、下載入口與原句，缺漏欄位保持空白。
2. 將自有教學網站的課程頁整理成同一張表，核對每堂課是否對應正確章節。
3. 追蹤產品頁改版，分別記錄真實條件變更和單純版面移動造成的擷取差異。

## 05. 安裝與使用方式

1. 在獨立 Python 環境依官方說明安裝 `pip install scrapegraphai`，需要瀏覽器時執行 `playwright install`。
2. 選定模型服務。沿用 README 的 Ollama 範例時需先備妥對應模型，再將 SmartScraperGraph 的來源換成自己的測試頁。
3. 指定輸出欄位與缺值處理方式，先跑一頁再換三種版型。逐欄對照原文，檢查錯誤是否集中在特定網頁。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Crawl4AI|希望先保留可閱讀的 Markdown 全文|欄位摘要需另設規則 |
| Scrapling|自己的頁面結構穩定、欄位固定|改版要重新驗證選取結果 |
| 手動整理|只有少量頁面且條件模糊|每次更新都得重新閱讀 |

## 07. 綜合評價

**適合異質來源的小批次比較。** 先看缺值和引用能不能相信。若十個欄位有一半還要重讀整頁才能確認，先保存原文再人工填表會更省時。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **80** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/ScrapeGraphAI/Scrapegraph-ai/blob/194055e203afce41ed4e70365dbc416bad756115/README.md) · [專案快照 194055e](https://github.com/ScrapeGraphAI/Scrapegraph-ai/tree/194055e203afce41ed4e70365dbc416bad756115) · [回收藏首頁](../README.md)
