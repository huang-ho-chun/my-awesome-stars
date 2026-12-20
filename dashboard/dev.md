# 開發工具與效率｜23 個專案

[回收藏首頁](../README.md) · [學習資源](learning.md) · [AI Agent 與大模型](ai.md) · [設計與可視化](design.md) · [RAG 與知識管理](rag.md)

2026-12-20 核對官方文件，共整理 210 項功能。分數依日常使用、Windows 適用性與預估維護成本評估，P1 代表優先試用。本次未安裝或實測。

## 依手上的工作選工具

| 想解決的事 | 先讀 | 第一次如何確認效果 |
|---|---|---|
| 把一篇長教學留在 Obsidian | [Crawl4AI](../research-notes/unclecode--crawl4ai.md) | 選一篇有程式碼、表格與文末限制的教學。比較完整轉檔和清理版，確認註腳、來源網址與版本沒有消失。 |
| 比較不同網站上的同一組資訊 | [ScrapeGraphAI](../research-notes/ScrapeGraphAI--Scrapegraph-ai.md) | 準備三頁，其中一頁故意缺少平台說明。要求列出支援平台與原句，檢查有沒有憑空補值。 |
| 已經有 HTML 封存檔 | [Scrapling](../research-notes/D4Vinci--Scrapling.md) | 讀取同一網站改版前後的檔案，確認文章標題沒有錯配到側欄連結。 |
| 替 X 書籤補圖和影片 | [Media Harvest](../research-notes/EltonChou--TwitterMediaHarvest.md) | 用三篇可保存的單圖、多圖和影片測試，從筆記連回貼文及本機附件，逐一對帳。 |
| 保存自己的 Instagram 作品 | [Instaloader](../research-notes/instaloader--instaloader.md) | 分開計算貼文、圖片和影片數。挑一個有舊缺件的範例，檢查只更新新貼文會遺漏什麼。 |
| 決定下一個自動化點子是否要做 | [Spec Kit](../research-notes/github--spec-kit.md) | 請它列出最小範圍、未知條件和驗收例子。三者若能直接用來決定是否開工，就值得留下。 |
| 檢查筆記間的連結 | [CodeFlow](../research-notes/braedonsaunders--codeflow.md)、[Graphify](../research-notes/Graphify-Labs--graphify.md) | 準備五篇公開筆記，兩篇互連、兩篇同主題但沒連、一篇無關。先找已寫出的連結，再看語意分析能否補出合理關係。 |
| 不讀原始碼也想知道修改影響 | [Floorplan](../research-notes/haydenschmitty--floorplan.md)、[Birdview](../research-notes/Qiuner--birdview.md) | 用自己熟悉的流程，請工具標出變更會影響哪些畫面，再回到實際介面核對。 |
| 把一頁 Markdown 分享給別人 | [Arya](../research-notes/nicejade--markdown-online-editor.md) | 用公開範例輸出 Word 和 PDF，在第二個閱讀器檢查繁中、表格、換頁與超連結。 |

## 先核對使用環境

- [Recensa](../research-notes/S40911120--recensa.md) 處理 Claude Code 紀錄。若只有其他工具的歷史檔，先確認相容性。單純查閱建議使用唯讀掛載，因為刪除功能會影響原始紀錄。
- [ownscribe 中文語音辨識分支](../research-notes/nczz--ownscribe.md) 的中文會議方案以 Apple Silicon Mac 為主，Windows 使用者可以先略過。
- [CloakBrowser](../research-notes/CloakHQ--CloakBrowser.md) 與 [patchright-enhanced](../research-notes/whaleyxbt--patchright-enhanced.md) 只評估用途、平台和成熟度。一般文章整理先比較轉檔品質，自有網站驗收以一般瀏覽器的結果為基準。

## 依收藏順序查找

### 程式碼審查與品質

