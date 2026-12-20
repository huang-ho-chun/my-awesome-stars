---
title: "Flint Chart"
repository: microsoft/flint-chart
category: AI Agent & 大模型
tags: [Agent Skills, 用欄位意義產生可查讀的圖表]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 9d795c4aa9eb05796b392ae4af8fbdc12b072788
tested: false
feature_count: 8
research_level: A
research_status: completed
score: 89
priority: P2
confidence: 中
---

# Flint Chart｜用欄位意義產生可查讀的圖表

**89 / 100 · P2**　[官方專案](https://github.com/microsoft/flint-chart) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [語意型別](#語意型別)
- [圖形和欄位對應](#圖形和欄位對應)
- [跨後端規格](#跨後端規格)
- [主題與配色](#主題與配色)
- [讀值與連動](#讀值與連動)
- [地圖與版面](#地圖與版面)
- [對話式製圖](#對話式製圖)
- [程式內使用](#程式內使用)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/microsoft/flint-chart/blob/9d795c4aa9eb05796b392ae4af8fbdc12b072788/README.md) · [下載快照](https://github.com/microsoft/flint-chart/archive/9d795c4aa9eb05796b392ae4af8fbdc12b072788.zip) |
| 類型 | 圖表描述工具與 MCP 服務 |
| 平台 | Node.js、支援 MCP 的助理，React 可選 |
| 費用 | 本機函式庫可直接安裝，託管條件與模型費用另查 |
| 中文 | 可提供中文欄名，字型與格式需驗收 |
| 離線 | 本機函式庫可用本地資料，託管服務需連線 |
| 硬體 | 依資料量與輸出方式，未列 GPU 門檻 |
| 維護 | [查核版本 9d795c4](https://github.com/microsoft/flint-chart/tree/9d795c4aa9eb05796b392ae4af8fbdc12b072788) · [歷史紀錄](https://github.com/microsoft/flint-chart/commits/9d795c4aa9eb05796b392ae4af8fbdc12b072788/)，未推定發版週期 |

## 02. 專案介紹

Flint 是給開發者與 AI Agent 使用的圖表描述層。Agent 描述資料欄位的**意義**、想比較的項目與圖表形式，Flint 再處理版面、刻度、標籤、圖例和風格，輸出給 Vega-Lite、ECharts、Chart.js、Plotly 或 Excel 等後端。它不是取代所有圖表函式庫，而是減少 Agent 每次從頭決定細部設定。

例如同一張表裡有月份、處理時間與名次，三者看起來都能用數字表示，卻不能共用同一套排序和刻度。可以先把每個欄位的意思講清楚，再要求畫出趨勢和比較圖，最後對照原表核對三筆資料。

## 03. 功能詳細介紹

### 語意型別

將月份標成 YearMonth、名次標成 Rank、變化量標成 Delta。這些描述可協助判斷如何解析欄位、安排刻度與呈現單位，避免把月份當成普通文字排序。

### 圖形和欄位對應

先從[圖例庫](https://microsoft.github.io/flint-chart/#/gallery)挑選圖形，再指定哪一欄放在橫軸、縱軸或系列。不同資料量會影響標籤間距，輸出後特別檢查長名稱和極端值。

### 跨後端規格

同一份圖表規格可轉成不同後端的表示。若一份報告要供試算表和網頁使用，先核對兩邊的刻度、排序與缺值處理，再決定要不要保留額外互動。

### 主題與配色

可以直接使用預設主題或延伸既有設定，讓同一系列在每張圖都有固定辨識方式。先在[主題預覽](https://microsoft.github.io/flint-chart/#/themes)試看顏色是否適合投影與列印。

### 讀值與連動

指向讀值、圖例開關與框選範圍可讓讀者自行追查異常月份。應用程式也能接收互動事件更新其他圖表。交付 PNG 時需另列關鍵數值，靜態圖無法保留操作。

### 地圖與版面

[1.1 發行說明](https://github.com/microsoft/flint-chart/releases/tag/1.1) 加入地圖、地球、路線、標註點與自訂邊界，以及適應畫布和就近標註。以區域資料作圖前需確認名稱和邊界能配對。

### 對話式製圖

透過 MCP 可列出支援圖表、描述比較方法，再由宿主顯示互動圖或回傳 PNG、SVG 或原生規格。若聊天介面無法顯示互動內容，可先匯出靜態版本核對資料。

### 程式內使用

`npm install flint-chart` 提供函式庫，React 只有採用對應元件才需要。適合每週更新固定格式的資料，先完成一份欄位與圖形對應，再用另一週的檔案確認是否能沿用。

## 04. 實際應用情境

1. 月報比較處理時間的中位數和高峰。
2. 把同一次測試的吞吐量和名次分成兩張圖。
3. 用框選縮小異常日期範圍，再回原始表格確認。

## 05. 安裝與使用方式

1. 參考 [MCP 指南](https://microsoft.github.io/flint-chart/#/mcp)，本機 stdio 使用 `npx -y flint-chart-mcp`，託管選項為 `https://flint.data-formulator.ai/mcp`。
2. 請助理先列支援的圖表，再輸入兩筆虛構月份和人數，要求畫折線圖。
3. 交換兩列資料的輸入順序，重新繪圖並確認月份仍按時間排列，匯出 SVG 核對數字。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Flint | 多套報告需要相同欄位規則 | 要先定義資料意思 |
| 試算表 | 一次性人工製圖 | 每次需調整版面 |
| 直接使用 ECharts | 自訂互動非常細 | 需自己維護設定 |

## 07. 綜合評價

**適合拿重複出現的月報試跑。** 先確認換一份資料仍能正確處理日期、單位與負值。若每月只更新一張固定圖，現有試算表已能自動更新就不用遷移。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **89** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/microsoft/flint-chart/blob/9d795c4aa9eb05796b392ae4af8fbdc12b072788/README.md) · [版本 9d795c4](https://github.com/microsoft/flint-chart/tree/9d795c4aa9eb05796b392ae4af8fbdc12b072788) · 查核於 2026-12-19，未安裝或執行。
