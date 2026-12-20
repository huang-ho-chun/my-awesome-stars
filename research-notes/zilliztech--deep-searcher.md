---
title: "DeepSearcher"
repository: zilliztech/deep-searcher
category: RAG & 知識管理
tags: [文件研究, RAG 引擎]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: ddc36db317836bd42302b36f03166bec5324708d
tested: false
confidence: 中
feature_count: 8
score: 74
priority: P3
---

# DeepSearcher｜從個人文件與指定網頁整理跨來源報告

**74 / 100 · P3 · ★★★**　[官方專案](https://github.com/zilliztech/deep-searcher) · [分類導覽](../dashboard/rag.md)

上手門檻 **中高** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [一次載入多份資料](#一次載入多份資料)
- [分開管理研究主題](#分開管理研究主題)
- [擷取指定網頁](#擷取指定網頁)
- [選擇文字向量模型](#選擇文字向量模型)
- [決定索引保存位置](#決定索引保存位置)
- [切換回答模型](#切換回答模型)
- [跨文件查詢和撰寫報告](#跨文件查詢和撰寫報告)
- [在瀏覽器測試查詢服務](#在瀏覽器測試查詢服務)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/zilliztech/deep-searcher/blob/ddc36db317836bd42302b36f03166bec5324708d/README.md) · [發行頁](https://github.com/zilliztech/deep-searcher/releases) |
| 類型 | 文件研究 |
| 平台 | Python 3.10 建議版，Windows 原生資料庫相容性待驗 |
| 費用 | 可下載，外部模型、向量服務與網頁擷取依方案計價 |
| 中文 | 英文文件，繁中回答視模型 |
| 離線 | 可選本機模型和索引，抓網站仍需連線 |
| 硬體 | 未列最低規格，取決於選用模型 |
| 維護 | 2026-09-22，可查[變更紀錄](https://github.com/zilliztech/deep-searcher/commits/ddc36db317836bd42302b36f03166bec5324708d/) |

## 02. 專案介紹

手上已有數十篇工具研究筆記，想知道哪些專案能在本機使用，卻不想逐篇翻找。DeepSearcher 可以先載入 PDF、文字與 Markdown，讓你針對這批資料提問或要求寫一份比較報告。遇到筆記缺漏，也能指定要補讀的公開網址。

選用前要分清楚文件在哪裡、誰負責把段落轉成向量、哪個模型讀取搜尋到的內容。官方快速範例把向量化和回答都交給外部服務，資料庫即使放在電腦裡，原文仍可能在建立索引時離開本機。若日後要整理個人筆記，應先拿公開文件測試全程再決定哪些資料適合匯入。

## 03. 功能詳細介紹

### 一次載入多份資料

以 `deepsearcher load report.pdf notes.md` 同時載入兩份文件，或透過 Python 介面指定目錄。一般文字、Markdown 與 PDF 有直接示例。掃描文件應先檢查文字能否擷取，README 將 Unstructured 載入器標為開發中。

### 分開管理研究主題

載入時加 `--collection_name tools --collection_desc "工具研究"`，讓不同主題有獨立名稱和說明。拿兩個名稱相近但內容相反的範例測試引用範圍。集合有助整理，不能直接當成使用者權限隔離。

### 擷取指定網頁

提供網址給 load，官方範例需要 FireCrawl 金鑰。另列 Jina Reader 與需先執行 `crawl4ai-setup` 的 Crawl4AI。網址若含個人識別參數，交給遠端服務前先換成公開版本。文件仍將爬取列為持續開發項目。

### 選擇文字向量模型

可選 FastEmbed 或 OpenAI、VoyageAI、Bedrock 等服務。建立索引時會處理文件片段，查詢時也要處理問題。若只希望把少量命中內容交給雲端，應先選本機向量化，再查詢外部回答服務的輸入內容。

### 決定索引保存位置

Milvus 的 URI 指向 `./milvus.db` 時走 Milvus Lite，檔案依目前工作目錄存放。資料增加後可改自架 Milvus 或託管 Zilliz Cloud。支援清單另列 Qdrant，設定段卻只列 Milvus，建議先確認版本。FAISS 列在未來計畫。

### 切換回答模型

可依環境使用 Ollama、DeepSeek、OpenAI 或 Gemini 等。要離線使用需先備妥模型與必要快取。若出現模型輸出格式無法解析，官方建議換較能遵循輸出要求的推理模型，先用同一題重試以排除文件問題。

### 跨文件查詢和撰寫報告

用 `deepsearcher query "比較兩份文件中的離線條件，逐項列檔名與依據，未提到就留空"`。先核對已知答案，再看能否分清「有本機版」與「必須上網產生回答」。要求來源仍需人工比對，文件未保證逐句附頁碼。

### 在瀏覽器測試查詢服務

官方說明提及的根目錄 config.yaml 在本次固定版本回傳 404，設定檔位置仍待確認。若使用完整專案，文件列出的服務啟動方式為執行 `python main.py` 啟動 FastAPI，再開 `http://localhost:8000/docs` 選 Try it out 試參數。這是 API 測試入口，單純問一題可直接走命令列。

## 04. 實際應用情境

1. 把十篇 GitHub 工具筆記放入獨立集合，請它列出需要外部服務的項目和原文依據。
2. 將兩份公開 PDF 連同更新公告網址一起載入，找出文件描述與公告不同之處。
3. 用同一套公開材料測試本機和雲端回答，記錄答對題數、漏引來源及等候時間。

## 05. 安裝與使用方式

1. Windows 先確認 Python 版本和 [Milvus Lite 平台條件](https://milvus.io/docs/milvus_lite.md)。若本機無法使用 Lite，可改用相容環境中的 Milvus 服務。
2. 在測試資料夾執行 `py -3.10 -m venv .venv`，以 `.\.venv\Scripts\python.exe -m pip install deepsearcher` 安裝。使用 Ollama 時改裝 `"deepsearcher[ollama]"`。
3. 依 README 確認向量化、回答模型及資料庫各自的服務位置。使用預設範例先於本機環境設定 OPENAI_API_KEY，勿將金鑰寫進要分享的筆記。
4. 以 `.\.venv\Scripts\deepsearcher.exe load --help` 確認參數，再載入一份已知答案的公開文件。查詢文件內和文件外的問題各一題，確認不確定時能否清楚標示。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 既有筆記全文搜尋|已知工具名稱或精確用詞|跨文件歸納要自行整理 |
| RAGFlow|想在瀏覽器檢查切段與來源|要另外維護多個服務 |

## 07. 綜合評價

**有跨文件報告需求時再試。** 可分別選索引與回答模型很實用，但 Windows 環境與資料流有多處要核對。若主要目標是找到一篇原文，先沿用筆記搜尋。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 11 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 5 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **74** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/zilliztech/deep-searcher/blob/ddc36db317836bd42302b36f03166bec5324708d/README.md) · [專案快照 ddc36db](https://github.com/zilliztech/deep-searcher/tree/ddc36db317836bd42302b36f03166bec5324708d) · [回收藏首頁](../README.md)
