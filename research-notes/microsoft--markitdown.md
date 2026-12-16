---
title: MarkItDown
repository_id: 888092115
repository: microsoft/markitdown
category: RAG & 知識管理
tags:
- 文件轉換
- Markdown
- PDF
- MCP
license: MIT
research_template_version: '1.0'
research_level: A
research_status: completed
last_reviewed: '2026-12-16'
reviewed_commit: 3ad018d01cdd2227f8e0942c18b199df547503b5
tested: false
score: 92
priority: P1
confidence: 中
---

# MarkItDown｜把 Word、簡報與 PDF 轉成可搜尋的 Markdown 筆記

**92 / 100　·　P1　·　★★★★★**　 [官方專案](https://github.com/microsoft/markitdown) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **中**　｜　維護成本 **低**　｜　文件查核可信度 **中**　｜　未實測

> 同一份課程有投影片、講義和網頁補充資料時，先把各檔轉成純文字筆記，就能跨檔找出講者在哪裡提過某個概念。

| 快速判斷 | 使用建議 |
|---|---|
| 值得先試 | 常整理可選取文字的 PDF、Word、PowerPoint，希望交給 Codex 搜尋、比對或摘要 |
| 要先抽查 | 掃描件、手寫字、合併儲存格、跨頁表格或依賴圖片解釋的流程 |
| 費用與難度 | 本機文件轉換免費，安裝難度中等。雲端文件辨識另計費 |
| 最容易忽略 | 轉出的檔案即使有文字，也可能漏掉圖上的步驟或把數字排到錯誤欄位 |

<details>
<summary>展開文章目錄</summary>

- [01 專案概覽](#01-專案概覽)
- [02 專案背景與定位](#02-專案背景與定位)
- [03 核心功能](#03-核心功能)
- [04 使用情境](#04-使用情境)
- [05 從文件到可查詢筆記](#05-從文件到可查詢筆記)
- [06 安裝與使用需求](#06-安裝與使用需求)
- [07 維護狀態](#07-維護狀態)
- [08 授權、費用與隱私](#08-授權費用與隱私)
- [09 替代方案](#09-替代方案)
- [10 個人應用價值](#10-個人應用價值)
- [11 Codex 整合](#11-codex-整合)
- [12 研究結論](#12-研究結論)

</details>

## 01. 專案概覽

[Microsoft MarkItDown](https://github.com/microsoft/markitdown) 把不同格式的內容整理成 Markdown，盡量保留標題、清單、表格和連結。產生的 `.md` 可以直接開啟、搜尋，或交給筆記與文字分析工具。原檔仍要保留，特別是需要核對版面或引文的資料。

## 02. 專案背景與定位

想知道「哪堂課有講字幕校正」，逐一開簡報找會很費時。MarkItDown 處理的是搜尋前的準備工作。它讓搜尋工具讀得到更多文件中的文字，後續仍要另外安排索引、提問和摘要。若只想原樣列印講義，保留 PDF 就夠了。

## 03. 核心功能

| 來源 | 能拿來做什麼 | 優先核對 |
|---|---|---|
| DOCX、PPTX | 擷取章節、條列與投影片文字 | 條列層級、圖內註記 |
| PDF、HTML、EPUB | 搜尋講義、文章與電子書 | 雙欄順序、標題與連結 |
| Excel、CSV、JSON、XML | 讓 AI 讀取清單與紀錄 | 代碼前導零、日期與單位 |
| ZIP、圖片、音訊 | 讀取壓縮檔內容，擷取部分媒體資訊 | 解壓規模、額外服務與資料流向 |

## 04. 使用情境

整理一門影片剪輯課時，可把各週講義依課次轉成 Markdown，再搜尋「代理檔」「proxy」兩種寫法，列出相關檔名、段落和操作步驟。若文字只寫「依圖設定」，就把那一頁列為待核對，回頭看原圖，避免推測畫面上的參數。

## 05. 從文件到可查詢筆記

```mermaid
flowchart LR
    A[原檔副本] --> B{文字可選取嗎}
    B -->|可以| C[轉為 Markdown]
    B -->|整頁是圖片| D[先做 OCR]
    C --> E[抽查順序與數字]
    D --> E
    E --> F[保留原檔連結再入庫]
```

遇到文字與掃描頁混合的 PDF，先找出轉換後漏字的頁面，再針對缺頁補做光學文字辨識（OCR）。這能減少重複辨識同一段文字。

## 06. 安裝與使用需求

官方列出 Python 3.10～3.14。以下為 Windows PowerShell 的預計試用方式，假設已安裝相容的 Python，並在測試資料夾放好 `sample.pdf`。以下指令供試用時參考。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "markitdown[pdf,docx,pptx]"
.\.venv\Scripts\markitdown.exe sample.pdf -o sample.md
```

可依需要補裝 `xlsx` 或選用 `markitdown[all]`。只轉內建支援的文字文件可用本機處理，不用提供模型金鑰。批次整理前先比對輸出檔名，例如 `課程.pdf` 與 `課程.pptx` 分別輸出為 `課程.pdf.md`、`課程.pptx.md`，避免同名覆寫。

## 07. 維護狀態

[v0.1.10 發行說明](https://github.com/microsoft/markitdown/releases/tag/v0.1.10) 記錄了 PDF、OCR 和壓縮檔的資源限制調整，以及 Windows 上辨識 ExifTool 目錄的修正。這些改動對大量整理檔案有實際影響。升級前後可用同一批樣本比對漏頁與轉換失敗項目。

## 08. 授權、費用與隱私

主程式採 [MIT 授權](https://github.com/microsoft/markitdown/blob/main/LICENSE)。官方提醒，圖片描述和語音轉錄會用到網路服務，Azure 文件處理也會產生 API 費用。另裝 OCR 外掛還要啟用並設定視覺模型，缺少模型用戶端時可能略過辨識。處理私人資料時，先確認功能會把內容送往何處。

工具會使用執行帳號的讀取權限。第一次試用限於指定的本機文件副本，避免讓自動化流程開啟來路不明的網址或壓縮檔。

## 09. 替代方案

| 需求 | 優先選擇 | 取捨 |
|---|---|---|
| 一批混合格式的參考資料要供搜尋 | MarkItDown | 省去逐種格式手動整理，仍要抽查圖表 |
| 主要處理掃描講義、截圖 | [Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 可離線辨識圖片與 PDF，章節層級另行整理 |
| Markdown 要匯回 Word 或轉成 HTML | [Pandoc](https://pandoc.org/MANUAL.html) | 可選擇多種輸出格式，複雜表格仍可能失真 |

## 10. 個人應用價值

**更新課程筆記時先找差異。** 同一份教材有兩個版本時，分別轉檔後請 Codex 列出新增的章節、修改過的數字與原文位置。先排除換行和頁碼變動，再回到原件核對，能把複習時間集中在真正改變的地方。

**把常見錯誤整理成練習題。** 例如講義把匯出設定列成五個步驟，簡報另有兩張錯誤示範。可以讓 Codex 依已核對的文字出題，答案附上講義標題和原檔連結。只出現在截圖裡的選項，先留下待確認標記，等看過原圖再加入題庫。

## 11. Codex 整合

偶爾轉檔可由 Codex 呼叫命令列，或以 Python API 接進既有的報告整理流程。頻繁使用可評估官方 [MarkItDown MCP](https://github.com/microsoft/markitdown/blob/main/packages/markitdown-mcp/README.md) 的 `convert_to_markdown`。官方建議用於受信任的本機環境，與 Codex 的連線尚未實測。

可試著下達「逐檔列出原檔、輸出檔、失敗原因和缺字疑慮。先不要改動原筆記，也不要自動補寫缺失的數字。」

## 12. 研究結論

**優先試用在可選取文字的講義與簡報。** 加分在於同一工具能處理多種文件，且有命令列及官方 MCP。扣分在於掃描頁需另行辨識，圖表失真也增加核對時間。

最小驗收可各選一份 DOCX、PPTX、PDF 和 HTML，事先記下每份最重要的一個標題、數字或連結。四份都要有對應輸出，關鍵值和表格列數必須吻合。任何錯欄、漏頁或未保留的圖說都應列入例外清單，通過後才納入正式筆記。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **92** | **100** |

分數按本篇使用情境與公開文件估計，未做效能測試。

</details>

## 參考資料

- [Microsoft 官方使用指南與支援格式](https://github.com/microsoft/markitdown/blob/main/README.md)
- [Microsoft 官方版本紀錄](https://github.com/microsoft/markitdown/releases)
- [官方 MCP 使用方式與存取範圍](https://github.com/microsoft/markitdown/blob/main/packages/markitdown-mcp/README.md)

查核於 2026-12-16 · [專案快照 3ad018d](https://github.com/microsoft/markitdown/tree/3ad018d01cdd2227f8e0942c18b199df547503b5) · [返回分類清單](../README.md)
