---
title: "OpenCLI"
repository: jackwener/OpenCLI
category: AI Agent & 大模型
tags: [瀏覽器自動化, Agent 工具]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec
tested: false
confidence: 中
feature_count: 10
score: 94
priority: P1
---

# OpenCLI｜把常用網站操作整理成可核對的批次結果

**94 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/jackwener/OpenCLI) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [查詢網站指令](#查詢網站指令)
- [執行現成操作](#執行現成操作)
- [連接瀏覽器](#連接瀏覽器)
- [選擇使用者設定檔](#選擇使用者設定檔)
- [管理工作階段](#管理工作階段)
- [讀取文章](#讀取文章)
- [多種輸出格式](#多種輸出格式)
- [媒體與附件](#媒體與附件)
- [錯誤分類與診斷](#錯誤分類與診斷)
- [擴充與檢查](#擴充與檢查)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/jackwener/OpenCLI/blob/f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec/README.md) · [發行頁](https://github.com/jackwener/OpenCLI/releases) |
| 類型 | 瀏覽器自動化 |
| 平台 | npm 安裝需 Node.js 20.18.1 以上，瀏覽器操作搭配 Chrome 或 Chromium |
| 費用 | 套件可直接取得，網站付費內容沿用帳戶條件 |
| 中文 | 可處理中文網站，輸出文字依來源 |
| 離線 | 查網站需要網路，已存檔案可離線整理 |
| 硬體 | 使用桌面瀏覽器與本機背景程序 |
| 維護 | 查核版本提交於 2026-12-16，可查[變更紀錄](https://github.com/jackwener/OpenCLI/commits/f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec/) |

## 02. 專案介紹

一份網站收藏清單如果每週都要重抓，最重要的是知道哪幾筆新增、哪些內容缺漏、哪一次只是連線失敗。OpenCLI 為不同網站提供可重複使用的指令，支援結構化輸出，也能透過瀏覽器擴充功能操作沒有現成指令的頁面。

可以先把原始結果存成每行一筆的 JSONL，保留網址和識別碼，下一輪再比對新增項目。遇到網站改版時，先分辨是指令定義、瀏覽器連線、登入狀態還是回傳內容改變。只要其中一項還沒確認，就先保留前一次的清單。

## 03. 功能詳細介紹

### 查詢網站指令

用 `opencli list --site github` 查單一站點，或用 `opencli list --catalog -f jsonl` 取得機器可讀的目錄。先看版本支援哪些動作，再設計匯出程序。

### 執行現成操作

例如 `opencli hackernews top --limit 5` 取得熱門項目。不同網站可能使用公開資料或瀏覽器，先用小筆數確認名稱、網址、時間等欄位是否齊全。

### 連接瀏覽器

Browser Bridge 讓指令與 Chrome 分頁協作，本機背景程序在需要時啟動。用 `opencli doctor` 檢查連線。橋接中斷只表示這條路徑不可用，不能認定網站沒有內容。

### 選擇使用者設定檔

`opencli profile list` 查看多個瀏覽器設定檔，可用 rename 取別名，再用 use 或單次 `--profile` 指定。工作與個人收藏分開時，先核對目前使用者和少量已知資料。

### 管理工作階段

直接操作頁面時指定 `--session` 名稱，讓連續的開頁、選取和讀取動作落在同一組分頁。結束後用 `opencli browser close --session research` 收尾，另確認自行打開的頁面是否仍保留。

### 讀取文章

`opencli web read --url https://example.com --stdout true` 示範把頁面文字送到標準輸出。存成筆記前核對段落、表格和媒體，頁面上的連結文字不代表已讀取連結內文。

### 多種輸出格式

網站指令預設 JSON，另有表格、純文字、YAML、Markdown、CSV 和 JSONL。試算表適合 CSV，巢狀資料保留 JSON，長期增量比對則可逐行讀取 JSONL。

### 媒體與附件

部分站點提供文章、圖片或影片下載。先看該指令支援的來源與輸出位置，僅處理可保存的素材。回讀時確認媒體確實存在並對得上原貼文，不能只數文字檔。

### 錯誤分類與診斷

退出碼 0 表示成功，66 是空結果，69 指向橋接問題，75 是暫時性問題。失敗時先看詳細輸出再決定是否重試，避免把異常當成同步完成。

### 擴充與檢查

`opencli adapter check github/search` 可檢查指定操作。`opencli plugin list` 列外掛，另提供安裝、更新與移除。部分社群套件有獨立安裝流程，參閱[外掛指南](https://github.com/jackwener/OpenCLI/blob/f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec/docs/guide/plugins.md)。

## 04. 實際應用情境

1. 用五筆公開項目輸出 JSON 和 CSV，比對標題、連結及日期。
2. 同一批收藏隔天再讀，依穩定識別碼找新增，另外列出缺少正文者。
3. 橋接失敗時先測公開網站，再查設定檔和擴充功能，保留上一批結果。

## 05. 安裝與使用方式

1. 確認 `node --version` 後依文件使用 `npm install -g @jackwener/opencli`，先測試 `opencli list`。
2. 需要瀏覽器時從發行頁取得對應 extension 壓縮包，解開後依說明在 Chrome 擴充功能頁載入，執行 `opencli doctor`。
3. 先測公開榜單五筆。再挑一個擁有存取權的站點，比對畫面與匯出結果，核對分頁是否完整。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Agent Reach|希望自動依網址切換讀取工具|需要另外確認使用哪個後端 |
| 網站原生匯出|一次保留整批資料|格式和更新頻率依站方 |

## 07. 綜合評價

**值得優先測試重複匯出。** 先驗證空結果、分頁、重複項目和缺漏附件四種情境。若網站原生匯出已能完整保留所需欄位，沿用原流程較省維護。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 30 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **94** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/jackwener/OpenCLI/blob/f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec/README.md) · [專案快照 f0a9f7d](https://github.com/jackwener/OpenCLI/tree/f0a9f7d2a4d5f59d7b03d0571075e4d8eaf20fec) · [回收藏首頁](../README.md)
