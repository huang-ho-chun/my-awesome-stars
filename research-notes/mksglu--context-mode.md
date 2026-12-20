---
title: "Context Mode"
repository: mksglu/context-mode
category: AI Agent & 大模型
tags: [上下文管理, Agent 工具]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 3b0223d2fa37bfa21d1144201364c599ffc9549b
tested: false
confidence: 中
feature_count: 9
score: 92
priority: P1
---

# Context Mode｜讓代理從長日誌取回相關片段

**92 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/mksglu/context-mode) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [限制回傳內容](#限制回傳內容)
- [批次執行與搜尋](#批次執行與搜尋)
- [建立專案索引](#建立專案索引)
- [搜尋片段](#搜尋片段)
- [接續工作](#接續工作)
- [統計節省量](#統計節省量)
- [診斷與升級](#診斷與升級)
- [清除索引](#清除索引)
- [託管服務](#託管服務)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/mksglu/context-mode/blob/3b0223d2fa37bfa21d1144201364c599ffc9549b/README.md) · [發行頁](https://github.com/mksglu/context-mode/releases) |
| 類型 | 上下文管理 |
| 平台 | Node.js 24.15.0 以上，Windows 另需 Git for Windows |
| 費用 | 本機外掛免費，託管 Gateway 與模型另計 |
| 中文 | 搜尋中文斷詞效果待測 |
| 離線 | 本機索引可在本機使用，擷取網址需連網 |
| 硬體 | 預留索引磁碟空間，未見統一最低記憶體 |
| 維護 | 查核版本提交於 2026-12-19，可查[變更紀錄](https://github.com/mksglu/context-mode/commits/3b0223d2fa37bfa21d1144201364c599ffc9549b/) |

## 02. 專案介紹

測試跑完留下數萬行紀錄，真正要找的可能只有第一次失敗前後的幾行。Context Mode 讓工具先處理大量資料，代理帶著問題查詢，只取回回答需要的片段。同一份檔案可重複查詢，從錯誤代碼一路回到當時的操作。

適合要反覆比對長文件、終端輸出與測試報告的人。若一開始就知道完整關鍵字，直接搜尋原檔可能更省事。判斷這套外掛有沒有幫助時，除了看少送了多少文字，也要確認罕見錯誤、先後順序和原始位置能否完整保留。

## 03. 功能詳細介紹

### 限制回傳內容

`ctx_execute` 讓命令在隔離的執行環境處理資料，只把印出的結果交回代理。例如先計算各類錯誤數量，再針對少見的那一種取回原文，避免數千行相同警告搶走篇幅。

### 批次執行與搜尋

`ctx_batch` 可一次執行多個查詢、建立索引並擷取相關結果。比對兩次測試時先替輸出取不同來源名稱，讓後續回答能指出哪一批多了異常。

### 建立專案索引

`ctx_index` 接受檔案、文字與網址，將資料放入專案資料庫。一次匯入規格與測試紀錄後，可以交替查條件與實際值。文件更新後須確認搜尋讀到的是哪個版本。

### 搜尋片段

`ctx_search` 從本機索引尋找相關內容。以錯誤編號、時間或同義詞分別查詢，再回原檔核對附近行號。搜尋沒有命中時，仍要排除索引缺項和詞彙差異。

### 接續工作

`ctx_resume` 能提供最多 2,048 位元組的狀態摘要，或依序號讀取完整的一筆。長任務恢復後先確認上一個已完成的動作，資料本體仍要從原來源查回。

### 統計節省量

`ctx_stats` 顯示有多少工具輸出留在上下文之外。可用同一份檔案比較兩種流程的回傳量。這個數字衡量資料量，無法直接推算訂閱額度或回答正確率。

### 診斷與升級

`ctx_doctor` 逐項列出檢查結果與修正方式，`ctx_upgrade` 處理安裝、升級和移除。若工具可見但沒有自動接手長輸出，要另外確認宿主的掛鉤是否啟用。

### 清除索引

`ctx_purge` 可依工作階段、來源或專案移除索引資料。清理前先核對資料範圍，更新一份報告時只處理相關來源，避免其他查詢也失去依據。

### 託管服務

官方另提供 Gateway。僅想減少本機輸出時先用外掛即可。託管方案的帳戶、運作位置和費用需另看服務說明，別將兩者的設定混在一起。

## 04. 實際應用情境

1. 在日誌裡放入一個已知異常，要求從索引回報時間與原文。
2. 將兩個版本的說明文件分別索引，查同一參數的預設值。
3. 重開工作階段，核對上次最後查到的來源能否找回。

## 05. 安裝與使用方式

1. 先核對 Node.js 版本與 [宿主安裝說明](https://github.com/mksglu/context-mode/blob/3b0223d2fa37bfa21d1144201364c599ffc9549b/docs/install/README.md)。Windows 確認已能使用 Git Bash。
2. 使用 Codex 時依序執行 `codex plugin marketplace add mksglu/context-mode` 與 `codex plugin add context-mode@context-mode`，審閱掛鉤，依官方流程使用 `npm i -g context-mode` 和 `context-mode setup --agents codex` 完成設定。
3. 重開工作階段，檢查 `codex mcp list`、`ctx_doctor` 與 `$ctx-stats`。用一份已知答案的測試檔比較搜尋結果。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 直接搜尋文字|已知關鍵字與檔名|維護少，跨檔關聯要自己追 |
| Headroom|想先縮短大量模型輸入|需驗證壓縮後的保真程度 |

## 07. 綜合評價

**值得優先試長日誌。** 驗收時同時記錄少送的資料量和漏掉的錯誤數。若無法重現完整錯誤時間線，保留原始搜尋流程。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **92** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/mksglu/context-mode/blob/3b0223d2fa37bfa21d1144201364c599ffc9549b/README.md) · [專案快照 3b0223d](https://github.com/mksglu/context-mode/tree/3b0223d2fa37bfa21d1144201364c599ffc9549b) · [回收藏首頁](../README.md)
