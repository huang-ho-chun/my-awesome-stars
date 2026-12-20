---
title: "CodeGraph"
repository: colbymchenry/codegraph
category: AI Agent & 大模型
tags: [本機專案索引, Agent 工具]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: 6b9839fe13e62d8ea2836f49dbd043b0ef05b398
tested: false
confidence: 中
feature_count: 9
score: 73
priority: P3
---

# CodeGraph｜查詢專案內的相依關係與測試範圍

**73 / 100 · P3 · ★★★**　[官方專案](https://github.com/colbymchenry/codegraph) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [設定代理](#設定代理)
- [建立與更新索引](#建立與更新索引)
- [查看檔案分布](#查看檔案分布)
- [名稱與單一節點](#名稱與單一節點)
- [整合式探索](#整合式探索)
- [雙向追蹤](#雙向追蹤)
- [路由與跨平台關係](#路由與跨平台關係)
- [影響與測試](#影響與測試)
- [循環與維護](#循環與維護)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/colbymchenry/codegraph/blob/6b9839fe13e62d8ea2836f49dbd043b0ef05b398/README.md) · [發行頁](https://github.com/colbymchenry/codegraph/releases) |
| 類型 | 本機專案索引 |
| 平台 | Windows、macOS、Linux，獨立版本內含執行環境 |
| 費用 | 可使用本機 CLI，外部代理另計 |
| 中文 | 以原始專案的名稱查詢，繁中支援未確認 |
| 離線 | 本地索引與結構查詢可在本機執行 |
| 硬體 | 索引需要磁碟與記憶體，依檔案規模而異 |
| 維護 | 查核版本提交於 2026-12-13，可查[變更紀錄](https://github.com/colbymchenry/codegraph/commits/6b9839fe13e62d8ea2836f49dbd043b0ef05b398/) |

## 02. 專案介紹

請助理修正一個問題時，最怕功能看起來修好了，另一個共用相同處理步驟的入口卻出錯。CodeGraph 替一份本機專案建立可查詢的關係圖，讓助理能回答哪些功能會用到同一個元件、變更後有哪些地方值得重新測試。

對主要使用成品的人，最容易理解的輸出是驗收清單。可以要求助理把檔名、函式與呼叫路徑換成操作描述，像是「修改日期顯示後要一起檢查列表、匯出與預覽」。只有在手上確實有對應專案時，這些查詢才有依據，查詢前也要核對版本。

## 03. 功能詳細介紹

### 設定代理

`codegraph install --print-config codex` 先列出設定片段，不寫檔。正式連線可指定目標與安裝位置。若只想在終端機查詢，可以先不改代理設定。

### 建立與更新索引

`init` 初始化，`sync` 處理增量，`index` 完整重建，`status` 可回報統計和狀態。專案剛切換版本，先更新再請助理解釋，避免引用已消失的項目。

### 查看檔案分布

`files` 支援樹狀、平面、分組與套件等檢視，也能限制深度、納入或排除測試。想知道一項工作牽涉哪些資料夾，先從高層目錄開始。

### 名稱與單一節點

`query` 可以查名稱、限制類型和結果數。`node` 再讀取一個項目或帶行號的檔案。多個位置同名時，請助理在答案標明完整路徑。

### 整合式探索

MCP 預設公開 `codegraph_explore`，可一次提供相關項目、呼叫路徑和影響摘要。用一句具體問題查詢，比要求列出整個專案更容易檢查答案。

### 雙向追蹤

`callers` 查誰使用某項功能，`callees` 查它還會呼叫誰，`implementations` 找實作或延伸類型。要修一個共用服務時，先區分上游用戶與下游依賴。

### 路由與跨平台關係

文件說明部分網頁框架可把網址路由連到處理動作，另有混合 iOS、React Native 和 Expo 關係辨認。支援程度會受實際框架和動態分派方式影響。

### 影響與測試

`impact` 可指定追蹤深度，`affected` 尋找變更可能對應的測試檔。結果適合拿來安排重測順序，沒有列到的操作仍可能受資料或設定變更影響。

### 循環與維護

`cycles` 查循環引用，有結果時退出碼為 1。索引意外中斷才需要檢查殘留鎖。`uninit` 移除單一專案索引，和解除整套代理安裝的 `uninstall` 用途不同。

## 04. 實際應用情境

1. 請代理從報表匯出功能列出可能要重測的入口。
2. 在版本更新前後比對相同名稱，核對路徑是否改變。
3. 只用命令列查測試清單，再交由維護者判斷哪些項目優先。

## 05. 安裝與使用方式

1. Windows 可查[官方安裝文件](https://colbymchenry.github.io/codegraph/)。已有 npm 可用 `npm i -g @colbymchenry/codegraph`。
2. 先在專案副本執行 `codegraph init --local-only`，接著用 `codegraph status` 確認範圍。
3. 查一個自己熟悉的功能，請助理把結果還原成可操作的測試清單。預期流程缺席時先查語言與框架支援。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| GitNexus|希望有圖形介面看執行路徑|需索引與對應執行環境 |
| 既有測試手冊|只驗收成品|新增功能另需維護 |

## 07. 綜合評價

**有固定維護的專案時再試。** 若只關心軟體怎麼用，直接看官方操作手冊比較快。舊版多個獨立 MCP 工具的操作說明不宜直接沿用。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 15 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **73** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/colbymchenry/codegraph/blob/6b9839fe13e62d8ea2836f49dbd043b0ef05b398/README.md) · [專案快照 6b9839f](https://github.com/colbymchenry/codegraph/tree/6b9839fe13e62d8ea2836f49dbd043b0ef05b398) · [回收藏首頁](../README.md)

[舊版長篇筆記](https://github.com/huang-ho-chun/my-awesome-stars/blob/b92c8295ab283afab1e9308fa436da07fd86cfb9/research-notes/colbymchenry--codegraph.md)保留當時的技術討論。操作指令與版本需求請以本頁查核資料為準。
