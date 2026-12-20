---
title: "Unlimited OCR 2"
repository: baidu/Unlimited-OCR
category: RAG & 知識管理
tags: [跨頁文字辨識, 文檔處理]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925
tested: false
confidence: 中
feature_count: 8
score: 66
priority: P4
---

# Unlimited OCR 2｜一次辨識多頁文件並保留頁面順序

**66 / 100 · P4 · ★★**　[官方專案](https://github.com/baidu/Unlimited-OCR) · [分類導覽](../dashboard/rag.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [選擇展示與服務](#選擇展示與服務)
- [單頁切塊辨識](#單頁切塊辨識)
- [整份文件依序辨識](#整份文件依序辨識)
- [將 PDF 轉成頁圖](#將-pdf-轉成頁圖)
- [控制串流與輸出長度](#控制串流與輸出長度)
- [調整長文件分窗](#調整長文件分窗)
- [降低大量請求的記憶體用量](#降低大量請求的記憶體用量)
- [保留原始結果再轉成筆記](#保留原始結果再轉成筆記)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/baidu/Unlimited-OCR/blob/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/README.md) · [發行頁](https://github.com/baidu/Unlimited-OCR/releases) |
| 類型 | 跨頁文字辨識 |
| 平台 | [線上展示](https://huggingface.co/spaces/baidu/Unlimited-OCR-2)，本機以 Python 與 CUDA 為主 |
| 費用 | 展示配額未確認，雲端與自行運算另計 |
| 中文 | 未見台灣繁中獨立評測 |
| 離線 | 備妥權重與環境後可本機推論 |
| 硬體 | 官方測試用 NVIDIA A800 80 GB，最低需求未列 |
| 維護 | 2026-12-16，可查[變更紀錄](https://github.com/baidu/Unlimited-OCR/commits/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/) |

## 02. 專案介紹

把整本掃描手冊拆成單張圖片做文字辨識，常會在換頁處丟掉前半句，或讓同一張表格看起來像兩張不同的表。Unlimited OCR 2 可把排好順序的一串頁圖放進同一次請求，讓辨識時能參考前面的內容，輸出也有頁面標記可對照。

最值得比較的是跨頁段落、表格接續和小字辨識能否同時達標。它提供模型與服務部署範例，輸出還要自己整理才能放進筆記或全文索引。若平常只處理幾張繁中截圖，部署環境的成本很可能比校對節省的時間更高。

## 03. 功能詳細介紹

### 選擇展示與服務

先用[第二版示範](https://huggingface.co/spaces/baidu/Unlimited-OCR-2)測非私密頁圖，需要服務化可查[百度雲端入口](https://console.bce.baidu.com/textmind/application/textParser)。初版與第二版有不同權重及示範頁，比較結果時一併記錄版本。

### 單頁切塊辨識

用 Transformers 的 `infer` 傳入單張圖片，預設動態切塊的 gundam 模式適合拿小字密集頁做基準。指定 `output_path` 並開啟 `save_results`，留存辨識結果與對應原圖，方便逐欄找出漏字。

### 整份文件依序辨識

把各頁依頁碼排序後交給 `infer_multi`，預設 base 模式每頁使用一張全頁視圖。回傳文字和 token 數，每頁應有一個 `<PAGE>`。先核對標記數和頁首關鍵字，再抽查頁尾與下一頁開頭有無重複。

### 將 PDF 轉成頁圖

[官方服務範例](https://github.com/baidu/Unlimited-OCR/blob/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/README.md)用 PyMuPDF 將 PDF 逐頁輸出為 300 dpi PNG，再按順序送進同一請求。保留補零頁碼，防止第十頁排到第二頁之前。原始 PDF 另存，供日後回查圖表和版面。

### 控制串流與輸出長度

SGLang 提供相容 OpenAI 的 `/v1/chat/completions` 介面。可用 `crop_mode` 切換分塊與全頁，開啟串流並保留特殊標記。全書 `max_tokens` 和每頁 `max_page_tokens` 都要檢查，以免尾頁截斷。

### 調整長文件分窗

依文件中的拼法，`SGLANG_UOCR_EANABLE_DOC_LIMIT` 設 1 啟用分窗，base 與 gundam 可各指定頁數。縮小視窗可降低記憶體尖峰，但跨邊界內容可能接錯，建議先比較第十、十一頁附近的連續段落。

### 降低大量請求的記憶體用量

先降低同時請求數，再按部署說明調小 `--max-prefill-tokens` 並同步最大圖形批次設定。範例也提供共享記憶體和注意力暫存上限。這些參數用於伺服器調校，無法直接推算家用顯卡能跑的頁數。

### 保留原始結果再轉成筆記

官方評測以 `infer.py` 批次送出指定資料集，保存原始輸出後才轉 Markdown。自有文件可先參照[合併規則](https://github.com/baidu/Unlimited-OCR/blob/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/utils/README.md)核對跨頁處理，另建頁碼索引，避免把評測指令直接當成任意 PDF 的匯入器。

## 04. 實際應用情境

1. 挑一段跨頁繁中訪談逐頁與整批各辨識一次，逐字比對姓名、標點和換頁處，判斷整批是否確實少漏句。
2. 拿連續兩頁的規格表檢查第二頁數字是否對到正確欄名，將辨識結果連回原檔頁碼。
3. 用一份公開長手冊比較不同分窗大小，統計漏頁、重複段落和總處理時間，判斷租用設備的效益。

## 05. 安裝與使用方式

1. Windows 使用者先以公開樣本試線上展示，確認當前介面可接受的格式及頁數，勿先假設能直接上傳整本書。
2. 有合適 GPU 時，按[模型說明](https://huggingface.co/baidu/Unlimited-OCR-2)及[固定版環境](https://github.com/baidu/Unlimited-OCR/blob/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/README.md)建立 Python 3.10 環境。範例使用 torch 2.13.0、Transformers 4.52.1，載入時允許模型自訂程式。
3. 先用一張圖測 `infer`，再將相鄰三頁依序交給 `infer_multi`，驗收頁數、最後一句和兩個接縫。
4. 只有需要長期服務才評估專案指定的 SGLang wheel、PyMuPDF 和 fastokens。官方命令採 Linux 風格，Windows 原生支援未確認。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Umi-OCR|Windows 本機做截圖、批次圖片或可搜尋 PDF|跨頁內容需自行核對 |
| MinerU|需要區塊、圖表、定位與搜尋|仍需選擇解析層級與運算環境 |
| 人工逐頁校對|少數頁面但不能漏字|整本文件所需時間較長 |

## 07. 綜合評價

**先保留為長文件對照工具。** 最有價值的測試是同一份文件的跨頁錯誤是否明顯減少。若目前只有一般 Windows 電腦，建議先用較輕量的 OCR 建立基準，再決定是否值得準備 GPU 服務。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 20 | 30 |
| 功能實用 | 16 | 20 |
| 工作流程整合 | 10 | 15 |
| 操作便利 | 4 | 10 |
| 使用成本 | 4 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **66** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/baidu/Unlimited-OCR/blob/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925/README.md) · [專案快照 8dd699a](https://github.com/baidu/Unlimited-OCR/tree/8dd699a59e36ed1eba6c28ba7d6f17e73fb0f925) · [回收藏首頁](../README.md)
