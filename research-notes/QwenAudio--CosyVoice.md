---
title: CosyVoice
repository: QwenAudio/CosyVoice
category: AI Agent & 大模型
tags: [多模態, 替雙語教材製作可調發音的語音]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 06becc8476ae40d1cb9afe8143e7311e650a301c
tested: false
confidence: 中
score: 72
priority: P3
feature_count: 7
---

# CosyVoice｜替雙語教材製作可調發音的語音

**72 / 100 · P3**　[官方專案](https://github.com/QwenAudio/CosyVoice) · [回分類導覽](../dashboard/ai.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [多語朗讀](#多語朗讀)
- [數字和符號](#數字和符號)
- [局部讀音修正](#局部讀音修正)
- [參考音色](#參考音色)
- [指令式表達](#指令式表達)
- [雙向串流](#雙向串流)
- [示範與部署](#示範與部署)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/README.md) · [專案首頁](https://github.com/QwenAudio/CosyVoice)  |
| 類型 | 多語語音合成模型 |
| 平台 | Conda、Python 3.10，另可 Docker 部署 |
| 費用 | 本機算力與儲存自行負擔 |
| 中文 | 文件列中文、英文等九種語言與多種方言，台灣腔未確認 |
| 離線 | 權重與工具備妥可本機推論 |
| 硬體 | 依模型和加速方式不同，未列統一最低顯示記憶體 |
| 維護 | [版本規劃](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/README.md#roadmap)列出 Fun-CosyVoice3 系列，網頁範例另使用較早 300M 模型 |

## 02. 專案介紹

多語言語音生成與聲音複製模型專案。README 提供模型下載、Python 範例、網頁 Demo 及 gRPC／FastAPI 部署方式。安裝依賴涵蓋 Conda、音訊工具與大型模型。

如果一段講義同時出現英文縮寫、日期和技術名詞，光是念得自然還不夠。這套工具的價值在於可調整部分讀音與表達方式，讓同一段文字反覆產生音檔，找出最清楚的念法。

要先確認所選模型支援的模式。例如固定說話者的朗讀、用短音檔提供音色、用文字指定語氣，所需輸入和模型目錄可能不同。可從十秒短句開始，記下錯音再決定是否處理整章教材。

## 03. 功能詳細介紹

### 多語朗讀

文件列出中、英、日、韓、德、西、法、義、俄九種語言，以及多種中文方言和口音。用同一段有地名與英文術語的材料比較，特別聽語言切換前後有沒有吞音。

### 數字和符號

模型能處理數字、特殊符號與不同格式的文字。拿年份、版本號、百分比和電話號碼做對照，記下哪些需要先改寫為適合念出的字詞。

### 局部讀音修正

支援用漢語拼音和英文 CMU 音素補正發音。遇到多音字或人名時，先保留原句再做一版修訂，比對該字與鄰近音節是否都自然。實際格式依所選模型文件。

### 參考音色

多語或跨語音色模仿可用自己的乾淨錄音或已取得同意的樣本。選短句確認音色與內容分開控制，檢查生成音訊是否把參考句的內容一起帶入。

### 指令式表達

相容版本可接收情緒、語速、音量、語言或方言等要求。做教學時先試正常和放慢兩種版本，確認慢速沒有拉長停頓到破壞語意。

### 雙向串流

可接續送入文字並逐步輸出音訊。要評估互動助理時，分開量從送出文字到第一個可聽音節、整句完成的時間，另聽分段處是否出現不自然的重音。

### 示範與部署

少量試聽可使用 Web Demo 或 Python 範例。需要服務化再看 FastAPI、gRPC、vLLM 與 TensorRT-LLM 的版本要求。加速套件和模型組合必須依相應指南配對。

## 04. 實際應用情境

1. 把日期、版本號和縮寫放在同一句，製作人耳核對表。

2. 同一段教材產出慢速和正常速度兩版，測試跟讀。

3. 拿自己的短錄音做跨語句子，檢查內容是否有漏讀。

## 05. 安裝與使用方式

依[安裝說明](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/README.md#install)取得含子模組的專案，建立 Python 3.10 的 Conda 環境，安裝 `requirements.txt` 與所需 SoX 工具。依版本從 ModelScope 或 Hugging Face 下載對應權重。

若選官方網頁示範的 CosyVoice-300M 路線，可用 `python webui.py --port 50000 --model_dir pretrained_models/CosyVoice-300M`。換其他權重需同步切換模式。先聽一句完整的中文輸出，再嘗試跨語或部署。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 系統朗讀 | 臨時聽文章 | 設定最少，聲線控制有限 |
| [VoxCPM](OpenBMB--VoxCPM.md) | 想從描述設計音色 | 另需模型環境 |
| CosyVoice | 要處理多語發音與串流 | 需核對模式及版本 |

## 07. 綜合評價

**先試一小段專有名詞密集的材料。** 如果少量修正能穩定讀對，可考慮製作系列教材。只是想通勤時聽文章，系統朗讀更快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 22 | 30 |
| 功能實用 | 17 | 20 |
| 工作流程整合 | 10 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **72** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/QwenAudio/CosyVoice/blob/06becc8476ae40d1cb9afe8143e7311e650a301c/README.md) · [更新紀錄](https://github.com/QwenAudio/CosyVoice/commits/06becc8476ae40d1cb9afe8143e7311e650a301c/) · [查核版本 06becc8](https://github.com/QwenAudio/CosyVoice/tree/06becc8476ae40d1cb9afe8143e7311e650a301c) · 2026-12-19 · [返回收藏](../README.md)
