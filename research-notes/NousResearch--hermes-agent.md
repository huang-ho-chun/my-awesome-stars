---
title: Hermes Agent
repository: NousResearch/hermes-agent
category: AI Agent & 大模型
tags: [框架與引擎, 能延續對話並定期執行工作的個人助理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef
tested: false
confidence: 中
score: 80
priority: P2
feature_count: 11
---

# Hermes Agent｜能延續對話並定期執行工作的個人助理

**80 / 100 · P2**　[官方專案](https://github.com/NousResearch/hermes-agent) · [回分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 11 項功能索引</summary>

- [終端對話](#終端對話)
- [模型路由](#模型路由)
- [工具與設定](#工具與設定)
- [跨次記憶](#跨次記憶)
- [技能與角色](#技能與角色)
- [訊息閘道](#訊息閘道)
- [定期任務](#定期任務)
- [平行分工](#平行分工)
- [執行位置](#執行位置)
- [搬移既有資料](#搬移既有資料)
- [批次紀錄](#批次紀錄)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/NousResearch/hermes-agent/blob/6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef/README.md) · [專案首頁](https://github.com/NousResearch/hermes-agent)  |
| 類型 | 終端與通訊平台代理 |
| 平台 | Windows PowerShell、WSL2、Linux、macOS |
| 費用 | 模型與外部工具費用另計，Nous Portal 為選配 |
| 中文 | 依所選模型與語音服務，未確認完整繁中介面 |
| 離線 | 可選自有端點，訊息平台需連線 |
| 硬體 | 依執行位置與模型決定，可在遠端主機運作 |
| 維護 | 提供 hermes update 與 doctor，更新前核對[官方指南](https://hermes-agent.nousresearch.com/docs/) |

## 02. 專案介紹

可在終端與訊息平台使用的開源個人 Agent。整合工具調用、持續記憶、技能與排程。README 區分終端互動與 gateway 接入 Telegram、Discord 等訊息管道，並提供原生 Windows 安裝。

若你有長期追蹤任務、跨訊息平台互動或本地工具串接需求，可以拿來比較常駐 Agent 的工作方式。它會引入新的設定和資料保存範圍，先用獨立測試環境較容易評估。

可以從整理一份公開課程清單開始。第一次說明想保存的欄位，下一次讓助理從過去的會話找出上次缺的資料，再檢查它能否正確接續。是否值得常駐，取決於多久會回來重做同一件事。

## 03. 功能詳細介紹

### 終端對話

用 `hermes` 進入互動模式，可編輯多行內容、補全命令、查看串流輸出或中斷後改變任務。`/new` 可開新對話，`/retry` 和 `/undo` 用於重試與回退，外部檔案仍要另查。

### 模型路由

`hermes model` 選供應商，對話中可用 `/model` 切換。除了 Nous Portal，也可用 OpenRouter、OpenAI 或自己的端點。固定相同輸入測兩個模型，檢查工具是否都能使用。

### 工具與設定

用 `hermes tools` 只開啟任務需要的能力。Nous Portal 可將搜尋、圖片、語音與雲端瀏覽器等集中到訂閱，若只需要文字整理，先確認原模型服務是否已足夠。

### 跨次記憶

可保存偏好與任務資訊，透過全文搜尋及摘要找回歷史會話。可選配 Honcho 管理使用者資訊。用兩次不同日期的相似提問，觀察助理有沒有把一次性的限制錯記為長期偏好。

### 技能與角色

完成較複雜的任務後，代理可把做法整理為技能並持續改進。角色可用 `/personality` 調整。建議分開測試輸出語氣和操作規則，避免只因語氣符合就認為步驟也正確。

### 訊息閘道

單一 gateway 可接 Telegram、Discord、Slack、WhatsApp、Signal 和郵件等入口，也可轉寫語音留言。需要平台設定與常駐程序，先確認可使用帳號與回覆位置。

### 定期任務

內建 cron 可用自然語言描述時間、工作和交付位置。建立前先手動跑一次，核對時區、重試和沒資料時的處理方式，避免服務重啟後重複送出相同內容。

### 平行分工

可把相互獨立的工作交給隔離的子代理，再合併結果。桌面設定可指定子代理使用的供應商和模型。若多個任務會改同一份資料，先區分負責範圍。

### 執行位置

可選本機、Docker、SSH、Modal、Daytona 或 Vercel Sandbox。需要長期保存檔案時，先確認休眠喚醒後的資料是否仍在，並檢查遠端算力和儲存成本。

### 搬移既有資料

[遷移文件](https://github.com/NousResearch/hermes-agent/blob/6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef/README.md#migrating-from-openclaw-or-another-agent)列出角色、記憶、技能、訊息設定等項目。可先用小份資料核對名稱。敏感設定須另行選擇，不必為試用整批搬入。

### 批次紀錄

研究用途可產生並壓縮多次工具操作軌跡。若只是要查某次交付為何失敗，先從會話搜尋結果和當時的工具輸出定位，不必建立訓練用資料。

## 04. 實際應用情境

1. 給公開教材建立一份未讀清單，另開會話檢查能否找回上次進度。

2. 用兩個模型整理相同檔案，逐一比對引用是否存在。

3. 把不重疊的兩章交給不同代理，合併後檢查課號是否連續。

## 05. 安裝與使用方式

依 README 在 Windows 使用官方 PowerShell 安裝器，或在 WSL2 走 Linux 路徑。安裝後執行 hermes setup 設定模型提供者，先從終端 UI 試一個可驗證任務，再評估 gateway。檢查安裝器將變更的依賴與路徑。

執行 `hermes doctor` 檢查依賴，使用 `hermes tools` 核對可用能力。若需要跨裝置對話，再依文件設定 `hermes gateway setup` 與 `hermes gateway start`。先用測試訊息確認收件人和答覆範圍。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 既有助理 | 偶爾整理文件 | 設定少，長期狀態自行保存 |
| Hermes Agent | 要跨次記憶和多平台互動 | 維護閘道與工具設定 |
| [Hermes One](fathah--hermes-desktop.md) | 偏好圖形操作 | 仍依賴 Hermes 後端 |

## 07. 綜合評價

**先驗證跨次接續。** 如果第二次操作仍需要完整重述任務，常駐服務的價值有限。常從不同裝置接手同一件事時，訊息入口和持續記憶才是值得投入的理由。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **80** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/NousResearch/hermes-agent/blob/6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef/README.md) · [更新紀錄](https://github.com/NousResearch/hermes-agent/commits/6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef/) · [查核版本 6e1c575](https://github.com/NousResearch/hermes-agent/tree/6e1c5755157d2bf2e49f7a6b7aa009c8bf338bef) · 2026-12-19 · [返回收藏](../README.md)
