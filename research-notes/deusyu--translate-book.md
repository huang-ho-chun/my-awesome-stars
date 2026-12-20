---
title: "Rainman Translate Book"
repository: deusyu/translate-book
category: RAG & 知識管理
tags: [電子書翻譯, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b
tested: false
confidence: 中
feature_count: 9
score: 81
priority: P2
---

# Rainman Translate Book｜分段翻譯整本電子書，維持繁中術語並保留雙語對照

**81 / 100 · P2 · ★★★★**　[官方專案](https://github.com/deusyu/translate-book) · [分類導覽](../dashboard/rag.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [匯入書籍與指定繁中](#匯入書籍與指定繁中)
- [先處理表格與公式](#先處理表格與公式)
- [保留插圖與相對路徑](#保留插圖與相對路徑)
- [先訂全書詞彙表](#先訂全書詞彙表)
- [分批翻譯與參考上下文](#分批翻譯與參考上下文)
- [中途接續與局部重翻](#中途接續與局部重翻)
- [隔離不同書稿與核對完整性](#隔離不同書稿與核對完整性)
- [製作逐段雙語版](#製作逐段雙語版)
- [匯出多種閱讀版本](#匯出多種閱讀版本)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/deusyu/translate-book/blob/edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b/README.md) · [發行頁](https://github.com/deusyu/translate-book/releases) |
| 類型 | 電子書翻譯 |
| 平台 | macOS、Linux，Windows 需在 [WSL](https://learn.microsoft.com/windows/wsl/) 執行 |
| 費用 | 翻譯使用代理與模型額度，依篇幅及重翻次數而異 |
| 中文 | 可明確指定 zh-TW |
| 離線 | 轉檔可在本機，翻譯是否離線取決於代理及模型 |
| 硬體 | Python 3.9 以上、Calibre、Pandoc，另需能啟動子代理的工具 |
| 維護 | 2026-12-19，可查[變更紀錄](https://github.com/deusyu/translate-book/commits/edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b/) |

## 02. 專案介紹

一本技術書分章翻譯時，第一章的「檢索」到了附錄可能變成「搜尋」，等讀到後面才決定專有名詞，又得回頭找出哪些章節受影響。Rainman Translate Book 先把書轉成 Markdown，再建立全書詞彙表、分批翻譯，保留每段的來源及完成狀態，讓中途停止或改詞後能接續處理。

適合想同時取得電子書、可編輯文件及雙語網頁的讀者。若要把譯文放進個人知識庫，可以用合併後的 Markdown 做索引，對照頁留作校稿。圖表密集的論文則要先確認原始文字、欄序與公式是否抽取正確。

## 03. 功能詳細介紹

### 匯入書籍與指定繁中

可交付 PDF、DOCX、EPUB、Markdown，明確寫出來源路徑和 `zh-TW`，再補上台灣慣用詞與不翻譯的產品名稱。一般電子書會經 Calibre 與 Pandoc 轉換，已有 Markdown 可直接從分段開始。

### 先處理表格與公式

多欄或數學文件可指定 MinerU、Marker 或 Docling，亦可先自行轉成 Markdown 後送入。公式以 LaTeX 保留，整塊展示公式不拆段，表格可用 Markdown 或 HTML。第一輪先找出最複雜的一頁人工核對。

### 保留插圖與相對路徑

Markdown 圖檔應放在文件所在資料夾或子目錄，也能使用內嵌資料。轉換時會將圖片整理到暫存區的 images。指到目錄之外的連結可能只保留原引用，移動譯稿時要連同插圖一起驗收，圖內文字另行確認。

### 先訂全書詞彙表

流程會抽取開頭、結尾及中間三段建立 `glossary.json`，可手動校正人名、別名與常用詞。先選十個容易混用的術語統一譯法，接著確認各章的出現次數和示例，避免只改到第一章。

### 分批翻譯與參考上下文

每段約 6,000 字元，預設一批最多八個子代理各自處理一段，另附相鄰段落短摘和本段術語。段落中的新名稱與歧義會寫進個別紀錄。抽查代名詞時，把前段最後一句和下一段開頭一起讀。

### 中途接續與局部重翻

保留 `run_state.json` 及既有輸出，中斷後可跳過有效且狀態一致的段落。失敗段會自動重試一次。詞彙表更新後依實際出現的詞及譯文規劃重翻，沒有用到該詞的段落通常可沿用。

### 隔離不同書稿與核對完整性

可用 `--temp-root` 分開不同版本。來源指紋會比對原檔、解析設定與目標語言，若其中一項改變，先另建工作區。合併前會檢查逐段對應、來源雜湊、空白輸出和註腳標記，語意仍需人工驗讀。

### 製作逐段雙語版

開始前就要求雙語對照，讓分段時建立配對標記及 `bilingual.json`。合併後開 `book_bilingual.html`，對照標題、段落、清單與表格。若原段與譯段錯位，回到該段檢查標記是否被改寫。

### 匯出多種閱讀版本

在書名暫存資料夾找 `output.md`、有浮動目錄的 `book.html`、DOCX、EPUB 和 PDF。可指定書名、作者、EPUB 封面與匯出別名，另存易讀檔名時會保留標準輸出，便於日後修正重建。

## 04. 實際應用情境

1. 取一章含檢索、嵌入向量與索引等反覆名詞的英文教材，先校訂詞彙表，完成後用雙語頁核對各段使用方式。
2. 把含公式的論文先交給 MinerU 轉 Markdown，檢查每個表格與插圖，再翻譯成繁中供筆記引用。
3. 將已完成的電子書另存 EPUB 供閱讀，保留暫存區。之後只改一個術語，先看哪些段落被排入重翻再處理。

## 05. 安裝與使用方式

1. Windows 原生執行會停止，請在 WSL 內啟動代理工具。依[需求說明](https://github.com/deusyu/translate-book/blob/edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b/README.md)確認 `python3 --version`、`ebook-convert --version` 和 `pandoc --version` 都能在同一環境執行。
2. 在能使用 npx 的環境依文件執行 `npx skills add deusyu/translate-book`，選擇能從技能啟動子代理的工具。若只需要試流程，先準備一份短篇副本。
3. 可直接要求「將 sample.epub 翻成 zh-TW，使用台灣常用詞，保留 API 名稱，另建逐段雙語頁」。第一次先查看術語與轉檔結果。
4. 開啟 `sample_temp/`，比對原文章節數、譯文最後一段及註腳，另抽查 PDF、EPUB 各一頁。若 PDF 建置逾時，先查 Calibre 版本與文件的故障排除段落。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| PDFMathTranslate|以閱讀單篇論文和對照原版面為主|全書術語追蹤需另行安排 |
| 自行逐章翻譯 Markdown|只需要少數指定章節|需自己保管詞彙表、段落進度與合併順序 |
| 閱讀器即時翻譯|只想理解眼前幾句|無法直接得到整套可編輯譯稿 |

## 07. 綜合評價

**適合有長篇閱讀計畫時試一章。** 先看繁中術語、雙語對齊和續跑是否可靠，再估算整本書的模型額度。若只需要看懂幾頁，Windows 下準備 WSL 與多套轉檔工具的成本偏高。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 25 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **81** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/deusyu/translate-book/blob/edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b/README.md) · [專案快照 edf30bf](https://github.com/deusyu/translate-book/tree/edf30bf749a18412e1ad7c6d0c860a0eb3d17e9b) · [回收藏首頁](../README.md)
