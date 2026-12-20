---
title: "RAGFlow"
repository: infiniflow/ragflow
category: RAG & 知識管理
tags: [知識庫平台, RAG 引擎]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 99b71423cfb31fbd251592837c3c4bc8c7ff2cbb
tested: false
confidence: 中
feature_count: 10
score: 88
priority: P2
---

# RAGFlow｜檢查文件切段、追溯回答來源並整理知識庫

**88 / 100 · P2 · ★★★★**　[官方專案](https://github.com/infiniflow/ragflow) · [分類導覽](../dashboard/rag.md)

上手門檻 **中高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [匯入不同格式的材料](#匯入不同格式的材料)
- [透過網站與資料庫更新](#透過網站與資料庫更新)
- [選擇切段範本並人工檢查](#選擇切段範本並人工檢查)
- [分配模型與重新排序](#分配模型與重新排序)
- [調整多輪檢索深度](#調整多輪檢索深度)
- [逐段回查引用](#逐段回查引用)
- [將文件編成不同形式的知識](#將文件編成不同形式的知識)
- [更新及重新產生整理成果](#更新及重新產生整理成果)
- [讓其他工具查詢知識庫](#讓其他工具查詢知識庫)
- [調整文件引擎與保留資料](#調整文件引擎與保留資料)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/infiniflow/ragflow/blob/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/README.md) · [發行頁](https://github.com/infiniflow/ragflow/releases) |
| 類型 | 知識庫平台 |
| 平台 | Docker 部署，Windows 需確認 Docker 主機，該版文件註明不支援 macOS |
| 費用 | 可自架，模型和資料來源服務另計 |
| 中文 | 有中文文件，繁中辨識需驗證 |
| 離線 | 可自架，需另核對模型與資料來源端點 |
| 硬體 | 建議起點 4 核心、16 GB 記憶體、50 GB 可用磁碟 |
| 維護 | 2026-12-19，可查[變更紀錄](https://github.com/infiniflow/ragflow/commits/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/) |

## 02. 專案介紹

如果問答系統把表格第二列的費用配到第一列的工具上，單看回答很難判斷是模型誤讀，還是文件早在切段時就被拆錯。RAGFlow 提供文件解析、分段預覽、搜尋與引用檢查，能沿著一個錯誤答案回頭查看實際取出的片段。

除了問答，也能把單份文件或整個資料集整理成百科、時間軸、樹狀結構或心智圖。對既有 GitHub 收藏而言，值得測試的是能否保留每篇筆記的出處，同時找出多篇共同提到的限制。平台需要多個服務搭配，若手上的材料都是結構整齊的短筆記，先拿複雜 PDF 和跨頁表格來試，更容易判斷部署成本是否划算。

## 03. 功能詳細介紹

### 匯入不同格式的材料

可放入 Word、PowerPoint、Excel、TXT、PDF、圖片、掃描件、結構化資料及網頁。先挑同一主題的簡報與表格，確認各檔名和資料集歸屬。文件提到開源 1.0 的 DeepDoc 使用 CPU 處理版面、辨識文字和表格。

### 透過網站與資料庫更新

可從網站地圖載入網站內容，也有 Google BigQuery 匯入與增量同步。首次先限制資料範圍，記錄原始筆數與更新日期，再修改一筆核對同步結果。遠端資料源與本機索引各有副本，需分別管理。

### 選擇切段範本並人工檢查

按資料類型選切段方式，在視覺化介面查看分段結果並介入修正。以表格測試時，優先檢查跨頁後欄名、單位與數值有沒有留在一起。若原文已被拆錯，先處理解析再重問相同問題。

### 分配模型與重新排序

登入後分別指定語言模型、向量化模型與重排模型的名稱及服務位置。多路搜尋會合併候選再重新排序。若三者都在外部，建立索引時的原文、重排候選與回答引用片段都有可能送出，不能只看網站架在哪裡。

### 調整多輪檢索深度

依問題難度選 Low、Medium、High 或 Ultra。模型可分析問題、拆解子題、再次查找及驗證證據。先用簡單問題建立基準，再拿跨三份文件的題目提高深度，比對是否真的補齊遺漏以及多花多少時間。

### 逐段回查引用

從回答旁的引用快速打開對應片段，確認來源真的支持那句結論，特別注意日期與適用版本。可混入一份過期公告和一份新公告，測試系統是否清楚區分兩者，避免把有引文誤當成結論正確。

### 將文件編成不同形式的知識

Knowledge Compilation 可針對單篇或資料集，依範本生成 Wiki、圖譜、樹狀結構、PageIndex、心智圖、時間軸或技能。版本演進適合時間軸，工具相依關係適合圖譜。先保留原始文件，方便追查生成內容。

### 更新及重新產生整理成果

可配置編纂模型與處理規則，檢視現有成果後更新或重建。先拿同一份資料測試規則變更，再補上一份修訂資料，查看舊結論是否仍殘留。手動補充的文字先備份，以免重建時難以辨識差異。

### 讓其他工具查詢知識庫

除網頁外，還有 API、Python SDK 與 MCP 檢索工具。[官方外掛](https://github.com/infiniflow/ragflow/tree/HEAD/plugins/ragflow)預設連到 `http://127.0.0.1:9380/api/v1/mcp`，用 RAGFLOW_API_KEY 驗證。若查詢端是雲端助手，回傳的段落仍可能進入該助手。

### 調整文件引擎與保留資料

透過 [Docker 部署文件](https://github.com/infiniflow/ragflow/blob/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/docker/README.md)檢查映像、服務埠、密碼、文件引擎和模型來源。選 Elasticsearch 時要檢查 Docker 主機 vm.max_map_count 至少 262144，Infinity 通常可略過。換引擎或重啟前先查原資料保留方式。

## 04. 實際應用情境

1. 匯入一張跨頁的硬體測試表，問指定型號的結果，再點回原始片段核對欄位。
2. 將同類工具的十份公開文件編成 Wiki，逐項確認哪些限制只適用舊版。
3. 對同一個跨文件問題分別使用 Low 與 High，記下完整引用數量和回應時間。

## 05. 安裝與使用方式

1. 先依[快速指南](https://github.com/infiniflow/ragflow/blob/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/docs/quickstart.mdx)確認 Docker 至少 24.0.0、Compose 至少 v2.26.1，Windows 使用者另外檢查 Docker 環境實際分配的資源。
2. 依本次 README 的部署範例，執行 `git clone https://github.com/infiniflow/ragflow.git`，進入 `ragflow/docker` 後執行 `git checkout v1.1.0`。固定版本的安裝說明與開發分支功能可能有差異。
3. 核對引擎與設定後用 `docker compose -f docker-compose.yml up -d` 啟動。先看 `docker ps`，再用 `curl.exe -f http://localhost/api/v1/system/healthz` 確認 HTTP 200。若改過連接埠，網址也要調整。
4. 開啟 `http://localhost` 登入，依[模型設定指南](https://ragflow.io/docs/dev/llm_api_key_setup)配置三種模型。若未就緒，用 `docker logs --tail 50 ragflow-cpu` 看最後訊息。
5. 以一份不含私密內容的文件建測試集，核對切段、查詢與引用後，才決定是否匯入更多收藏。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| DeepSearcher|直接從命令列整理多份文件|人工查看切段與圖形化管理較不直覺 |
| LEANN|以本機搜尋和節省索引空間為主|若要圖形介面逐段審查仍需另配工具 |

## 07. 綜合評價

**值得用複雜文件做小規模驗證。** 若能快速定位表格切段錯誤，並從答案回查來源，部署成本才有回報。只整理 Markdown 時優先考慮輕量搜尋。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **88** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/infiniflow/ragflow/blob/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb/README.md) · [專案快照 99b7142](https://github.com/infiniflow/ragflow/tree/99b71423cfb31fbd251592837c3c4bc8c7ff2cbb) · [回收藏首頁](../README.md)
