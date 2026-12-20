---
title: "KY Markdown Rebuilder"
repository: KyrieCheungYep/ky-markdown-rebuilder
category: RAG & 知識管理
tags: [視覺文件重建技能, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 7356f1de095c03b4508a84bcb1d5dd17e9f09333
tested: false
confidence: 中
feature_count: 8
score: 85
priority: P2
---

# KY Markdown Rebuilder｜逐頁對照原圖，把圖文講義重建成可核對的 Markdown

**85 / 100 · P2 · ★★★★**　[官方專案](https://github.com/KyrieCheungYep/ky-markdown-rebuilder) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [依輸入檢查環境](#依輸入檢查環境)
- [選快速或按頁校準](#選快速或按頁校準)
- [逐頁核對高密度圖表](#逐頁核對高密度圖表)
- [轉寫掃描原文](#轉寫掃描原文)
- [管理頁清單與證據](#管理頁清單與證據)
- [分開原文與衍生版本](#分開原文與衍生版本)
- [驗收格式和來源](#驗收格式和來源)
- [選擇可接受的資料處理方式](#選擇可接受的資料處理方式)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/KyrieCheungYep/ky-markdown-rebuilder/blob/7356f1de095c03b4508a84bcb1d5dd17e9f09333/README.md) · [發行頁](https://github.com/KyrieCheungYep/ky-markdown-rebuilder/releases) |
| 類型 | 視覺文件重建技能 |
| 平台 | Codex、Claude Code 或 Antigravity 工作區 |
| 費用 | 本機工具與視覺模型分開，逐頁處理會消耗模型額度 |
| 中文 | 簡中說明，可指定保留繁中原文，需自行校對 |
| 離線 | 中間檔存工作區，雲端視覺模型會接收送入的頁面或文字 |
| 硬體 | Python 與依輸入選用的轉檔工具，另需頁面圖檔空間 |
| 維護 | 2026-07-11，可查[變更紀錄](https://github.com/KyrieCheungYep/ky-markdown-rebuilder/commits/7356f1de095c03b4508a84bcb1d5dd17e9f09333/) |

## 02. 專案介紹

將課程投影片直接轉成文字時，四張並排的重點卡片可能被串成一句，流程圖也只剩一堆沒有方向的名詞。KY Markdown Rebuilder 會先抽出文字，再把原始頁面渲染成圖，按頁整理標題、欄位、表格和圖示關係。讀者可以沿著來源行回到原圖，檢查某段判斷究竟有沒有出現在那一頁。

對長期保存的學習資料，最好將按頁校準版留作查證，再另外產生連續閱讀版或翻譯。這套做法會增加圖檔數量與視覺模型用量，先挑一般內文、圖表和掃描頁各一張，確認重建結果值得投入時間。

## 03. 功能詳細介紹

### 依輸入檢查環境

執行 `scripts/preflight.py` 查看 PDF 渲染、文字層、簡報轉換、圖片與 OCR 語言工具。PDF 常用 pdftoppm 和 pdfinfo，PPTX 需注意 soffice，文字抽取看 MarkItDown。依輸入補齊需要的項目即可。

### 選快速或按頁校準

線性文字用 `fast` 做初步清理。一般講義選 `page-aligned`，每頁或每張投影片各成一節，保留標題和來源。長截圖可按視覺區域拆開，避免上下卡片的內容接在一起。

### 逐頁核對高密度圖表

`deep-visual` 要求以原始解析度看圖，重建流程、矩陣、時間線或儀表板。要求回報實際開啟原圖的頁數，將縮圖瀏覽另外記錄。若路徑或箭頭方向無法確定，先保留疑點。

### 轉寫掃描原文

無文字層時用 `transcribe`，優先讓視覺模型按頁轉寫，無法使用時才退回 Tesseract。要求保留原字、表格與單位，不加版面評論。難辨的小字要標明，避免把猜測的金額當成原文。

### 管理頁清單與證據

原始文字、截圖、頁面清單及分批草稿放在 `.ky-md-work/<source-name>/`。可用每頁文字長度和檢查優先順序找異常空頁。若日後仍要連回截圖，整理暫存前先確認引用位置。

### 分開原文與衍生版本

預設產出 `source.calibrated.md`。另要大綱時增加 `source.outline.md`，翻譯另存 `source.calibrated.zh.md`。連續閱讀版從校準後的內容產生，保留原文版供日後追查。

### 驗收格式和來源

`scripts/check_output.py` 會檢查頁碼連續、每頁一條來源、圖片連結和表格能否呈現，也會指出空泛的版面說明。修正後重跑，另人工抽查原圖和轉寫數字，格式檢查無法取代內容校對。

### 選擇可接受的資料處理方式

本機渲染和模型讀圖是兩個步驟。處理私人檔案前先確認代理程式使用哪個模型、會送出哪些頁面，再決定是否改用局部樣本。README 未承諾整套視覺流程都在本機完成。

## 04. 實際應用情境

1. 把一套課程簡報重建成按頁筆記與大綱，從大綱挑三點回查原頁，確認沒有把相鄰投影片混在一起。
2. 將含流程圖的技術報告交給深度視覺模式，逐條比對箭頭和分支條件，留下模糊標籤的原圖位置。
3. 拿掃描清單做逐頁轉寫，對照首列、末列和合計數，分開保存校準版與後續翻譯。

## 05. 安裝與使用方式

1. 先從官方專案取得完整資料夾。Windows 使用預設技能位置時放到 `$HOME\.codex\skills\ky-markdown-rebuilder`，確認目錄內有 `SKILL.md`。
2. 執行 `python "$HOME\.codex\skills\ky-markdown-rebuilder\scripts\preflight.py"`，按要處理的格式確認缺少哪些工具。不要把預檢成功視為每種文件都能正確轉換。
3. 用三頁公開講義試「`$ky-markdown-rebuilder` 以 page-aligned 重建，另做大綱，列出實際看過原圖的頁碼與未辨識處」。核對三個來源行、圖片位置及檢查器結果。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [LiteParse](run-llama--liteparse.md)|大量文字型 PDF 和 Office 初步匯入|本機轉檔快，複雜圖示關係需另看原圖 |
| [OpenDataLoader PDF](opendataloader-project--opendataloader-pdf.md)|希望自動留下表格、章節和座標|適合建立索引，閱讀版和翻譯仍要另外整理 |

## 07. 綜合評價

**值得用重要教材先試三頁。** 優先看它能不能保留圖示關係、指出讀不清楚的內容，並讓每段都找得到原頁。若檔案原本就是清楚的單欄文字，直接抽取更節省額度。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 5 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **85** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/KyrieCheungYep/ky-markdown-rebuilder/blob/7356f1de095c03b4508a84bcb1d5dd17e9f09333/README.md) · [專案快照 7356f1d](https://github.com/KyrieCheungYep/ky-markdown-rebuilder/tree/7356f1de095c03b4508a84bcb1d5dd17e9f09333) · [回收藏首頁](../README.md)
