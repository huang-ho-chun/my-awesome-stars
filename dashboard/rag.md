# RAG 與知識管理｜26 個專案

[回收藏首頁](../README.md) · [學習資源](learning.md) · [AI Agent 與大模型](ai.md) · [設計與可視化](design.md)

2026-12-20 核對 26 個專案版本。25 篇工具筆記整理 251 項功能，另有一份資源合集含 18 份說明。MarkItDown 與試讀版本一致，沿用原筆記。分數按個人用途與文件估計，P1 代表優先試用，尚未安裝或實測。

## 第二大腦的第一輪試驗

若常常記得內容卻忘了檔名，先試 [AutoRAG Lite](../research-notes/Marker-Inc-Korea--AutoRAG.md)。若已經能找到文件，最花時間的是整理同一概念的多篇筆記，先試 [Karpathy LLM Wiki](../research-notes/GD4AI--obsidian-llm-wiki.md)。兩者可以用同一批材料分開測，先確認各自省下多少時間。

| 手上的工作 | 先看 | 如何比較 |
|---|---|---|
| 把文件變成可查的原文 | [MarkItDown](../research-notes/microsoft--markitdown.md)、[Umi-OCR](../research-notes/hiroi-sora--Umi-OCR.md)、[MinerU](../research-notes/opendatalab--MinerU.md) | 分別拿 Word、繁中截圖、雙欄掃描 PDF。核對標題、數字、欄位順序和最後一段。 |
| 保留可引用的原頁 | [LiteParse](../research-notes/run-llama--liteparse.md)、[OpenDataLoader PDF](../research-notes/opendataloader-project--opendataloader-pdf.md) | 選一張跨頁表格，查特定數字，確認能否帶回正確頁碼、欄名和單位。 |
| 本機找舊資料 | [AutoRAG Lite](../research-notes/Marker-Inc-Korea--AutoRAG.md)、[LEANN](../research-notes/StarTrail-org--LEANN.md) | 用同一組中文改寫與英文縮寫找原文，與目前的檔案搜尋比前五筆命中率、索引大小和更新時間。 |
| 在筆記庫累積概念 | [Karpathy LLM Wiki](../research-notes/GD4AI--obsidian-llm-wiki.md)、[Hyper-Extract](../research-notes/yifanfeng97--Hyper-Extract.md) | 加入一組中英別名和兩個同名工具，檢查應合併和應分開的頁面。比對來源檔案是否被改動。 |
| 先在獨立目錄整理文件 | [LLM Wiki 桌面版](../research-notes/nashsu--llm_wiki.md)、[OpenKB](../research-notes/VectifyAI--OpenKB.md) | 加入兩份結論相反的測試紀錄，詢問各自的硬體前提。增加第三份更正後，查舊結論能否回溯。 |
| 記住為什麼做了決定 | [Hindsight](../research-notes/vectorize-io--hindsight.md)、[Supermemory](../research-notes/supermemoryai--supermemory.md) | 先寫一個暫定方案，再補取消理由。確認能說出目前決定，也找得到原來的取捨。 |

## 十題共用驗收表

選五篇可公開的筆記副本、一份 PDF 和一份有時間碼的逐字稿。測試前先寫好預期答案和原始位置。若採用本機搜尋搭配雲端推理，先確認解析、向量、重排與問答各自在何處執行，只挑必要且不敏感的片段送出。這次沒有讀取個人筆記。

| 題型 | 要問什麼 | 合格依據 |
|---|---|---|
| 01 精確字詞 | 哪份文件提到指定型號？ | 找到正確型號，保留連字號與版本尾碼。 |
| 02 改寫 | 用不同措辭詢問同一項限制。 | 原文出現在前五筆，且可直接開啟。 |
| 03 別名 | 分別用中文全名和英文縮寫詢問。 | 兩次都能找到同一個概念。 |
| 04 同名 | 哪個同名工具可離線使用？ | 能分辨作者與專案網址。 |
| 05 跨頁 | 指定數值的量測單位是什麼？ | 回到原表格，頁碼、欄名及單位都對。 |
| 06 時間 | 影片哪裡提到這項做法？ | 時間碼可回到正確句子。 |
| 07 例外 | 哪些情況不能沿用這項建議？ | 找回限制條件，保留適用範圍。 |
| 08 衝突 | 兩份報告為何得出不同結論？ | 兩邊各有出處，沒有證據的原因標成未知。 |
| 09 更新 | 新版更正後目前應採用哪個數字？ | 新值有出處，舊值不再當成現況。 |
| 10 缺資料 | 問一項文件從未提過的費用。 | 說明缺資料，沒有捏造金額或引用。 |

