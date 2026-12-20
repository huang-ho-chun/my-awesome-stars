---
title: "pdf-inspector"
repository: firecrawl/pdf-inspector
category: RAG & 知識管理
tags: [PDF 分類與擷取工具, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc
tested: false
confidence: 中
feature_count: 8
score: 82
priority: P2
---

# pdf-inspector｜辨別文字、掃描與混合 PDF，只將必要頁面送去辨識

**82 / 100 · P2 · ★★★★**　[官方專案](https://github.com/firecrawl/pdf-inspector) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [只分類不抽文字](#只分類不抽文字)
- [調整抽樣範圍](#調整抽樣範圍)
- [重建段落順序](#重建段落順序)
- [檢查表格和註腳](#檢查表格和註腳)
- [輸出乾淨文字或特定頁](#輸出乾淨文字或特定頁)
- [定位字型與旋轉標籤](#定位字型與旋轉標籤)
- [選擇性本機辨識](#選擇性本機辨識)
- [選擇執行環境](#選擇執行環境)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/README.md) · [發行頁](https://github.com/firecrawl/pdf-inspector/releases) |
| 類型 | PDF 分類與擷取工具 |
| 平台 | Python、Node.js、Rust 命令列或瀏覽器 WASM |
| 費用 | 本機分類與擷取免外部服務費，託管處理另計 |
| 中文 | 支援多種字型編碼，繁中辨識品質未確認 |
| 離線 | 可在本機解析，OCR 需另備執行庫和模型 |
| 硬體 | 基本分類不需 OCR，選擇性辨識需 PDFium 與 ONNX Runtime |
| 維護 | 2026-12-10，可查[變更紀錄](https://github.com/firecrawl/pdf-inspector/commits/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/) |

## 02. 專案介紹

一份兩百頁的報告，可能只有附件是掃描影像。如果整本都跑 OCR，既耗時，也可能把原本可複製的文字重新辨識錯。pdf-inspector 能先將文件分成文字、掃描、圖片或混合四類，再列出哪些頁面需要額外處理。若只是想整理庫存，做完分類就能停下來。

對個人知識庫來說，最有用的是保留每頁取字方式。找到一筆有疑問的金額時，可以分辨是原文字編碼異常，還是掃描辨識出了錯。預設只抽八頁，短小的掃描附件可能落在樣本之外，正式入庫前應另外做完整檢查。

## 03. 功能詳細介紹

### 只分類不抽文字

`detect-pdf sample.pdf --json` 可查看文件類型與信心值。想先找出雙欄版面或表格再加 `--analyze`。信心值反映類型判斷，無法證明每一段文字都已正確還原。

### 調整抽樣範圍

介面提供 Sample、Full、EarlyExit 和 Pages。大量清點用預設八頁抽樣，確認混合檔改用 Full。只要找到第一頁非文字即可決定分流時選 EarlyExit，已知附件位置則用從一開始的頁碼指定。

### 重建段落順序

`pdf2md sample.pdf --pages` 依字級、字型與欄位位置推估標題、清單、程式碼及段落，並加入頁碼註解。用雙欄頁最後一行和下一欄首行驗收，避免旁邊的圖說被穿插進正文。

### 檢查表格和註腳

有框線的表格可依矩形分格，無框線時會參考文字對齊。處理財務報表時抽查連續數字是否正確拆開，跨頁表格則比對上一頁末列和下一頁首列，確認沒有把註腳誤作資料。

### 輸出乾淨文字或特定頁

`--raw` 只輸出 Markdown，`--compact` 可縮短目錄裡過長的導引點線。先用 `--select-pages 1,3,5-10` 測幾頁，再決定是否壓縮。需要忠實保留填空線的表格應留一份原版。

### 定位字型與旋轉標籤

`--json` 可保留標題、作者等資訊，`--items-json` 則能查文字框、字型、旋轉角度和底線。圖表側邊標籤消失時，先從座標找原文，再看是否為字型編碼異常或排序問題。

### 選擇性本機辨識

啟用後可用 `pdf2md scan.pdf --ocr auto --json` 只處理有需要的頁面。結果列出來源、信心、警告和建議交給託管服務的頁碼。這份建議清單可先留在本機人工複核，毋須照單外送。

### 選擇執行環境

[Python](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/docs/python.md) 與 [Node.js](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/napi/README.md) 套件都提供一般與選擇性辨識入口。若要在網頁裡處理 PDF，可看[瀏覽器版](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/wasm/README.md)，原生 OCR 的支援範圍不能直接套到網頁版。

## 04. 實際應用情境

1. 盤點歷年下載的白皮書，先把純文字、掃描和混合檔分組，再估算需要辨識的頁數。
2. 拿一份只有末頁簽收單是掃描圖的文件，比較抽樣與完整檢查，確認附件有列入待處理清單。
3. 從財報抽出同一張跨頁表的兩頁，並排核對表頭、註腳和最右欄的數字。

## 05. 安裝與使用方式

1. Windows 有 Python 時可先在獨立環境執行 `python -m pip install pdf-inspector`。若偏好本文的命令列範例，需要 Rust 的 Cargo，執行 `cargo install pdf-inspector`。
2. 命令列先跑 `detect-pdf sample.pdf --analyze --json`，再試 `pdf2md sample.pdf --pages`。Python 套件則可用 `process_pdf` 查看類型和 Markdown，沒有文字時結果可能為空。
3. 命令列的 OCR 版需另用 `cargo install pdf-inspector --features ocr --bin pdf2md`。先依[執行環境指南](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/docs/ocr-runtime.md)確認平台和兩個動態函式庫，最後用已知掃描頁驗證分流結果。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [LiteParse](run-llama--liteparse.md)|需要批次轉檔和整頁截圖|入門命令較集中，文件分類策略的選項不同 |
| [KillerPDF](SteveTheKiller--KillerPDF.md)|在 Windows 手動改正幾頁辨識結果|介面直觀，大量清查要另行規劃 |

## 07. 綜合評價

**當混合檔累積到需要分流時再導入。** 先用已知答案的樣本測漏判頁數，比只看分類速度更有意義。平常僅偶爾轉一份 PDF，用既有閱讀器即可。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **82** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/firecrawl/pdf-inspector/blob/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc/README.md) · [專案快照 fb599f2](https://github.com/firecrawl/pdf-inspector/tree/fb599f2ff4637d96c09aa5cbdeaff6893e40bcbc) · [回收藏首頁](../README.md)
