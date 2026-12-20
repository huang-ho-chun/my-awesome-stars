---
title: "OpenDataLoader PDF"
repository: opendataloader-project/opendataloader-pdf
category: RAG & 知識管理
tags: [結構化 PDF 解析工具, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 3b64084804dd111275d4acc94f3f44b0daad983a
tested: false
confidence: 中
feature_count: 9
score: 91
priority: P1
---

# OpenDataLoader PDF｜把報告轉成可分章檢索、能回到原頁引用的文件

**91 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/opendataloader-project/opendataloader-pdf) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [批次處理和多種輸出](#批次處理和多種輸出)
- [建立可回查的段落](#建立可回查的段落)
- [選擇閱讀順序](#選擇閱讀順序)
- [只把複雜頁交給模型](#只把複雜頁交給模型)
- [辨識繁中掃描件](#辨識繁中掃描件)
- [保留公式和圖表說明](#保留公式和圖表說明)
- [推估標題層級](#推估標題層級)
- [控制圖片與檔案保存](#控制圖片與檔案保存)
- [處理隱藏內容與聯絡資訊](#處理隱藏內容與聯絡資訊)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/opendataloader-project/opendataloader-pdf/blob/3b64084804dd111275d4acc94f3f44b0daad983a/README.md) · [發行頁](https://github.com/opendataloader-project/opendataloader-pdf/releases) |
| 類型 | 結構化 PDF 解析工具 |
| 平台 | Python、Node.js 或 Java，另有本機混合服務 |
| 費用 | 本機解析免雲端 API 費 |
| 中文 | 文字型中文可直接擷取，繁中掃描件須選語言 |
| 離線 | 標準與本機混合模式均可在本機處理，改用遠端服務時資料送至該端點 |
| 硬體 | Java 11 以上，Python 路線需 3.11 以上，預設可用 CPU |
| 維護 | 2026-12-17，可查[變更紀錄](https://github.com/opendataloader-project/opendataloader-pdf/commits/3b64084804dd111275d4acc94f3f44b0daad983a/) |

## 02. 專案介紹

用筆記搜尋報告裡的一個數字時，除了找出文字，還得知道它屬於哪個章節、哪張表、哪一頁。OpenDataLoader PDF 可以把同一份文件同時輸出成便於閱讀的 Markdown 和保留元素位置的 JSON。後續建立索引時若一併保存檔名、頁碼和座標，就有機會從答案回到原頁核實。

一般文字文件可直接在本機轉換。若碰到無框線表格、整頁掃描或數學公式，再加開混合服務，按需求選擇辨識方式。這讓你能先用一份熟悉的報告驗證引用是否準確，再決定要不要多維護一個模型服務。

## 03. 功能詳細介紹

### 批次處理和多種輸出

一次傳入多個檔案或資料夾，避免每份都重新啟動 Java。可選 Markdown、JSON、HTML、純文字和標示辨識範圍的 PDF。先看標示版定位錯欄，再回查閱讀版出錯的位置。

### 建立可回查的段落

JSON 保存元素類型、頁碼和邊界框。建立筆記時把章節、來源檔和頁碼一起保留，別只存文字。後續若接 LangChain，可另用 `langchain-opendataloader-pdf`，抽查切段後是否仍能追到原頁。

### 選擇閱讀順序

預設依版面分析多欄文件。已有正確標籤時可試 `--use-struct-tree`，沿用原本的標題、順序和表單狀態。這個選項對帶標籤的 PDF 會優先於混合模式，若標籤混亂應移除後再比較。

### 只把複雜頁交給模型

啟動本機後端後使用 `--hybrid docling-fast`，一般頁保留快速處理。指定 `--hybrid-url` 前確認主機位置。若要處理整份文件才改用 `--hybrid-mode full`，並留意耗時與資料傳送範圍。

### 辨識繁中掃描件

在後端加 `--force-ocr`。EasyOCR 可試 `--ocr-lang "ch_tra,en"`，改用 Tesseract 或其他引擎要換對應的語言代號。對照原圖抽查人名、數字和全形標點，避免只看英文辨識結果。

### 保留公式和圖表說明

公式用 `--enrich-formula` 轉成 LaTeX，圖像說明用 `--enrich-picture-description`，兩者都要求用戶端採完整模式。可用 `--picture-area-threshold 0.05` 略過小圖，再核對重要腳註是否遭省略。

### 推估標題層級

後端加 `--heading-hierarchy` 可參考書籤和章節編號分辨上下層。找一段跨頁小節和同名章節，檢查標題是否掛到正確父層，這會直接影響筆記搜尋時能不能找回完整上下文。

### 控制圖片與檔案保存

圖片可外存、內嵌或關閉，格式可選 PNG 和 JPEG。要搬進筆記庫時先決定是否連同圖片資料夾一起移動。已有記憶體中的 PDF 也能用 `convert_bytes` 直接取回字串，減少自行管理中間檔的需要。

### 處理隱藏內容與聯絡資訊

文件列出預設過濾透明、零字級及頁外內容。要把電話、網址和電子郵件換成占位符，需額外加 `--sanitize`。`--sanitize-rules` 會取代預設規則，應另查輸出是否誤刪需要保留的引文網址。

## 04. 實際應用情境

1. 用同一份白皮書產出兩種格式，從一段引文找回原頁範圍，測試是否足以支援第二大腦的來源核對。
2. 拿一頁無格線表格比較一般和混合模式，檢查表頭、數字與單位有沒有串到隔壁欄。
3. 把繁中掃描講義做成分章筆記，抽查目錄、公式及一張圖表，將無法辨識的部分連回原圖。

## 05. 安裝與使用方式

1. Windows 先用 `java -version` 和 `python --version` 核對版本，在獨立環境執行 `python -m pip install -U opendataloader-pdf`。
2. 先跑 `opendataloader-pdf sample.pdf --format markdown,json -o out`，核對輸出中相同段落的頁碼與原文。詳細參數見[命令列說明](https://opendataloader.org/docs/reference/cli-options)。
3. 需要模型時再安裝 `python -m pip install -U "opendataloader-pdf[hybrid]"`，另開終端執行 `opendataloader-pdf-hybrid --port 5002`。等待服務可用再跑 `opendataloader-pdf --hybrid docling-fast sample.pdf -o out-hybrid`。
4. 比較兩個資料夾相同頁面的表格和標題。若無實質改善，保留一般模式即可，避免常駐服務占用資源。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [LiteParse](run-llama--liteparse.md)|混有 Office 和 PDF，還要整頁截圖|處理來源較廣，複雜表格仍需核對 |
| [KY Markdown Rebuilder](KyrieCheungYep--ky-markdown-rebuilder.md)|少量高價值文件要逐頁比對原圖|人工作業與視覺模型成本較高 |

## 07. 綜合評價

**優先用在需要追溯出處的 PDF。** 實測時從三段搜尋結果反查原頁，尤其核對跨欄表格。若只是把單篇文章轉成純文字，額外維護 Java 和混合服務的收益有限。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **91** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/opendataloader-project/opendataloader-pdf/blob/3b64084804dd111275d4acc94f3f44b0daad983a/README.md) · [專案快照 3b64084](https://github.com/opendataloader-project/opendataloader-pdf/tree/3b64084804dd111275d4acc94f3f44b0daad983a) · [回收藏首頁](../README.md)
