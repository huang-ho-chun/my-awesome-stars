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
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-18'
feature_count: 26
research_level: A
research_status: completed
last_reviewed: '2026-12-17'
reviewed_commit: 3ad018d01cdd2227f8e0942c18b199df547503b5
tested: false
score: 92
priority: P1
confidence: 中
---

# MarkItDown｜把 Word、簡報與 PDF 轉成可搜尋的 Markdown 筆記

**92 / 100　·　P1　·　★★★★★**　 [官方專案](https://github.com/microsoft/markitdown) · [RAG 分類導覽](../dashboard/rag.md) · [本批九篇導覽](../dashboard/pilot-2026-12-16.md)

上手門檻 **中**　｜　維護成本 **低**　｜　文件查核可信度 **中**　｜　未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 26 項功能索引</summary>

- [PDF 文字擷取](#pdf-文字擷取)
- [Word 文件](#word-文件)
- [PowerPoint 投影片與講者備忘稿](#powerpoint-投影片與講者備忘稿)
- [Excel 活頁簿](#excel-活頁簿)
- [Outlook 郵件](#outlook-郵件)
- [HTML 網頁](#html-網頁)
- [CSV 表格](#csv-表格)
- [JSON 與 XML 資料](#json-與-xml-資料)
- [EPUB 電子書](#epub-電子書)
- [ZIP 壓縮包](#zip-壓縮包)
- [圖片與音訊中繼資料](#圖片與音訊中繼資料)
- [圖片描述與自訂提示詞](#圖片描述與自訂提示詞)
- [音檔語音轉文字](#音檔語音轉文字)
- [YouTube 字幕文字](#youtube-字幕文字)
- [命令列輸出與管線](#命令列輸出與管線)
- [Python 批次處理](#python-批次處理)
- [外掛管理](#外掛管理)
- [Office 圖片文字辨識](#office-圖片文字辨識)
- [掃描頁與混合 PDF 辨識](#掃描頁與混合-pdf-辨識)
- [大檔與資源限制](#大檔與資源限制)
- [Azure Document Intelligence 文件版面](#azure-document-intelligence-文件版面)
- [文件欄位查詢與附加分析](#文件欄位查詢與附加分析)
- [Azure Content Understanding 多媒體分析](#azure-content-understanding-多媒體分析)
- [自訂分析器與格式分流](#自訂分析器與格式分流)
- [Docker 容器執行](#docker-容器執行)
- [MCP 轉檔服務](#mcp-轉檔服務)

</details>

## 01. 基本資料

| 項目 | 說明 |
|---|---|
| 官方入口與下載 | [官方指南](https://github.com/microsoft/markitdown#readme) · [PyPI 套件](https://pypi.org/project/markitdown/) · [版本紀錄](https://github.com/microsoft/markitdown/releases) |
| 類型 | 把文件與媒體內容轉成 Markdown 的命令列工具，也能供其他程式呼叫 |
| 平台 | Windows、macOS、Linux 可循 Python 方式安裝，查核版本要求 Python 3.10～3.14。另有 Docker 用法 |
| 費用 | 本機轉換免費。雲端辨識、視覺模型和 Azure 服務可能另計費 |
| 中文 | 可用繁中樣本測試文字擷取。沒有內建翻譯步驟，辨識品質受原檔、字型與模型影響 |
| 離線 | 裝妥相應套件後，一般本機文件可離線轉換。YouTube、線上語音辨識與雲端分析需連網 |
| 硬體 | 官方未列統一最低規格。大量圖片、長篇 PDF 和壓縮檔須考量記憶體與展開空間 |
| 維護 | [v0.1.10](https://github.com/microsoft/markitdown/releases/tag/v0.1.10) 增加文件欄位擷取與資源限制，並修正 Windows 下 ExifTool 路徑的大小寫問題 |

## 02. 專案介紹

同一門課可能同時有 PDF 講義、PowerPoint 簡報、Word 作業和補充網頁。幾個月後只記得老師提過「代理檔」，卻忘了出現在哪一份材料。MarkItDown 能把不同格式的文字轉成 Markdown，盡量保留標題、清單、表格和連結。把轉檔結果放在同一個資料夾，就能跨檔搜尋，再依檔名回到原始資料查證。

最適合先試的是能直接選取文字的文件。掃描講義、圖片裡的選單，以及靠箭頭才能理解的流程圖，都可能只剩下零碎文字。建議保留原檔，將轉出的 Markdown 當作搜尋與整理的副本。先檢查幾個關鍵數字和段落，才交給摘要工具或放進 Obsidian。

## 03. 功能詳細介紹

依[查核版本的支援格式與選配套件](https://github.com/microsoft/markitdown/blob/3ad018d01cdd2227f8e0942c18b199df547503b5/README.md)整理。下方的 `[pdf]` 等名稱代表安裝時選用的套件組合。`[all]` 可一併裝入官方選配依賴，外掛、帳號與雲端額度仍要另外準備。

### PDF 文字擷取

安裝 `[pdf]`，先用能選取文字的講義測試。轉完搜尋一個罕見詞，再抽查雙欄段落的閱讀順序和跨頁表格。若掃描頁只轉出頁碼，改用後面的 OCR 路徑，並比對原頁。

### Word 文件

`[docx]` 適合把教學步驟、會議紀錄或規格書轉成可搜尋的段落，盡量留下標題、清單、連結及表格。若步驟寫在截圖中，要另外處理圖片。交付用文件仍保留 Word 原稿。

### PowerPoint 投影片與講者備忘稿

`[pptx]` 能處理投影片上的文字、表格、圖表及講者備忘稿。拿一張只有短標題、說明全寫在備忘稿的投影片測試，確認兩部分都找得到。動畫先後順序和箭頭指向仍要回看原檔。

### Excel 活頁簿

`[xlsx]` 處理新式活頁簿，較舊的 `.xls` 另有 `[xls]`。轉出的工作表適合搜尋品項、日期及數值。若原表靠合併儲存格表示分類，先抽查欄名和小計是否對得上，公式運算保留在原表。

### Outlook 郵件

`[outlook]` 可處理另存的 Outlook 郵件檔。整理專案往返時，先用一封含回覆引文的 `.msg` 核對主旨和內文，避免把舊信中的提案當成本次結論。需要的附件仍應另外清點。

### HTML 網頁

把已保存的 HTML 或可直接取得內容的網址轉成 Markdown，方便在筆記中搜尋教學段落及追蹤超連結。若關鍵資料在登入後或按按鈕才出現，先檢查取得的頁面內容是否齊全。

### CSV 表格

以文字方式整理匯出的清單，讓欄名和資料一起被搜尋。先取一列有引號、逗號及換行的資料，核對欄位有沒有錯位。需要排序或計算時繼續使用原始 CSV。

### JSON 與 XML 資料

可將這類文字資料納入同一批 Markdown，適合搜尋設定名稱或定位記錄。若要比對巢狀關係、資料型別或做精確統計，仍以原始檔為準，轉檔不會替你設計分析表格。

### EPUB 電子書

把電子書的文字整理成可搜尋的閱讀材料。可用章名、內文中的專有名詞及一則註腳檢查結果。頁碼會隨閱讀裝置和字級改變，引用時宜另記原書及章節。

### ZIP 壓縮包

逐一處理封裝內的檔案，適合快速找出某個關鍵詞在哪批課程資料中。若包內混有掃描件、同名附件或不支援的格式，轉完還要對照原始清單，記下未取得內容的項目。

### 圖片與音訊中繼資料

可擷取檔案裡已有的 EXIF 等資訊。先用一張已知拍攝日期的照片核對欄位。若檔案在分享時已移除這些資訊，就無法靠轉檔補回。讀到檔案資訊也不代表已取得畫面描述或逐字稿。

### 圖片描述與自訂提示詞

圖片和 PPTX 可以指定 `llm_client` 與 `llm_model` 產生圖說，還可用 `llm_prompt` 指定描述重點。例如要求列出畫面中可見的選單與按鈕。若圖說提到原圖沒有的步驟，應刪去推測並回看畫面。

### 音檔語音轉文字

`[audio-transcription]` 提供 WAV、MP3 的語音辨識。先取一小段含繁中專有名詞的錄音，核對人名和數字。內建辨識路徑涉及線上服務，若需要離線、逐句時間碼或分辨說話者，應另外評估轉錄工具。

### YouTube 字幕文字

`[youtube-transcription]` 可從 YouTube 網址取得可用的字幕文字。整理課程時另存影片網址及 ID，先檢查實際語言。沒有合適字幕時，需要另找語音來源做轉錄，不能由空白結果推斷影片沒有講話。

### 命令列輸出與管線

可直接顯示結果、用 `-o` 指定檔名，或從標準輸入讀取資料再將結果交給下一個工具。Windows 初次使用建議明確指定輸出檔名並保留原副檔名，例如 `課程.pdf.md` 與 `課程.pptx.md`，避免兩個檔案互相覆蓋。

### Python 批次處理

需要反覆轉換時，可讓自己的批次流程逐檔呼叫 `convert()`，讀取 `text_content` 並記錄成功或失敗。只處理本機檔時可選 `convert_local()`，已有下載結果或二進位串流時另有 `convert_response()` 和 `convert_stream()`。

### 外掛管理

第三方外掛預設關閉。`--list-plugins` 用於檢查已安裝項目，`--use-plugins` 才會啟用。先對同一份樣本保留一般轉檔結果，再開外掛比較多出了什麼，有助於查出內容遺漏發生在哪一步。

### Office 圖片文字辨識

另裝 [markitdown-ocr](https://github.com/microsoft/markitdown/blob/3ad018d01cdd2227f8e0942c18b199df547503b5/packages/markitdown-ocr/README.md)，啟用外掛並設定視覺模型。未提供模型用戶端時，外掛可能載入成功卻略過辨識。可自訂提示詞，要求保留原文、單位和換行。

| 格式 | 圖片文字要去哪裡找 |
|---|---|
| DOCX | 看圖片所在的段落、清單或儲存格 |
| PPTX | 先檢查模型圖說，未取得圖說時才會嘗試 OCR |
| XLSX | 在工作表資料表後方找圖片區，無法直接按圖片所在列對應 |
| XLS | 舊格式仍走一般轉換，這個外掛未提供圖片辨識 |

### 掃描頁與混合 PDF 辨識

同一個 [OCR 外掛](https://github.com/microsoft/markitdown/blob/3ad018d01cdd2227f8e0942c18b199df547503b5/packages/markitdown-ocr/README.md)可在有文字的頁面中辨識圖片，並把沒有可擷取文字的頁面整頁轉成影像辨識。部分解析失敗的 PDF 也會改走頁面成像。先抽查一頁純掃描、一頁圖文混排，確認沒有漏掉標示。

### 大檔與資源限制

[v0.1.10 發行紀錄](https://github.com/microsoft/markitdown/releases/tag/v0.1.10)列出壓縮檔展開、PDF 轉換、OCR 圖片及頁面成像的可設定限制。大量轉檔遇到限制時，先記下檔名、拆小檔案再試，並把中斷項目留在待處理清單。

### Azure Document Intelligence 文件版面

安裝 `[az-doc-intel]` 後，以 `-d` 搭配服務端點與認證，讓雲端服務處理掃描文字和複雜版面。可選擇預建或自訂模型。先比較同一頁的表格欄位與閱讀順序，確認品質確有改善再擴大用量。

### 文件欄位查詢與附加分析

可指定欄位查詢，例如標題與作者。模型回傳的欄位可寫在 Markdown 開頭的 YAML，單份看 `fields`，多份看 `documents`。空結果可能沒有前置資料。依[官方選項說明](https://github.com/microsoft/markitdown#azure-document-intelligence)，附加分析預設關閉。

| 需求 | 選項與費用提醒 |
|---|---|
| 條碼、鍵值對、語言 | `barcodes`、`keyValuePairs`、`languages` |
| 公式、細字、字型 | `formulas`、`ocrHighResolution`、`styleFont` 另計費 |
| 查詢指定欄位 | `queryFields` 另有計價方式 |

### Azure Content Understanding 多媒體分析

`[az-content-understanding]` 搭配 `--use-cu` 可依文件、圖片、音訊或影片自動挑選分析器。這是[官方比較表](https://github.com/microsoft/markitdown#azure-content-understanding)列出的影片檔分析方式。它會呼叫計費服務，與前面直接取得 YouTube 字幕的流程不同。

### 自訂分析器與格式分流

指定 `cu_analyzer_id` 可用特定分析器抽取單據日期、供應商等欄位，寫成 YAML。以 `cu_file_types` 限定交給雲端的格式，例如只送影片，讓普通文件沿用本機轉換。先核對輸出欄位和呼叫次數，再處理整批。

### Docker 容器執行

官方提供從專案目錄建置映像、透過標準輸入送入檔案的方式。適合原本就在使用容器的人，能把轉換環境和其他 Python 套件分開。只偶爾轉一份講義時，先用虛擬環境會少一道建置步驟。

### MCP 轉檔服務

另裝 [markitdown-mcp](https://github.com/microsoft/markitdown/blob/3ad018d01cdd2227f8e0942c18b199df547503b5/packages/markitdown-mcp/README.md) 後，相容的本機助理可呼叫 `convert_to_markdown(uri)` 取得內容。支援檔案、HTTP、HTTPS 和資料 URI。預設使用 STDIO，另有 Streamable HTTP 與 SSE，可先限於本機使用。

## 04. 實際應用情境

**跨格式搜尋課程。** 將講義和簡報轉到同一資料夾，搜尋「代理檔」和「proxy」。先讀命中的段落，需要核對操作畫面時，再打開同名投影片。

**核對新版講義。** 分別轉出新舊版本，找出課程日期、作業期限與評分表差異。若表格看似少了一欄，回原檔確認是改版還是轉檔錯位。

**補齊影片教學。** 把字幕和配套文件放在一起，搜尋「依圖設定」之類的句子。凡是靠畫面才能理解的地方，在筆記補上原影片時間碼或投影片編號。

**做複習題。** 讓摘要工具從已核對的段落產生問答，每題附來源檔名與章節。若答案只能從圖中判讀，就保留原圖連結並標明待確認。

```mermaid
flowchart LR
  A[保留原始文件] --> B[另存 Markdown]
  B --> C{關鍵內容吻合嗎}
  C -->|是| D[放入筆記並建立索引]
  C -->|否| E[核對原頁或另做辨識]
  E --> C
```

## 05. 安裝與使用方式

先把一份可選取文字的 `sample.pdf` 放在空白測試資料夾。下列是 Windows PowerShell 操作範例，使用獨立環境即可，無須先開啟雲端服務。

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "markitdown[pdf,docx,pptx]"
.\.venv\Scripts\markitdown.exe sample.pdf -o sample.pdf.md
```

確認 Python 版本在支援範圍內再安裝。開啟輸出檔，核對繁中文字、頁尾內容和表格列數。接著用同一指令替換輸入與輸出檔名，完成以下四份樣本。

| 樣本 | 預先記下 | 驗收時比對 |
|---|---|---|
| PDF | 跨頁表格的一列 | 數字與欄名仍配對 |
| DOCX | 一段編號說明 | 標題和步驟順序正確 |
| PPTX | 一張圖和講者備忘稿 | 可找到文字，需補圖之處有標記 |
| HTML | 一個連結 | 顯示文字與目標網址吻合 |

四份應分別產生四個檔案。空檔、漏頁、錯欄和缺圖都要另記，避免將缺少內容的版本直接匯入正式筆記。

## 06. 替代方案比較

| 選項 | 適合什麼材料 | 怎麼選 |
|---|---|---|
| MarkItDown | 多種格式混在一起 | 優先驗證跨檔搜尋與表格擷取 |
| [Pandoc](https://pandoc.org/) | 有結構的文件，需要在多種格式間轉換 | 在意輸出樣式或要再製成其他格式時比較 |
| [Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 截圖和掃描頁居多 | 先看中文辨識結果，再決定要不要接文件整理流程 |
| 直接閱讀原檔 | 圖解、版面或動畫決定內容意義 | 少量文件直接加頁碼索引，保留原貌 |

## 07. 綜合評價

**值得優先拿四份常用文件試轉。** 最大好處是能用同一個搜尋方式查講義、簡報和網頁，日後也能重做索引。主要限制是轉出文字不代表圖表與步驟完整。若四份樣本的關鍵內容都能核對，便值得批次整理。若每份都得逐頁補圖，先保留原頁索引，只轉可直接利用的部分。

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

**官方資料**　[支援格式與用法](https://github.com/microsoft/markitdown#readme) · [OCR 外掛](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-ocr) · [MCP 服務](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) · [發行紀錄](https://github.com/microsoft/markitdown/releases)

查核於 2026-12-17 · [專案快照 3ad018d](https://github.com/microsoft/markitdown/tree/3ad018d01cdd2227f8e0942c18b199df547503b5) · [返回分類清單](../README.md)
