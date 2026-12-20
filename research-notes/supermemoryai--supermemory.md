---
title: "Supermemory"
repository: supermemoryai/supermemory
category: RAG & 知識管理
tags: [長期記憶, RAG 引擎]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 60d66ae892cdb380d3a70aff2a82f391ac29bea8
tested: false
confidence: 中
feature_count: 11
score: 87
priority: P2
---

# Supermemory｜讓不同對話共用偏好並同時查回相關文件

**87 / 100 · P2 · ★★★★**　[官方專案](https://github.com/supermemoryai/supermemory) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 11 項功能索引</summary>

- [跨對話保存和忘記事項](#跨對話保存和忘記事項)
- [查詢記憶和載入背景](#查詢記憶和載入背景)
- [區分長期偏好與近期活動](#區分長期偏好與近期活動)
- [處理新舊資訊矛盾](#處理新舊資訊矛盾)
- [存放文件與多媒體](#存放文件與多媒體)
- [混合搜尋文件和偏好](#混合搜尋文件和偏好)
- [分開命名空間與刪除記憶](#分開命名空間與刪除記憶)
- [連接雲端資料來源](#連接雲端資料來源)
- [設定本機文字記憶](#設定本機文字記憶)
- [辨認本機與代管入口](#辨認本機與代管入口)
- [備份及升級服務](#備份及升級服務)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/supermemoryai/supermemory/blob/60d66ae892cdb380d3a70aff2a82f391ac29bea8/README.md) · [發行頁](https://github.com/supermemoryai/supermemory/releases) |
| 類型 | 長期記憶 |
| 平台 | 支援外掛、MCP 與本機服務，Docker 映像為 Linux amd64 或 arm64 |
| 費用 | 代管與外部模型費用依方案，本機版可下載 |
| 中文 | 預設本機向量模型以英文為主，繁中待驗 |
| 離線 | 本機文字與檔案可離線，網址讀取使用代管服務 |
| 硬體 | 未列統一規格，依模型需求而定 |
| 維護 | 2026-12-18，可查[變更紀錄](https://github.com/supermemoryai/supermemory/commits/60d66ae892cdb380d3a70aff2a82f391ac29bea8/) |

## 02. 專案介紹

當你問「上次挑了哪個工具，現在還值得試嗎」，答案其實來自兩種資料。一種是文件裡列出的功能，另一種是自己曾說過要保留什麼、排除什麼。Supermemory 將文件搜尋與使用者記憶放在同一個查詢介面，也能在新對話開始時帶入近期專案和長期偏好。

若用於第二大腦，建議把它當成可更新的決策摘要，保留原始筆記另作查證。工具能推斷哪些事實已經過期，也可能誤判一次性的要求是固定偏好。先用少量測試資料驗證更正、遺忘及隔離，再評估是否需要連接信箱或其他帳號。

## 03. 功能詳細介紹

### 跨對話保存和忘記事項

支援 Claude Code、Muse Code、Cursor、OpenCode 等外掛，也可使用 [MCP](https://supermemory.ai/docs/supermemory-mcp/mcp)。memory 工具能保存或忘記事項，助手可能主動寫入。先用虛構偏好測試新對話能否讀回，再要求忘記並複驗。

### 查詢記憶和載入背景

recall 依問題搜尋記憶並帶回個人摘要，context 則在對話開頭提供完整背景。Cursor 和 Claude Code 範例可輸入 `/context`。若只問某專案的決定，用指定問題查詢較容易控制傳給助手的內容。

### 區分長期偏好與近期活動

profile 分為 static 與 dynamic，前者可記下慣用格式，後者可反映本週進行中的研究。準備兩個互相接續的狀態，觀察更新後是否還把舊任務列為進行中，並檢查某次特殊格式是否被當成常態。

### 處理新舊資訊矛盾

記憶引擎會抽取事實、處理互相衝突的資訊和過期項目。可先給「本月先學圖表」再補「圖表已結束，改做檢索」，檢查目前狀態與歷史查詢。重要決定仍應留下有日期的原文。

### 存放文件與多媒體

在指定 namespace 內可加入文字、對話、網址、HTML，也能上傳 PDF、圖片、影片與程式檔。用 list 列出及過濾文件，留意不同空間是否有同名項目。檔案能被接收不代表所有影音細節都能逐一檢索。

### 混合搜尋文件和偏好

預設 hybrid 同時找文件片段與記憶。想知道「我上次怎麼決定」時可改用 memories，避免新文件內容掩蓋當初的想法。問工具現在有沒有某項能力時，應再回原文件核對版本。

### 分開命名空間與刪除記憶

用各自的 namespace 管理不同使用者或測試資料。可透過 `client.memories.forget` 指定記憶識別碼。移除記憶後要另查原始文件和外部來源是否仍在，避免重新同步又帶入相同資訊。

### 連接雲端資料來源

平台列出 Google Drive、Gmail、Notion、OneDrive、GitHub 與網站擷取，可透過事件通知更新並建立可搜尋片段。先核實選用版本是否提供該連接器、會讀取哪些資料夾及刪除如何同步。README 未保證本機版具備相同連接功能。

### 設定本機文字記憶

首次啟動會準備內嵌圖形引擎、本機向量模型及憑證。預設 `Xenova/bge-base-en-v1.5`，另可設定 Ollama、OpenAI 或 Gemini。需要離線時先下載必要模型，選本機推理、設定 `SUPERMEMORY_DISABLE_TELEMETRY=1`，改用本機文字或檔案。

### 辨認本機與代管入口

本機 API 使用 `http://localhost:6767` 且需要驗證；官方 MCP 示範的 `https://mcp.supermemory.ai/mcp` 指向外部。直接匯入 URL 也會使用代管讀取服務。若只要本機資料，應逐項確認客戶端實際使用的端點。

### 備份及升級服務

一般本機版資料位於 `~/.supermemory`，Docker 則使用持久化磁碟區並保留憑證。依 [Docker 升級指南](https://github.com/supermemoryai/supermemory/blob/60d66ae892cdb380d3a70aff2a82f391ac29bea8/apps/docs/self-hosting/docker.mdx)保留既有資料卷。README 預告舊版 v3、v4 路由和 containerTag 將於 2026 年 12 月 31 日停用，既有串接需核對遷移方式。

## 04. 實際應用情境

1. 先保存「工具只看操作」，再補一項只適用某篇文章的例外，觀察下個專案是否錯套例外。
2. 把兩份工具文件放在測試空間，用相同問題比較 hybrid 與 memories 回傳內容。
3. 用兩個命名空間保存互相衝突的虛構決定，確認切換時不會帶入另一邊的背景。

## 05. 安裝與使用方式

1. 若目標是本機資料，先看[自架入門](https://supermemory.ai/docs/self-hosting/quickstart)，不要直接套用公開 MCP 網址。Windows 原生執行條件未完全列出，已有 Linux 容器環境可參考官方 Docker 方式。
2. 本機快速方式為 `npx supermemory local`，再啟動 `supermemory-server`。依精靈設定模型，首次產生的 API 金鑰只保留在本機。
3. 依[設定文件](https://supermemory.ai/docs/self-hosting/configuration)將客戶端 baseUrl 指向本機。需要離線時確認本機模型和遙測設定後，僅匯入兩筆虛構文字。
4. 測試新增、讀回、改寫、忘記與重啟後狀態，確認原始文件和推導記憶的差異，再考慮擴大資料範圍。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Obsidian 決策日誌|重視原始文字、日期和人工更正|要自己挑選每次帶進對話的材料 |
| Hindsight|需要依事件時間和證據整理歷次經驗|需規劃記憶庫及寫入方式 |

## 07. 綜合評價

**值得試用本機版，但先測繁中與更正行為。** 若助手能準確區分舊決定和現行要求，就能減少每次重新交代背景的時間。原始筆記仍應獨立保存。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/supermemoryai/supermemory/blob/60d66ae892cdb380d3a70aff2a82f391ac29bea8/README.md) · [專案快照 60d66ae](https://github.com/supermemoryai/supermemory/tree/60d66ae892cdb380d3a70aff2a82f391ac29bea8) · [回收藏首頁](../README.md)