| 專案 | 使用方向 | 功能 | 優先度 |
|---|---|---|---|
| [Fast Anything](../research-notes/EL4CTEO--fast-anything.md) | 用相同輸出與重複計時，判斷效能修改值不值得套用 | [7 項](../research-notes/EL4CTEO--fast-anything.md#03-功能詳細介紹) | P2 · 80 |
| [Codex Security](../research-notes/openai--codex-security.md) | 讀懂安全報告的涵蓋範圍，追蹤修補與驗證結果 | [7 項](../research-notes/openai--codex-security.md#03-功能詳細介紹) | P4 · 66 |
| [Open Code Review](../research-notes/alibaba--open-code-review.md) | 整理 Git 變更審閱範圍，讓意見能對回檔案與行號 | [7 項](../research-notes/alibaba--open-code-review.md#03-功能詳細介紹) | P3 · 79 |
| [Spec Kit](../research-notes/github--spec-kit.md) | 先評估點子，再把需求、任務和驗收結果留在同一個專案 | [8 項](../research-notes/github--spec-kit.md#03-功能詳細介紹) | P2 · 89 |
| [ECC](../research-notes/affaan-m--ECC.md) | 按需選用代理程式工作流程，保留跨工具的交接筆記 | [9 項](../research-notes/affaan-m--ECC.md#03-功能詳細介紹) | P2 · 82 |

### 程式理解

| 專案 | 使用方向 | 功能 | 優先度 |
|---|---|---|---|
| [Floorplan](../research-notes/haydenschmitty--floorplan.md) | 從熟悉的畫面看懂應用程式如何運作 | [10 項](../research-notes/haydenschmitty--floorplan.md#03-功能詳細介紹) | P2 · 85 |
| [Graphify](../research-notes/Graphify-Labs--graphify.md) | 從文件和影音找出概念關聯並產生可查詢的知識圖 | [13 項](../research-notes/Graphify-Labs--graphify.md#03-功能詳細介紹) | P1 · 91 |
| [REA](../research-notes/morluto--rea.md) | 整理既有軟體功能的觀察證據與未知條件 | [8 項](../research-notes/morluto--rea.md#03-功能詳細介紹) | P5 · 53 |
| [CodeFlow](../research-notes/braedonsaunders--codeflow.md) | 用瀏覽器查看專案依賴與筆記之間的連結 | [11 項](../research-notes/braedonsaunders--codeflow.md#03-功能詳細介紹) | P1 · 90 |
| [Birdview](../research-notes/Qiuner--birdview.md) | 先看助手預計更動的範圍、根據與待確認事項 | [10 項](../research-notes/Qiuner--birdview.md#03-功能詳細介紹) | P2 · 88 |
| [Ix](../research-notes/ix-infrastructure--Ix.md) | 保存本機專案關係圖並反覆查詢修改影響 | [10 項](../research-notes/ix-infrastructure--Ix.md#03-功能詳細介紹) | P3 · 76 |
| [Trail-code（原 Graft）](../research-notes/trailhq--Graft.md) | 讓助手查專案地圖並沿用過往決策 | [15 項](../research-notes/trailhq--Graft.md#03-功能詳細介紹) | P2 · 85 |

### 內容擷取與爬蟲

| 專案 | 使用方向 | 功能 | 優先度 |
|---|---|---|---|
| [ScrapeGraphAI](../research-notes/ScrapeGraphAI--Scrapegraph-ai.md) | 用自然語言從不同版型的網頁擷取同一組欄位 | [7 項](../research-notes/ScrapeGraphAI--Scrapegraph-ai.md#03-功能詳細介紹) | P2 · 80 |
| [Crawl4AI](../research-notes/unclecode--crawl4ai.md) | 將網頁轉成保留標題、表格與來源連結的 Markdown | [8 項](../research-notes/unclecode--crawl4ai.md#03-功能詳細介紹) | P1 · 93 |
| [Scrapling](../research-notes/D4Vinci--Scrapling.md) | 從已保存的 HTML 找出固定欄位並比對改版差異 | [5 項](../research-notes/D4Vinci--Scrapling.md#03-功能詳細介紹) | P3 · 78 |
| [Instaloader](../research-notes/instaloader--instaloader.md) | 替自己的 Instagram 內容建立可續傳的本機備份 | [7 項](../research-notes/instaloader--instaloader.md#03-功能詳細介紹) | P2 · 82 |
| [Media Harvest](../research-notes/EltonChou--TwitterMediaHarvest.md) | 在瀏覽 X 貼文時保存原尺寸圖片與影片 | [5 項](../research-notes/EltonChou--TwitterMediaHarvest.md#03-功能詳細介紹) | P2 · 89 |
| [CloakBrowser](../research-notes/CloakHQ--CloakBrowser.md) | 判斷特殊瀏覽器環境是否適合自己的網頁測試 | [5 項](../research-notes/CloakHQ--CloakBrowser.md#03-功能詳細介紹) | P5 · 40 |
| [patchright-enhanced](../research-notes/whaleyxbt--patchright-enhanced.md) | 辨別瀏覽器自動化專案的現有能力與未完成規劃 | [5 項](../research-notes/whaleyxbt--patchright-enhanced.md#03-功能詳細介紹) | P5 · 30 |

### 會議與記錄

| 專案 | 使用方向 | 功能 | 優先度 |
|---|---|---|---|
| [Recensa](../research-notes/S40911120--recensa.md) | 搜尋 Claude Code 歷史對話，追溯工具操作與檔案變更 | [12 項](../research-notes/S40911120--recensa.md#03-功能詳細介紹) | P4 · 66 |
| [ownscribe 中文語音辨識分支](../research-notes/nczz--ownscribe.md) | 在 Mac 顯示繁中會議字幕並製作分人逐字稿 | [9 項](../research-notes/nczz--ownscribe.md#03-功能詳細介紹) | P4 · 69 |

### 編輯與排版

| 專案 | 使用方向 | 功能 | 優先度 |
|---|---|---|---|
| [Arya](../research-notes/nicejade--markdown-online-editor.md) | 把 Markdown 草稿排成可分享的 PDF 和 Word 文件 | [23 項](../research-notes/nicejade--markdown-online-editor.md#03-功能詳細介紹) | P3 · 72 |
| [commentflow](../research-notes/sysprog21--commentflow.md) | 先預覽註解換行差異，再整理原始檔中的說明文字 | [9 項](../research-notes/sysprog21--commentflow.md#03-功能詳細介紹) | P3 · 70 |
