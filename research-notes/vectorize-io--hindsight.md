---
title: "Hindsight"
repository: vectorize-io/hindsight
category: RAG & 知識管理
tags: [記憶服務, 知識庫管理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 8fab6bae82c5f10056434c5b014df2dbd7fc7b5c
tested: false
confidence: 中
feature_count: 12
score: 89
priority: P2
---

# Hindsight｜保存決策經過並從累積證據更新專案摘要

**89 / 100 · P2 · ★★★★**　[官方專案](https://github.com/vectorize-io/hindsight) · [分類導覽](../dashboard/rag.md)

上手門檻 **中高** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 12 項功能索引</summary>

- [按專案分開記憶庫](#按專案分開記憶庫)
- [寫入事件與背景](#寫入事件與背景)
- [找回特定日期的紀錄](#找回特定日期的紀錄)
- [綜合多次經驗](#綜合多次經驗)
- [檢查歸納觀察的證據](#檢查歸納觀察的證據)
- [定期維護固定問題的答案](#定期維護固定問題的答案)
- [把摘要寫成筆記頁面](#把摘要寫成筆記頁面)
- [篩選多位使用者的紀錄](#篩選多位使用者的紀錄)
- [在寫入前過濾資料](#在寫入前過濾資料)
- [選擇推理與排序服務](#選擇推理與排序服務)
- [將記憶功能交給助手](#將記憶功能交給助手)
- [部署與維護服務](#部署與維護服務)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/vectorize-io/hindsight/blob/8fab6bae82c5f10056434c5b014df2dbd7fc7b5c/README.md) · [發行頁](https://github.com/vectorize-io/hindsight/releases) |
| 類型 | 記憶服務 |
| 平台 | Windows x64、Linux、macOS，可用 Docker、Python 或託管服務 |
| 費用 | 自架另計運算和模型，雲端依用量 |
| 中文 | 文件描述保留輸入語言與原始人名，繁中待驗 |
| 離線 | 可選本機模型，離線部署需另備模型 |
| 硬體 | 未列統一規格，取決於部署方式 |
| 維護 | 2026-12-19，可查[變更紀錄](https://github.com/vectorize-io/hindsight/commits/8fab6bae82c5f10056434c5b014df2dbd7fc7b5c/) |

## 02. 專案介紹

上個月決定暫緩某項工具，本月又因為新增離線功能改變主意。只搜尋專案名稱會同時找到兩種結論，卻不一定看得出是哪個條件改變了。Hindsight 讓助手把事件、時間、背景與相關人物存進專用記憶庫，日後能找回當時的紀錄，也能從多次經驗歸納新的判斷。

特別值得留意的是 Pages。先寫下一個會反覆追問的問題，例如「哪些工具已經試過，何時值得重測」，系統能持續整理答案，並將頁面輸出為 Markdown。有意接進個人筆記時，先單向輸出到測試目錄，核對摘要與證據，再評估是否適合長期使用。

## 03. 功能詳細介紹

### 按專案分開記憶庫

用不同 bank_id 建立彼此獨立的記憶庫，透過[範本](https://hindsight.ai/oss/developer/api/bank-templates)重用設定。可以提供背景及調整懷疑、照字面理解、同理等傾向，觀察同樣資料下綜合分析如何改變。

### 寫入事件與背景

[Retain](https://hindsight.ai/oss/developer/retain) 接收內容、脈絡及時間戳記，模型會抽取事實、時間、實體及關係。可將「工具文件宣稱支援離線」與「我在斷網後實測失敗」分開保存。若配置雲端模型，寫入當下就可能傳送原文。

### 找回特定日期的紀錄

[Recall](https://hindsight.ai/oss/developer/retrieval) 同時利用語意、BM25 關鍵字、關係圖和時間範圍查詢，合併後依相關度重排，再依輸入長度取捨。問題裡加上月份、專案名和事件，較容易分開不同階段的結果。

### 綜合多次經驗

Reflect 適合問「前幾次暫緩實測的共同原因是什麼」。先用 recall 找出相關日期和紀錄，再比對綜合推論。若只想查當時用了哪個版本，直接查回原文即可，能省下額外推理成本。

### 檢查歸納觀察的證據

[Observations](https://hindsight.ai/oss/developer/observations) 會把相關事實合併成觀察，保留引文與支持筆數。新資料可強化或削弱原判斷。先查看引文是否來自獨立事件，避免把同一份公告的多次轉貼當成多次驗證。

### 定期維護固定問題的答案

[Mental Models](https://hindsight.ai/oss/developer/mental-models) 可預先建立常問問題，記憶增加時由背景程序重寫答案。直接讀取既有答案不需要重新叫用模型，適合開啟新工作階段時快速了解進度。剛更新資料時先留意整理是否完成。

### 把摘要寫成筆記頁面

[Pages](https://hindsight.ai/oss/developer/pages) 以名稱和問題建立可搜尋的持續更新文件，支援資料夾與輸出一般 Markdown。先選獨立目錄，確認再次產生頁面後人工補充會如何處理。README 未承諾與 Obsidian 雙向同步。

### 篩選多位使用者的紀錄

寫入對話或工具結果時可附中繼資料，查詢原始記憶和整理模型時再依使用者篩選。需要明確分開的專案可直接分庫。多語內容會盡量保留原文字形，建議檢查繁簡異名是否被誤併。

### 在寫入前過濾資料

每個記憶庫可以選擇開啟 [Memory Defense](https://hindsight.ai/oss/developer/memory-defense)，以規則偵測敏感字串和個資，決定遮蔽或拒收。規則無法涵蓋每個人的私人資訊，匯入前仍要先挑選必要內容。

### 選擇推理與排序服務

透過 HINDSIGHT_API_LLM_PROVIDER 可指定 Ollama、LM Studio、llama.cpp 或代管供應商。另有決策模型、向量模型與重排模型可自架或選代管，分攤重複的小判斷。要全程保留本機時應逐一確認各環節端點。

### 將記憶功能交給助手

內建 MCP 端點為 `http://localhost:8888/mcp/{bank_id}/`，依記憶庫提供 retain、recall、reflect。也有 Python、Node.js、常駐命令列與自動存取記憶的包裝工具。剛開始建議只手動寫入測試紀錄，較容易追溯資料來源。

### 部署與維護服務

單機可用 Docker 持久化資料卷、pip 或 Python 內嵌版，亦可搭配外部 PostgreSQL、Kubernetes 或代管服務。用[監控介面](https://hindsight.ai/oss/developer/monitoring)查模型用量和延遲，Webhooks 可接收寫入及更新事件，[管理工具](https://hindsight.ai/oss/developer/admin-cli)則能處理卡住的作業。

## 04. 實際應用情境

1. 為同一個專案記錄兩次不同日期的試用結論，查詢當月判斷與目前建議是否分得清楚。
2. 為歷次簡報工具實測建立固定問題，從觀察引文查出「必須能修改圖表資料」出現過幾次。
3. 建立一頁研究待辦並輸出到獨立目錄，以 Obsidian 閱讀，新增一筆決策後再核對更新結果。

## 05. 安裝與使用方式

1. 依[安裝指南](https://hindsight.ai/oss/developer/installation)選 Windows x64 或 Docker。單機容器的 API 使用 8888，管理介面使用 9999，將 `hindsight-data` 掛到 `/home/hindsight/.pg0` 保存資料。
2. 官方 Docker 範例採外部模型。若要留在本機，先查[模型配置](https://hindsight.ai/oss/developer/models)並確認容器能連到所選本機服務。Windows 使用 PowerShell 需改用對應環境變數語法。
3. 開啟 `http://localhost:9999`，用測試庫和指定該庫的 MCP 或官方客戶端，分別寫入兩筆有日期的虛構紀錄。
4. 依序執行 recall 與 reflect，檢查觀察引文、摘要及重啟後的保存結果。需確認完全離線時，依官方離線部署說明完成模型準備後再測。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Supermemory|希望外掛主動帶入個人偏好|要檢查長期觀察的證據鏈需另看產品支援 |
| Obsidian 決策日誌|每一個理由都想自行確認|固定問題的答案需要手動更新 |

## 07. 綜合評價

**適合優先驗證 Pages 和證據引文。** 若能維持一份有依據的最新決策頁，對第二大腦很有價值。若只想保存幾項永遠不變的偏好，維護整套服務就比較費事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **89** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/vectorize-io/hindsight/blob/8fab6bae82c5f10056434c5b014df2dbd7fc7b5c/README.md) · [專案快照 8fab6ba](https://github.com/vectorize-io/hindsight/tree/8fab6bae82c5f10056434c5b014df2dbd7fc7b5c) · [回收藏首頁](../README.md)
