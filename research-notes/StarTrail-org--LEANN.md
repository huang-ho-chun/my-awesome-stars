---
title: "LEANN"
repository: StarTrail-org/LEANN
category: RAG & 知識管理
tags: [本機搜尋, RAG 引擎]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: ccc3510bfab26de274c1d7b36f550ba78b29d1d2
tested: false
confidence: 中
feature_count: 13
score: 92
priority: P1
---

# LEANN｜替本機筆記建立節省空間的語意索引

**92 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/StarTrail-org/LEANN) · [分類導覽](../dashboard/rag.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 13 項功能索引</summary>

- [建立獨立文件索引](#建立獨立文件索引)
- [用概念找回原文](#用概念找回原文)
- [精確搜尋與條件過濾](#精確搜尋與條件過濾)
- [單次提問與連續問答](#單次提問與連續問答)
- [分開設定模型與裝置](#分開設定模型與裝置)
- [調整切段與檢索成本](#調整切段與檢索成本)
- [平衡儲存空間與速度](#平衡儲存空間與速度)
- [核對檔案變更](#核對檔案變更)
- [管理與重建索引](#管理與重建索引)
- [讀取掃描件與圖文 PDF](#讀取掃描件與圖文-pdf)
- [查詢對話匯出檔](#查詢對話匯出檔)
- [查閱信件與瀏覽紀錄](#查閱信件與瀏覽紀錄)
- [連接外部資料與助手](#連接外部資料與助手)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/StarTrail-org/LEANN/blob/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/README.md) · [發行頁](https://github.com/StarTrail-org/LEANN/releases) |
| 類型 | 本機搜尋 |
| 平台 | Windows、WSL、Linux、macOS，個別資料來源另有限制 |
| 費用 | 可本機執行，雲端模型另計 |
| 中文 | 說明以英文為主，繁中搜尋效果視模型 |
| 離線 | 先備妥本機模型可離線，遠端來源例外 |
| 硬體 | 可選 CPU 或 GPU，視覺模型另需資源 |
| 維護 | 2026-12-17，可查[變更紀錄](https://github.com/StarTrail-org/LEANN/commits/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/) |

## 02. 專案介紹

有時記得曾看過「能查整份 PDF 裡的圖」，卻想不起專案名稱，也不知道當初用的是「視覺搜尋」還是「多模態檢索」。LEANN 可以把選定的筆記建立成語意索引，先找出可能相關的段落，再視需要交給模型回答。只想找原文時，搜尋和問答可以分開做。

它用查詢時重新計算部分向量的方式減少常駐索引空間，代價是查詢時仍需運算。對數千篇本機筆記而言，實測應一起看索引大小、首次等待時間、搜尋準確度和後續重建時間。官方展示的節省比例來自特定測試，不能直接套用在繁中收藏或整個資料夾上。

## 03. 功能詳細介紹

### 建立獨立文件索引

用 `leann build stars --docs ./samples` 指定資料夾，也能列出多份檔案。命令列支援 PDF、TXT、MD、DOCX、PPTX 及部分程式檔，預設在專案下的 `.leann/indexes/` 管理。可把工作與個人筆記分開建立，先看索引是否落入同步目錄。

### 用概念找回原文

執行 `leann search stars "圖表很多的文件如何查詢" --top-k 5` 先看前五筆。固定題目後再調整 complexity，比較命中率和等待時間。若英文範例表現好、繁中卻很差，優先測試適合中文的向量模型。

### 精確搜尋與條件過濾

已知錯誤訊息、專案名或固定片語時，Python 查詢可加 `use_grep=True` 走[精確比對](https://github.com/StarTrail-org/LEANN/blob/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/docs/grep_search.md)。建索引時若另有寫入日期、類型等欄位，亦能依中繼資料縮小範圍。一般 Markdown 標頭是否自動轉欄位須另驗證。

### 單次提問與連續問答

執行 `leann ask stars --interactive` 可追問多題，或直接在索引名稱後放一個問題。CLI 文件預設用 Ollama 的 qwen3:8b，部分應用範例卻預設 OpenAI。應明確指定模型，送往遠端時要計入問題和命中片段。

### 分開設定模型與裝置

文件範例可指定 sentence-transformers、Ollama、MLX 或外部向量服務，回答端另選 Ollama、Hugging Face、OpenAI 或 Anthropic。可分別用 LEANN_EMBEDDING_DEVICE 與 LEANN_LLM_DEVICE 設備選項調整負載，實際適用後端見[設定指南](https://github.com/StarTrail-org/LEANN/blob/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/docs/configuration-guide.md)。

### 調整切段與檢索成本

文件範例可設 `--chunk-size`、`--chunk-overlap`、`--max-items` 和檔案類型。問答常漏掉下一段的限制時，先增加少量重疊。支援的程式檔另有依語法結構分段選項，單純索引文字筆記無須啟用。

### 平衡儲存空間與速度

建置可選 HNSW 或 DiskANN，並調整執行緒、圖的連接數與建置複雜度。預設採緊湊保存及重算。若想測不重算版，另建新索引並一起使用 `--no-compact --no-recompute`，搜尋設定要與建置一致。

### 核對檔案變更

執行 `leann watch stars` 會與前次建置或檢查點比對，列出新增、修改、移除的檔案及片段識別碼，隨後儲存新檢查點。請保留這份差異再檢查搜尋結果。第二次沒有差異只代表檔案沒再變動。

### 管理與重建索引

`leann list` 能查看不同專案的完整、異常或應用程式索引。需要重新產生時用 build 搭配 `--force`，先確認名稱與輸入範圍。清除測試索引可用 remove，遇到跨專案同名項目先核對位置。

### 讀取掃描件與圖文 PDF

文件範例支援自動判斷掃描件，也可指定 `--use-ocr` 或基本辨識層級。若答案藏在圖形或版面中，可改用 `apps.colqwen_rag` 的 build、search 和 ask 以視覺模型查 PDF，額外相依請看 README 的 ColQwen 段落。

### 查詢對話匯出檔

ChatGPT 範例接受 HTML、ZIP 或目錄，Claude 範例接受 JSON、ZIP 或目錄。用 `--export-path` 指定測試資料，可依訊息拆分。先確認前後文是否被切開，也要避免把助手的建議誤認成自己已採納的決定。

### 查閱信件與瀏覽紀錄

Apple Mail 範例限定 macOS，可指定信箱路徑或納入電子報 HTML。Chrome 範例可指定使用者設定檔與數量上限。另有 WeChat 與 iMessage 範例，使用前要確認平台及資料來源，避免把所有私人對話一起索引。

### 連接外部資料與助手

官方示範用 MCP 讀取 Slack 訊息與 Twitter 書籤，也可將本機索引提供給助手查詢。兩個方向的資料流不同，前者從平台讀取，後者把命中內容傳給助手。官方 Claude Code 範例另要求全域可用的 leann 命令。

## 04. 實際應用情境

1. 從五十篇研究筆記中挑十個已有答案的問題，記錄繁中搜尋前五筆是否包含正確專案。
2. 將一篇試驗筆記換掉某個功能名稱，先執行 watch，再搜尋新舊用詞驗證索引更新。
3. 選一份帶圖 PDF，比較一般文字、OCR 與視覺檢索能否找到同一張圖。

## 05. 安裝與使用方式

1. 先依 [uv 官方安裝指南](https://docs.astral.sh/uv/getting-started/installation/)準備環境。在空白測試目錄依序執行 `uv venv` 與 `uv pip install leann`。若需要官方應用範例，另下載專案。
2. Windows 可用 `.\.venv\Scripts\leann.exe --help` 確認可用。若沒有相容套件，原生建置另需 Visual Studio 2022 C++ 工具及 vcpkg 等環境，可評估已有的 WSL。疑難見 [FAQ](https://github.com/StarTrail-org/LEANN/blob/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/docs/faq.md)。
3. 確認模型取得方式後，把少量公開筆記複製到 samples。用上述執行檔搭配 `build stars --docs ./samples`，再執行 `search stars "離線文件搜尋"`。
4. 先核對搜尋命中，再配置回答模型並試 ask。記下索引資料夾大小和查詢耗時，修改一筆後重驗。不要將尚未驗證的索引視為原文備份。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Obsidian 全文搜尋|已記得標題或精確字詞|同義詞與跨語言描述要自行嘗試 |
| RAGFlow|想從網頁檢查文件切段和引用|服務與記憶體需求較高 |

## 07. 綜合評價

**優先試本機語意搜尋。** 先只用 search 找原始筆記，等繁中命中品質穩定再接問答。若重算讓每次查詢過慢，節省的空間就不足以抵銷等待時間。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 30 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **92** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/StarTrail-org/LEANN/blob/ccc3510bfab26de274c1d7b36f550ba78b29d1d2/README.md) · [專案快照 ccc3510](https://github.com/StarTrail-org/LEANN/tree/ccc3510bfab26de274c1d7b36f550ba78b29d1d2) · [回收藏首頁](../README.md)
