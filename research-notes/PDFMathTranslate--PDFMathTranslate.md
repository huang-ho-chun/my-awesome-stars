---
title: "PDFMathTranslate"
repository: PDFMathTranslate/PDFMathTranslate
category: RAG & 知識管理
tags: [PDF 版面翻譯, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 85d8b1bd526070b9dc37ff939cff1d392a860c37
tested: false
confidence: 中
feature_count: 9
score: 87
priority: P2
---

# PDFMathTranslate｜把技術論文翻成保留公式與版面的雙語 PDF

**87 / 100 · P2 · ★★★★**　[官方專案](https://github.com/PDFMathTranslate/PDFMathTranslate) · [分類導覽](../dashboard/rag.md)

上手門檻 **低** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [指定頁面與雙語輸出](#指定頁面與雙語輸出)
- [切換翻譯服務與繁中用語](#切換翻譯服務與繁中用語)
- [保護公式及修正排版](#保護公式及修正排版)
- [辨識純掃描頁](#辨識純掃描頁)
- [檢查掃描段落重排](#檢查掃描段落重排)
- [加速純文字文件](#加速純文字文件)
- [比較兩種翻譯核心](#比較兩種翻譯核心)
- [批次管理與重翻](#批次管理與重翻)
- [使用圖形介面與文獻工具](#使用圖形介面與文獻工具)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/README.md) · [發行頁](https://github.com/PDFMathTranslate/PDFMathTranslate/releases) |
| 類型 | PDF 版面翻譯 |
| 平台 | [線上試用](https://pdf2zh.com/)、Windows x64、Python 3.11 至 3.12、Docker |
| 費用 | 線上有免費入口，翻譯服務依供應商計價 |
| 中文 | 有[繁中說明](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/docs/README_zh-TW.md)，目標語碼依翻譯服務 |
| 離線 | OCR 資料可快取，預設翻譯需連線 |
| 硬體 | 一般文件未列顯卡門檻，精確模式另需環境 |
| 維護 | 2026-12-20，可查[變更紀錄](https://github.com/PDFMathTranslate/PDFMathTranslate/commits/85d8b1bd526070b9dc37ff939cff1d392a860c37/) |

## 02. 專案介紹

讀英文論文時，若把段落逐一貼到翻譯網頁，很難同時看懂公式編號、圖說與前後文。PDFMathTranslate 可以從本機檔案或網址讀取 PDF，把翻譯放回對應位置，並輸出一份譯文與一份可對照原文的雙語文件。適合先讀摘要和方法，再決定是否值得翻完整篇。

處理方式取決於檔案本身。有文字層的文章可快速試翻，複雜公式和圖表應先採一般版面分析，純掃描頁則要另外準備 OCR 語言資料。若要使用台灣繁體中文，必須先確認所選服務的目標語碼和實際用詞。

## 03. 功能詳細介紹

### 指定頁面與雙語輸出

輸入 PDF 路徑或線上網址，用 `-p 1` 先翻第一頁，`-o` 指定輸出資料夾。原檔名後綴 `-mono.pdf` 為譯文、`-dual.pdf` 為雙語版。先拿雙語檔核對圖說位置、引用編號和頁面裁切。

### 切換翻譯服務與繁中用語

`-li` 指定原語言，`-lo` 選目標，`-s` 選服務，預設 Google。依[服務與語碼說明](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/docs/ADVANCED.md#languages)確認繁中代碼，避免直接把 zh 當成台灣用語。接受提示詞的服務可用 `--prompt` 加入術語要求。

### 保護公式及修正排版

遇到公式符號被誤譯，可用 `-f`、`-c` 依字型和字元設定例外。複雜頁面先看一般模式的表格、目錄與註解，再評估 `--compatible`、`--skip-subset-fonts` 或 `--onnx` 指定自訂版面模型。

### 辨識純掃描頁

安裝 `pdf2zh[ocr]` 後，快速模式會處理選定的純影像頁，略過空白頁、已有文字層及混有文字的掃描頁。初次下載語言資料後可重用，`PDF2ZH_OCR_LANGUAGE` 可覆寫來源語言，`TESSDATA_PREFIX` 可指向既有資料。

### 檢查掃描段落重排

OCR 會按版面區域重組段落、處理折行和軟連字，再縮小字級配合原框。主要針對白底掃描，辨識出的圖、表及獨立公式會保留。遇手寫或行內公式時要對照原頁，尤其是負號、上下標和小數點。

### 加速純文字文件

安裝 `pdf2zh[ultrafast]` 後用 `--ultrafast` 依原生文字座標排版，略過 ONNX 與 OCR，無文字頁維持原樣。只適用快速命令列，不能和 GUI、伺服器、precise、BabelDOC 或自訂 ONNX 合用，檔案也可能較大。

### 比較兩種翻譯核心

預設 `--mode fast` 採第一版流程。實驗性的 `--mode precise` 需要第二版子模組與隔離環境。先取相同的一頁方法章，比對中英混排間距、公式位置及頁尾溢出，再決定是否值得多維護一套環境。

### 批次管理與重翻

用 `--dir` 指定一批 PDF，`--config` 保存設定，`-t` 控制同時處理數量。一般模式預設 4，ultrafast 預設 16；遇服務限流可降低。`--ignore-cache` 可略過翻譯快取，ultrafast 下讀寫都會略過。

### 使用圖形介面與文獻工具

`pdf2zh -i` 開啟[網頁介面](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/docs/README_GUI.md)，`--serverport` 可改埠號。公開連結和存取控制分別有 `--share`、`--authorized`，個人使用可留在本機。Zotero 另有[外掛](https://github.com/guaguastandup/zotero-pdf2zh)。

## 04. 實際應用情境

1. 把論文摘要與一頁公式密集的內文分別試翻，在雙語檔核對變數與段落位置，再決定是否翻完。
2. 找一份掃描與文字混合的講義，抽查兩種頁面各一張，辨別哪些頁面需先用其他 OCR 補文字層。
3. 把同主題文獻放進獨立資料夾，統一專有名詞後批次處理，筆記中保留原文頁碼與雙語檔連結。

## 05. 安裝與使用方式

1. 先用[線上展示](https://pdf2zh.com/)測公開論文。Windows 本機可從[發行頁](https://github.com/PDFMathTranslate/PDFMathTranslate/releases)找 win64 ZIP，解壓後開啟 `pdf2zh.exe`。
2. 命令列可用 Python 3.11 或 3.12，在獨立環境執行 `pip install pdf2zh`，再用 `pdf2zh -i`。Docker 方式見[部署說明](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/README.md)，預設網頁埠 7860。
3. 先依供應商確認繁中語碼，指定一頁輸出，再開啟 mono、dual 兩份 PDF。確認「軟體」「記憶體」等用詞、公式和表格是否符合需求。
4. 遇到純掃描頁無譯文，確認使用快速模式及 OCR 額外套件；同頁已含少量文字時，可能需要先單獨處理該頁。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Rainman Translate Book|整本書要統一術語及輸出 EPUB|需 WSL 等環境，排版可能重組 |
| MinerU 加逐段翻譯|要把論文拆成可搜尋的 Markdown|需另做翻譯與原版面對照 |
| 閱讀器選字翻譯|只查少數術語|不會自動留下整份雙語 PDF |

## 07. 綜合評價

**建議先試一頁有公式的論文。** 能在原圖表旁閱讀繁中譯文時最有價值。若目標是建立逐段可查的知識庫，可把雙語檔當閱讀副本，索引另保留原文、頁碼和校對後的筆記。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/PDFMathTranslate/PDFMathTranslate/blob/85d8b1bd526070b9dc37ff939cff1d392a860c37/README.md) · [專案快照 85d8b1b](https://github.com/PDFMathTranslate/PDFMathTranslate/tree/85d8b1bd526070b9dc37ff939cff1d392a860c37) · [回收藏首頁](../README.md)
