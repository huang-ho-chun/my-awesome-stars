---
title: "LiteParse"
repository: run-llama/liteparse
category: RAG & 知識管理
tags: [本機文件解析工具, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 1d7542d827d0adf7c20c2babce4a5ff7703324a8
tested: false
confidence: 中
feature_count: 10
score: 90
priority: P1
---

# LiteParse｜先挑頁測試，再把整批 PDF 和簡報轉成可查詢筆記

**90 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/run-llama/liteparse) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [判斷是否需要辨識](#判斷是否需要辨識)
- [挑頁與控制批次](#挑頁與控制批次)
- [重建閱讀版](#重建閱讀版)
- [保留段落位置與書籤](#保留段落位置與書籤)
- [分開擷取原圖和截圖](#分開擷取原圖和截圖)
- [檢查表單和批註](#檢查表單和批註)
- [追查文字和圖形錯位](#追查文字和圖形錯位)
- [切換本機辨識引擎](#切換本機辨識引擎)
- [管理資料流和資源](#管理資料流和資源)
- [匯入其他文件](#匯入其他文件)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/run-llama/liteparse/blob/1d7542d827d0adf7c20c2babce4a5ff7703324a8/README.md) · [發行頁](https://github.com/run-llama/liteparse/releases) |
| 類型 | 本機文件解析工具 |
| 平台 | Windows、macOS、Linux，另有瀏覽器版本 |
| 費用 | 本機處理免雲端解析費，外接服務另計 |
| 中文 | 文件英文，掃描繁中需準備辨識語言資料 |
| 離線 | 本機可離線，外接 HTTP 辨識時影像會送往指定主機 |
| 硬體 | 可用 CPU，Office 文件另需 LibreOffice |
| 維護 | 2026-12-18，可查[變更紀錄](https://github.com/run-llama/liteparse/commits/1d7542d827d0adf7c20c2babce4a5ff7703324a8/) |

## 02. 專案介紹

一個資料夾裡可能同時有文字版論文、影印講義和原始投影片。LiteParse 讓你先看個別頁面的文字層情形，再決定哪些文件能快速轉檔，哪些值得花時間做光學文字辨識（OCR）。輸出可以是便於搜尋的純文字、適合放入筆記的 Markdown，或保留位置與結構的 JSON。

做個人資料庫時，建議留下原檔，再分開存放閱讀版和核對用的頁面截圖。後續若搜到一個可疑數字，就能回去看原表的單位和註腳。複雜表格的欄位和段落順序仍可能判錯，第一批宜選幾頁有代表性的內容先測。

## 03. 功能詳細介紹

### 判斷是否需要辨識

執行 `lit is-complex sample.pdf` 先看逐頁判斷。這一步只查文字層，適合找可能需要 OCR 的頁面。若某頁有文字卻讀成亂碼，仍要回到原圖確認，勿單靠簡單或複雜的標記決定品質。

### 挑頁與控制批次

`--target-pages "1-3,9"` 可先抽封面、目錄和一頁內文。確認後用 `lit batch-parse input output --format markdown` 分開來源和結果。預設每份最多一千頁，長手冊要核對 `--max-pages`。

### 重建閱讀版

選 `--format markdown` 會嘗試還原標題、表格、清單與連結。頁首頁尾若有章節名稱，用 `--keep-headers-footers` 保留。註腳被漏讀時再試 `--preserve-small-text`，檢查有無混入旁註。

### 保留段落位置與書籤

用 `--format json --extract-blocks` 取出依閱讀順序排列的段落、表格和座標。書籤 outline 涵蓋整份文件，即使只選幾頁也一樣。`page_index` 從零起算，做筆記頁碼時要加一。

### 分開擷取原圖和截圖

Markdown 預設留圖片位置，可用 `--extract-images --image-output-dir images` 另存內嵌圖片。若圖說、箭頭與圖形是分開畫的，改用 `lit screenshot sample.pdf --target-pages 3 -o shots` 保留整頁關係。

### 檢查表單和批註

JSON 可搭配 `--extract-annotations` 和 `--extract-form-fields` 取出註記與表單值。把一頁已填寫的測試表單對照輸出，確認值確實存在。建立共用索引前也要檢查是否包含私人欄位。

### 追查文字和圖形錯位

加上 `--extract-text-metadata` 檢視文字屬性，或用 `--extract-vector-graphics` 取出線段與圖形。若要逐字保留特殊標點，Python 介面可設定 `normalize_punctuation=False`，並抽查引號與破折號。

### 切換本機辨識引擎

內建 Tesseract 預設英文，可指定 `--ocr-language` 與 `--tessdata-path`。另可用 `lit models pull ocria-nano` 下載模型及執行環境，裝妥後預設引擎會改變。比較結果時固定 `--ocr-backend`。

### 管理資料流和資源

有自架服務才考慮 `--ocr-server-url`，先核對接收影像的主機。只讀原文字用 `--no-ocr`，電腦負載過高則降低 `--num-workers`。提高 `--dpi` 前先用一頁小字比較時間與正確率。

### 匯入其他文件

Office 文件會經 LibreOffice 轉換，涵蓋簡報、試算表和文書檔。Windows 若找不到程式，檢查其 program 資料夾是否在 PATH。先比對轉換前後頁數，字型替換可能影響換行和分頁。

## 04. 實際應用情境

1. 將一份課程講義的目錄與第三章轉成 Markdown，保留書籤 JSON，核對點回的原始頁碼。
2. 拿同一頁掃描表格測兩種辨識設定，對照日期、負號和單位，選定後才處理全冊。
3. 把簡報原圖與整頁截圖並排，將含箭頭和圖說的頁面連同原文存入筆記。

## 05. 安裝與使用方式

1. 在 Windows 的獨立 Python 環境執行 `python -m pip install liteparse`，或選用[其他安裝方式](https://github.com/run-llama/liteparse/blob/1d7542d827d0adf7c20c2babce4a5ff7703324a8/README.md#installation)。確認 `lit --help` 可呼叫。
2. 先對測試副本執行 `lit parse sample.pdf --target-pages 1-3 --no-ocr --format markdown -o sample.md`，確認頁面順序與表格。
3. 掃描件再備妥語言檔，移除 `--no-ocr` 重跑。核對首尾頁、頁數與一筆跨欄數字後才放大批次。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [pdf-inspector](firecrawl--pdf-inspector.md)|先分流大量不同類型 PDF|分類資訊細，Office 輸入要另轉 |
| [KY Markdown Rebuilder](KyrieCheungYep--ky-markdown-rebuilder.md)|高密度簡報要逐頁看圖校準|需要視覺模型與更多核對時間 |

## 07. 綜合評價

**適合優先測一小批。** 同一個命令列能處理文字、圖片與核對證據，適合個人筆記匯入。若抽查已有欄位串錯，把有問題的頁面交給逐頁校準流程，避免整批重跑。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **90** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/run-llama/liteparse/blob/1d7542d827d0adf7c20c2babce4a5ff7703324a8/README.md) · [專案快照 1d7542d](https://github.com/run-llama/liteparse/tree/1d7542d827d0adf7c20c2babce4a5ff7703324a8) · [回收藏首頁](../README.md)
