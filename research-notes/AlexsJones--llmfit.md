---
title: "llmfit"
repository: AlexsJones/llmfit
category: AI Agent & 大模型
tags: [本機模型評估, 其他 Agent 相關]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: d91c7d1ae953fe1a565a23642e1892a76db1fd8c
tested: false
confidence: 中
feature_count: 10
score: 91
priority: P1
---

# llmfit｜下載前先估算電腦能跑哪些本機模型

**91 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/AlexsJones/llmfit) · [分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 10 項功能索引</summary>

- [偵測硬體](#偵測硬體)
- [適配排行](#適配排行)
- [互動篩選](#互動篩選)
- [量化與使用情境](#量化與使用情境)
- [查驗估算依據](#查驗估算依據)
- [本機模型與下載](#本機模型與下載)
- [磁碟容量規劃](#磁碟容量規劃)
- [本機測速與社群結果](#本機測速與社群結果)
- [網頁與批次輸出](#網頁與批次輸出)
- [叢集與自訂目錄](#叢集與自訂目錄)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/AlexsJones/llmfit/blob/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/README.md) · [發行頁](https://github.com/AlexsJones/llmfit/releases) |
| 類型 | 本機模型評估 |
| 平台 | Windows x64、macOS Intel 與 Apple Silicon、Linux x86_64 與 ARM64 |
| 費用 | 本機估算不用付模型 API 費，下載與實跑另需空間及電力 |
| 中文 | 終端介面以英文為主，繁中模型能力須自己另測 |
| 離線 | 可用本機資料做初步估算，下載及社群排行需網路 |
| 硬體 | 讀取 CPU、RAM、GPU、顯示記憶體或統一記憶體，實測另需推論環境 |
| 維護 | 查核版本提交於 2026-12-18，可查[變更紀錄](https://github.com/AlexsJones/llmfit/commits/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/) |

## 02. 專案介紹

想用自己的電腦整理長篇繁中逐字稿，選模型時常遇到兩個問題。一是下載幾十 GB 後才發現顯示記憶體裝不下，二是短問題跑得動，放入整份講義後卻變得很慢。llmfit 先讀取硬體條件，把模型大小、量化方式、上下文長度和推論後端放在一起比較。

可以先用清單挑出兩三個候選，再透過單一模型的詳細資料查看估算前提。速度欄是推算值，排名也無法保證中文用語或摘要品質。最後仍要拿相同的一段材料，檢查首次回應時間、長文處理能力與答案是否保留原始數字。

## 03. 功能詳細介紹

### 偵測硬體

畫面上方列出處理器、系統記憶體與顯示裝置，涵蓋 CUDA、ROCm、OneAPI 及 Apple Silicon 等環境。多顯示卡電腦先核對有沒有漏掉裝置，偵測異常可用 `llmfit doctor` 整理報告。

### 適配排行

`llmfit fit` 依記憶體、速度、品質和上下文評估。`--show-incompatible` 可顯示與目前後端不相容的項目。若某個模型沒有出現，先查這一欄，避免誤以為只是容量不足。

### 互動篩選

直接啟動 `llmfit`，按斜線輸入家族名稱或量化格式，用方向鍵選取、Esc 清除搜尋、h 查看快捷鍵。想比較同一模型不同尺寸時，先縮小範圍再看各欄位的變化。

### 量化與使用情境

支援 GGUF、AWQ、GPTQ、EXL2 等格式，也會處理多 GPU、MoE 和動態量化選擇。即使兩個檔案都能放進記憶體，實際可用的後端與長文餘裕仍可能不同。

### 查驗估算依據

`llmfit info "<模型名稱>"` 列出適配分析、估算依據與建議驗證指令。速度估算參考記憶體頻寬、執行取樣和社群數據。可從[估算說明](https://github.com/AlexsJones/llmfit/blob/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/docs/how-it-works.md)回查假設。

### 本機模型與下載

文件列出 Ollama、llama.cpp、MLX、Docker Model Runner 和 LM Studio 等執行環境。依[終端操作指南](https://github.com/AlexsJones/llmfit/blob/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/docs/tui.md)查看下載與模擬選項，實際支援依平台與後端而異。

### 磁碟容量規劃

`llmfit storage --keep 3 --selection largest --json` 示範估算保留三個大型可用模型所需的容量。規劃時把下載暫存、作業系統保留空間和可用餘裕一起算進去。

### 本機測速與社群結果

互動介面按 I 開實測、b 看社群結果。`llmfit bench` 使用已運行的供應端量測生成速度，Ollama 另有提示處理數據。`--share` 會分享結果，僅想本機測試時不需加上。

### 網頁與批次輸出

`llmfit recommend --json` 可保留硬體與推薦清單，`llmfit serve` 提供網頁與 API。`/api/v1/system` 和 `/api/v1/models` 適合讓內部面板分別讀取設備和模型資訊。

### 叢集與自訂目錄

`cluster init` 可接 Kubernetes 或 Ray，再以 `cluster plan` 規劃模型。若想評估目錄外的版本，可依[自訂模型說明](https://github.com/AlexsJones/llmfit/blob/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/docs/custom-models.md)新增項目，單台電腦通常不用碰叢集。

## 04. 實際應用情境

1. 輸入同一個模型家族，比較小尺寸與量化版能保留多少上下文。
2. 規劃磁碟升級前，列出最常使用的模型，另加下載暫存空間。
3. 把繁中逐字稿交給兩個候選模型，對照推算速度、實際等待和錯字數。

## 05. 安裝與使用方式

1. Windows 先確認為 x64，可用 `winget install --exact --id AlexsJones.llmfit` 或從發行頁取得執行檔。
2. 重新開啟終端機，先執行 `llmfit doctor` 比對裝置，再用 `llmfit recommend` 取得候選。
3. 對同一候選查看 info。若已安裝相容後端與模型，再用 bench 比較，僅做估算不用先下載整套權重。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 手算模型與記憶體大小|只想排除明顯裝不下的模型|容易低估上下文與推論時的額外用量 |
| 既有推論工具直接試跑|手上已有模型檔|能看真實速度，但要逐個下載 |

## 07. 綜合評價

**想嘗試本機模型時值得優先用。** 先用它排除硬體或後端不合的選項，再拿同一份短文和長文各驗一次。若一直使用雲端服務，這份硬體排行的幫助很小。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 10 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **91** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-19 · [官方說明](https://github.com/AlexsJones/llmfit/blob/d91c7d1ae953fe1a565a23642e1892a76db1fd8c/README.md) · [專案快照 d91c7d1](https://github.com/AlexsJones/llmfit/tree/d91c7d1ae953fe1a565a23642e1892a76db1fd8c) · [回收藏首頁](../README.md)
