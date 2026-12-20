---
title: "Diagram Design"
repository: cathrynlavery/diagram-design
category: AI Agent & 大模型
tags: [Agent Skills, 讓同一張圖適合文件與投影]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: ff5f21a83c6d9376c111024d0fa8f375c01627fd
tested: false
feature_count: 8
research_level: A
research_status: completed
score: 89
priority: P2
confidence: 中
---

# Diagram Design｜讓同一張圖適合文件與投影

**89 / 100 · P2**　[官方專案](https://github.com/cathrynlavery/diagram-design) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [圖庫與版型](#圖庫與版型)
- [品牌設定](#品牌設定)
- [對比與離線字型](#對比與離線字型)
- [匯入既有圖](#匯入既有圖)
- [格式與尺寸](#格式與尺寸)
- [細節與受眾](#細節與受眾)
- [互動與動態](#互動與動態)
- [交付與驗證](#交付與驗證)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/cathrynlavery/diagram-design/blob/ff5f21a83c6d9376c111024d0fa8f375c01627fd/README.md) · [下載快照](https://github.com/cathrynlavery/diagram-design/archive/ff5f21a83c6d9376c111024d0fa8f375c01627fd.zip) |
| 類型 | 視覺圖解技能 |
| 平台 | 支援 Skills 的助理，瀏覽器可檢視靜態成品 |
| 費用 | 模型依宿主，匯出視安裝方式而定 |
| 中文 | 可處理中文檔名，中文字型需驗收 |
| 離線 | 靜態圖可離線，擷取品牌資料另需來源 |
| 硬體 | 未列最低硬體需求 |
| 維護 | [查核版本 ff5f21a](https://github.com/cathrynlavery/diagram-design/tree/ff5f21a83c6d9376c111024d0fa8f375c01627fd) · [歷史紀錄](https://github.com/cathrynlavery/diagram-design/commits/ff5f21a83c6d9376c111024d0fa8f375c01627fd/)，未推定發版週期 |

## 02. 專案介紹

提供多種編輯式圖解類型與視覺規則的 Agent Skill。適合把測試流程、決策路徑或系統架構做成較清楚的對外說明圖。與 archify 相比，重心較偏版型、品牌與可讀性。

例如同一張資料同步流程圖要放進操作手冊、簡報和直式社群貼文。手冊要保留錯誤分支，簡報只需要看出負責誰和最容易卡住的地方，社群則可能只講一個步驟。這時應該先決定每種圖想傳達的訊息，再挑輸出尺寸和細節，別直接把密集的原圖縮小。

## 03. 功能詳細介紹

### 圖庫與版型

官方列出 54 種圖解，每種具簡潔淺色、簡潔深色與完整編輯式三種靜態變體。從[範例圖庫](https://github.com/cathrynlavery/diagram-design/blob/ff5f21a83c6d9376c111024d0fa8f375c01627fd/skills/diagram-design/assets/index.html)比對架構、流程或時序的需求，先找最能表達關係的版型。

### 品牌設定

首次建立品牌時可從提供的材料整理配色與字型，另有手動覆寫與多客戶工作方式。將同一份資料套到兩個不同品牌時，應確認名稱、字體與來源沒有混用。

### 對比與離線字型

內含對比檢查與離線字型選項。中文圖解除了看顏色，也要確認使用者沒有相同字體時的替代效果，尤其是窄節點的換行與投影時最小的註腳。

### 匯入既有圖

可讀取 draw.io、Mermaid、Excalidraw 和 PlantUML 等來源。轉換後會有保留度紀錄，宜照原圖核對箭頭方向、分支與被合併的節點，再當作正式版本。

### 格式與尺寸

可選 HTML、SVG、PNG 或 HTML 加 PNG，並有文章、投影片、社群、橫式列印等尺寸。輸出簡報時會重新考慮字級和畫布，適合相同內容在不同媒體上閱讀。

### 細節與受眾

faithful、balanced、simplified 分別以 24、9、7 個節點為上限。另可依工程、混合或主管讀者調整措辭。若要保留步驟數量但讓名詞更易懂，優先改受眾。

### 互動與動態

架構與資料流可做成互動文件，也能依語意安排選用的動態效果。若成品需要列印，先確認單靠節點文字與箭頭就能判讀，避免關鍵訊息只在播放時出現。

### 交付與驗證

SVG 適合交給設計工具，PNG 適合貼到投影片。另有 MCP 服務和 GitHub Actions 檢查，長期維護時可用來找出文字溢出、幾何尺寸與排版問題。

## 04. 實際應用情境

1. 把既有流程圖轉成 16 比 9 簡報。
2. 同一張圖產出工程版與非技術主管版。
3. 中文標籤變長後重新驗證方框和箭頭。

## 05. 安裝與使用方式

1. 免安裝可先下載解壓並在 Windows 瀏覽器開啟 `skills/diagram-design/assets/index.html`。
2. 需要建立圖表可用 `npx skills add cathrynlavery/diagram-design`。單裝技能未必有完整外掛的匯出指令。
3. 以五個步驟的流程圖產出 HTML 與 PNG，逐張確認文字、顏色、分支和箭頭都能讀清。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Diagram Design | 同圖多種版面 | 需檢查簡化後的資訊 |
| Archify | 追查架構路徑 | 更適合互動查詢 |
| 簡報形狀工具 | 臨時手動畫幾個節點 | 日後須自行維護 |

## 07. 綜合評價

**適合同一張圖需要交付多種版面的時候。** 最值得試的是從既有 Mermaid 圖產生簡報，再對照保留度紀錄。若每次都要手動重畫關係，直接保留原圖會更有效率。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **89** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/cathrynlavery/diagram-design/blob/ff5f21a83c6d9376c111024d0fa8f375c01627fd/README.md) · [版本 ff5f21a](https://github.com/cathrynlavery/diagram-design/tree/ff5f21a83c6d9376c111024d0fa8f375c01627fd) · 查核於 2026-12-19，未安裝或執行。