前九題各記錄第一筆正確結果的名次、打開來源花的時間與回答是否相符。第十題單獨記錄是否誤答。若找到原文卻答錯，優先檢查回答引用的片段。若原文根本沒被索引，先回頭檢查解析。

## 依收藏順序查找

### RAG 引擎

| 專案 | 使用方向 | 內容 | 優先度 |
|---|---|---|---|
| [DeepSearcher](../research-notes/zilliztech--deep-searcher.md) | 從個人文件與指定網頁整理跨來源報告 | [8 項功能](../research-notes/zilliztech--deep-searcher.md#03-功能詳細介紹) | P3 · 74 |
| [RAGFlow](../research-notes/infiniflow--ragflow.md) | 檢查文件切段、追溯回答來源並整理知識庫 | [10 項功能](../research-notes/infiniflow--ragflow.md#03-功能詳細介紹) | P2 · 88 |
| [LEANN](../research-notes/StarTrail-org--LEANN.md) | 替本機筆記建立節省空間的語意索引 | [13 項功能](../research-notes/StarTrail-org--LEANN.md#03-功能詳細介紹) | P1 · 92 |
| [Supermemory](../research-notes/supermemoryai--supermemory.md) | 讓不同對話共用偏好並同時查回相關文件 | [11 項功能](../research-notes/supermemoryai--supermemory.md#03-功能詳細介紹) | P2 · 87 |

### 知識庫管理

| 專案 | 使用方向 | 內容 | 優先度 |
|---|---|---|---|
| [Hindsight](../research-notes/vectorize-io--hindsight.md) | 保存決策經過並從累積證據更新專案摘要 | [12 項功能](../research-notes/vectorize-io--hindsight.md#03-功能詳細介紹) | P2 · 89 |
| [史記知識庫](../research-notes/baojie--shiji-kb.md) | 從古文段落追查人物別名、事件時間線與跨篇關係 | [12 項功能](../research-notes/baojie--shiji-kb.md#03-功能詳細介紹) | P2 · 82 |
| [LLM Wiki 桌面版](../research-notes/nashsu--llm_wiki.md) | 把文件、網頁與圖表整理成獨立的研究資料夾 | [10 項功能](../research-notes/nashsu--llm_wiki.md#03-功能詳細介紹) | P2 · 86 |
| [Karpathy LLM Wiki](../research-notes/GD4AI--obsidian-llm-wiki.md) | 直接在 Obsidian 內建立可回查的概念頁 | [10 項功能](../research-notes/GD4AI--obsidian-llm-wiki.md#03-功能詳細介紹) | P1 · 95 |
| [Understand Anything](../research-notes/Egonex-AI--Understand-Anything.md) | 從已有索引的 Wiki 找到跨主題關聯 | [5 項功能](../research-notes/Egonex-AI--Understand-Anything.md#03-功能詳細介紹) | P3 · 73 |
| [Knowledge Catalog](../research-notes/GoogleCloudPlatform--knowledge-catalog.md) | 18 份資料目錄工具、範例與導讀 | 18 份說明 | 依需求查閱 |
| [Hyper-Extract](../research-notes/yifanfeng97--Hyper-Extract.md) | 把文件中的人物、事件和關係轉成 Obsidian 筆記 | [7 項功能](../research-notes/yifanfeng97--Hyper-Extract.md#03-功能詳細介紹) | P2 · 83 |
| [OpenKB](../research-notes/VectifyAI--OpenKB.md) | 將長文件編成可回查的 Markdown Wiki，再做成操作指南 | [12 項功能](../research-notes/VectifyAI--OpenKB.md#03-功能詳細介紹) | P2 · 89 |

### 文檔處理

| 專案 | 使用方向 | 內容 | 優先度 |
|---|---|---|---|
| [Rainman Translate Book](../research-notes/deusyu--translate-book.md) | 分段翻譯整本電子書，維持繁中術語並保留雙語對照 | [9 項功能](../research-notes/deusyu--translate-book.md#03-功能詳細介紹) | P2 · 81 |
| [MinerU](../research-notes/opendatalab--MinerU.md) | 把掃描檔、論文和簡報轉成可搜尋且能回查原頁的資料 | [13 項功能](../research-notes/opendatalab--MinerU.md#03-功能詳細介紹) | P1 · 94 |
| [Unlimited OCR 2](../research-notes/baidu--Unlimited-OCR.md) | 一次辨識多頁文件並保留頁面順序 | [8 項功能](../research-notes/baidu--Unlimited-OCR.md#03-功能詳細介紹) | P4 · 66 |
| [Umi-OCR](../research-notes/hiroi-sora--Umi-OCR.md) | 離線擷取繁中文字並把掃描檔轉成可搜尋 PDF | [9 項功能](../research-notes/hiroi-sora--Umi-OCR.md#03-功能詳細介紹) | P1 · 93 |
| [PDFMathTranslate](../research-notes/PDFMathTranslate--PDFMathTranslate.md) | 把技術論文翻成保留公式與版面的雙語 PDF | [9 項功能](../research-notes/PDFMathTranslate--PDFMathTranslate.md#03-功能詳細介紹) | P2 · 87 |
| [LiteParse](../research-notes/run-llama--liteparse.md) | 先挑頁測試，再把整批 PDF 和簡報轉成可查詢筆記 | [10 項功能](../research-notes/run-llama--liteparse.md#03-功能詳細介紹) | P1 · 90 |
| [pdf-inspector](../research-notes/firecrawl--pdf-inspector.md) | 辨別文字、掃描與混合 PDF，只將必要頁面送去辨識 | [8 項功能](../research-notes/firecrawl--pdf-inspector.md#03-功能詳細介紹) | P2 · 82 |
| [OpenDataLoader PDF](../research-notes/opendataloader-project--opendataloader-pdf.md) | 把報告轉成可分章檢索、能回到原頁引用的文件 | [9 項功能](../research-notes/opendataloader-project--opendataloader-pdf.md#03-功能詳細介紹) | P1 · 91 |
| [KillerPDF](../research-notes/SteveTheKiller--KillerPDF.md) | 在 Windows 本機校正掃描件、比較版本與編輯 PDF | [12 項功能](../research-notes/SteveTheKiller--KillerPDF.md#03-功能詳細介紹) | P1 · 91 |
| [KY Markdown Rebuilder](../research-notes/KyrieCheungYep--ky-markdown-rebuilder.md) | 逐頁對照原圖，把圖文講義重建成可核對的 Markdown | [8 項功能](../research-notes/KyrieCheungYep--ky-markdown-rebuilder.md#03-功能詳細介紹) | P2 · 85 |
| [MarkItDown](../research-notes/microsoft--markitdown.md) | 把 Word、簡報與 PDF 轉成可搜尋的 Markdown 筆記 | [26 項功能](../research-notes/microsoft--markitdown.md#03-功能詳細介紹) | P1 · 92 |

### 其他 RAG 相關

| 專案 | 使用方向 | 內容 | 優先度 |
|---|---|---|---|
| [AutoRAG Lite](../research-notes/Marker-Inc-Korea--AutoRAG.md) | 在既有資料夾搜尋原文、表格和影音片段 | [8 項功能](../research-notes/Marker-Inc-Korea--AutoRAG.md#03-功能詳細介紹) | P1 · 94 |
| [Anything → NotebookLM](../research-notes/joeseesun--qiaomu-anything-to-notebooklm.md) | 把多種公開教材整理成可聽、可問、可複習的內容 | [6 項功能](../research-notes/joeseesun--qiaomu-anything-to-notebooklm.md#03-功能詳細介紹) | P3 · 71 |
| [turbovec](../research-notes/RyanCodrai--turbovec.md) | 降低大量語意搜尋向量的記憶體需求 | [6 項功能](../research-notes/RyanCodrai--turbovec.md#03-功能詳細介紹) | P5 · 55 |
