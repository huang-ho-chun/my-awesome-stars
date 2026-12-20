---
title: "HermesOffice"
repository: criptogus/HermesOffice
category: AI Agent & 大模型
tags: [桌面辦公套件, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 3120f8ff0715d815214ffd1ac0e517f86dfb74dd
tested: false
confidence: 中
feature_count: 8
score: 76
priority: P3
---

# HermesOffice｜對照 AI 修改前後的文件與版面

**76 / 100 · P3 · ★★★**　[官方專案](https://github.com/criptogus/HermesOffice) · [分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [Word 局部修改](#word-局部修改)
- [審閱代理修改](#審閱代理修改)
- [試算表](#試算表)
- [簡報](#簡報)
- [PDF 編修與轉換](#pdf-編修與轉換)
- [Markdown 編輯](#markdown-編輯)
- [模型與資料來源](#模型與資料來源)
- [分頁與版本](#分頁與版本)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/criptogus/HermesOffice/blob/3120f8ff0715d815214ffd1ac0e517f86dfb74dd/README.md) · [發行頁](https://github.com/criptogus/HermesOffice/releases) |
| 類型 | 桌面辦公套件 |
| 平台 | 穩定版下載主打 Apple Silicon、macOS 11 以上。Windows 10 以上 x64 與 Linux 依文件自行建置 |
| 費用 | 本地編輯與雲端模型費用分開，模型依提供者計價 |
| 中文 | 繁中字型替代、分頁與 OCR 準確度待測 |
| 離線 | 部分轉檔在本機完成，雲端代理需連網 |
| 硬體 | Windows 建置需 Node.js 22.12 以上、npm 10 以上，試算表另需 Rust 和 Cargo |
| 維護 | 查核版本提交於 2026-12-14，可查[變更紀錄](https://github.com/criptogus/HermesOffice/commits/3120f8ff0715d815214ffd1ac0e517f86dfb74dd/) |

## 02. 專案介紹

想讓助理只改一段說明，最擔心的是其他頁的表格或標題一起跑掉。HermesOffice 把文字文件、試算表、簡報、PDF 與 Markdown 放進同一套桌面介面。編輯 Word 文件時可以對照快照與差異，再決定哪些改動要留下。

若經常把研究筆記匯成正式報告，最值得注意的是 Markdown 匯出與 PDF 轉換。版面保留程度不能只看作者展示，應該把自己的繁中文件重新用原應用程式開啟。Windows 使用者還要把建置和更新成本算進去，因為目前文件列出的穩定安裝包以 Mac 為主。

## 03. 功能詳細介紹

### Word 局部修改

Docs 主打只重建有變更的段落，支援分頁、樣式、註解、追蹤修訂和方程式。可先改一行，重新開啟後比對分頁、浮動圖片與未修改段落，檢查實際相容性。

### 審閱代理修改

用快照與差異檢視確認修改範圍。給代理的任務可以限定「只調整第二段口吻」，接著逐條檢查專有名詞、金額和時間是否被動到。

### 試算表

Sheets 可讀寫 XLSX，處理圖表、樞紐分析表、切片器、條件格式與公式追蹤。先用一份已知合計的測試表，修改一筆資料再確認相依公式和圖表是否一起更新。

### 簡報

Slides 支援 PPTX 編輯、母片、圖表與裁切等操作。要驗證可移植性，選含有滿版圖片、中文換行與頁碼的簡報，在兩套應用程式比較同一頁。

### PDF 編修與轉換

可以就地修改文字和圖片，或在本機轉成 Word、Excel、PowerPoint。掃描頁使用 macOS 或 Windows 系統 OCR，原生文字頁與掃描頁應分開驗收。

### Markdown 編輯

用區塊介面修改標題、清單與表格，底層仍是 Markdown，能在本機轉成 Word，不需要 Pandoc。遇到筆記軟體的特殊連結或嵌入圖片，請逐項確認有沒有保留。

### 模型與資料來源

支援多種模型提供者，可讓代理參照目前活頁簿、簡報或 PDF。搜尋、圖像生成和媒體分析等能力依所選服務而定，開啟編輯器不代表已具備全部功能。

### 分頁與版本

套件外殼整合五個編輯器及主題切換。官方另提供頻繁更新的 Mac 測試版，若要比較版面保真度，記下使用版本，避免把版本變動混入測試結果。

## 04. 實際應用情境

1. 把研究筆記匯成 Word，核對內嵌圖片、表格、註腳和段落。
2. 用已知公式的月報測試往返存檔，比對結果和條件格式。
3. 處理兩頁 PDF，一頁有文字、一頁掃描，比較擷取後的欄位順序。

## 05. 安裝與使用方式

1. 先查[官方下載說明](https://github.com/criptogus/HermesOffice/blob/3120f8ff0715d815214ffd1ac0e517f86dfb74dd/README.md#download)。Windows 若不想自行建置，可先保留觀察。
2. 願意建置時，在取得的專案根目錄備妥文件指定的環境，依序執行 `npm ci`、`npm run fixtures`、`npm test`。測試通過再考慮 `npm run dev`。
3. 先用副本只改一段，另存新檔。用原本的 Office 軟體核對頁數、修訂和物件位置，通過後才試 AI 編輯。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 既有 Office|成品必須保留特定版面|軟體費用及功能依版本 |
| Pandoc|大量固定格式文件轉檔|複雜版面需要另做樣式與檢查 |
| MarkItDown|只想取出可搜尋文字|不適合原格式往返編輯 |

## 07. 綜合評價

**Windows 目前可先觀望。** 若只做筆記匯出，既有轉檔工具的環境較簡單。需要跨格式審閱 AI 改動時，再以三份文件評估是否值得維護建置流程。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 11 | 15 |
| 操作便利 | 3 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **76** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/criptogus/HermesOffice/blob/3120f8ff0715d815214ffd1ac0e517f86dfb74dd/README.md) · [專案快照 3120f8f](https://github.com/criptogus/HermesOffice/tree/3120f8ff0715d815214ffd1ac0e517f86dfb74dd) · [回收藏首頁](../README.md)
