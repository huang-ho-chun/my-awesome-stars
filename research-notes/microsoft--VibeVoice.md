---
title: VibeVoice
repository: microsoft/VibeVoice
category: AI Agent & 大模型
tags: [多模態, 從訪談錄音找回誰在什麼時間說了什麼]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
last_reviewed: '2026-12-20'
research_level: A
research_status: completed
reviewed_commit: 16fb2cb1217c9934a886e1948ffb06120caa2df5
tested: false
confidence: 中
score: 88
priority: P2
feature_count: 9
---

# VibeVoice｜從訪談錄音找回誰在什麼時間說了什麼

**88 / 100 · P2**　[官方專案](https://github.com/microsoft/VibeVoice) · [回分類導覽](../dashboard/ai.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [長音檔辨識](#長音檔辨識)
- [說話者分段](#說話者分段)
- [時間軸與引文](#時間軸與引文)
- [自訂背景詞](#自訂背景詞)
- [邊說邊轉寫](#邊說邊轉寫)
- [部署與自訂模型](#部署與自訂模型)
- [純 CPU 路線](#純-cpu-路線)
- [串流文字轉語音](#串流文字轉語音)
- [舊版多人合成的現況](#舊版多人合成的現況)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/README.md) · [專案首頁](https://github.com/microsoft/VibeVoice)  |
| 類型 | 語音辨識與語音合成模型家族  |
| 平台 |  [ASR 試用頁](https://aka.ms/vibevoice-asr)、Transformers、vLLM，另有 CPU 專案  |
| 費用 |  模型公開，雲端與硬體支出依路徑而定  |
| 中文 |  長音檔辨識支援超過 50 種語言，串流版列 10 種，繁中字形需確認  |
| 離線 |  本機模型下載後可自行推論，線上試用需網路  |
| 硬體 |  標準 ASR 為 7B 模型。CPU 可另查 BitNet，未見全系列共用最低規格  |
| 維護 |  官方 2026 年 9 月 3 日公告串流辨識，先前多人合成程式已移除 |

## 02. 專案介紹

一段四十分鐘的訪談可能有提問、插話、笑聲和更正。事後只拿到一整篇文字，很難知道是哪位來賓改了說法，剪輯時也得從頭尋找。VibeVoice 的語音辨識路線把說話者、時間和內容放在同一份結果裡，方便回看原始聲音。

同一個專案名稱也用在語音合成上。閱讀舊教學前要先確認目標是把錄音變成逐字稿，還是把文字念出來。兩者的模型、示範和支援狀態都不同。整理訪談可以直接從長音檔辨識入口開始，先拿一段已知誰在說話的錄音對照。

## 03. 功能詳細介紹

### 長音檔辨識

[VibeVoice-ASR](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-asr.md) 的設計目標是一次處理最長約 60 分鐘的音訊。若把更長材料拆成數段，要記下各段原始起點，回填總時間時才不會讓第二段字幕又從影片開頭算起。

### 說話者分段

結構化結果會將發言分給不同說話者。先用自我介紹或明確稱呼建立代號對照表，再看打斷、重疊發言和短回應的地方。模型提供的標籤可用來分段，真人姓名仍需聽原始內容確認。

### 時間軸與引文

每段文字搭配時間資訊，搜尋一個句子後便能回播附近錄音。做影音筆記時可將來源網址、時間和說話者放在一起。若換過片頭或剪去空白，必須重新核對播放器和辨識檔是否共用同一時間基準。

### 自訂背景詞

長音檔模式可提供背景資訊，串流辨識支援自訂熱詞。準備人名、品牌與領域縮寫，分別測試有無提示兩版。除檢查罕見詞是否變準，也要確認模型沒有把原本相似的普通詞都改成指定名稱。

### 邊說邊轉寫

[串流 ASR](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-asr-streaming.md) 會持續接收語音，按區段交付文字。想做現場字幕，可量測說完一句到畫面出字要多久，再比較最終文字和整段音檔後處理的差別。支援語言清單需按這個版本核對。

### 部署與自訂模型

可由 [Transformers 模型頁](https://huggingface.co/microsoft/VibeVoice-ASR-HF)了解現有整合。大量檔案另有 [vLLM 指南](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-vllm-asr.md)和[串流服務](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-vllm-asr-streaming.md)。需要適應專業語料才考慮[微調文件](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/finetuning-asr/README.md)。

### 純 CPU 路線

[VibeASR.cpp](https://github.com/microsoft/VibeASR.cpp) 另提供量化版本。沒有獨立顯示卡時可以比較記憶體、整段轉寫時間和專有名詞錯誤數。官方在特定條件測出的即時速度，仍要以自己的電腦及音檔重新量測。

### 串流文字轉語音

[Realtime 0.5B](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-realtime-0.5b.md) 走相反方向，邊接收文字邊產生聲音。想把回答念出來時可測第一段語音出現的時間和後續停頓。這項功能不能用來替既有影片辨識講者。

### 舊版多人合成的現況

早期展示曾提到四位說話者與最長九十分鐘的合成。微軟在 2025 年 9 月 5 日公告移除 VibeVoice-TTS 程式。若看到舊示範，應視為當時的研究結果，不要把這些數字套到現行語音辨識或即時合成模型。

## 04. 實際應用情境

1. 訪談筆記先找出一問一答的兩個時間點，再開原檔回聽，核對提問與結論是否歸給正確的人。

2. 會議中有人更正日期。查出前後兩次發言，把修改前與最後確認的時間分開存。

3. 雙語課程先列出五個術語，對照有無背景詞的結果，估計每小時要手改幾處。

## 05. 安裝與使用方式

1. 在 Windows 先開啟[官方辨識試用頁](https://aka.ms/vibevoice-asr)，選一段能公開的雙人短錄音，保留自己先記下的三個時間點。
2. 對照文字、說話者和時間，特別檢查插話與數字。再到[串流展示](https://aka.ms/vibeasr)比較即時場景。
3. 有本機需求再依[長音檔說明](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/docs/vibevoice-asr.md)選擇模型與環境。沒有合適 GPU 時，先確認 CPU 專案的作業系統與編譯要求。不同模型不要混用啟動步驟。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| 平台既有字幕 | 只有一位講者且時間已對齊 | 取決於平台是否提供可用文字 |
| Whisper 搭配講者分離工具 | 已有固定的本機轉寫流程 | 需要另外處理分段對齊 |
| VibeVoice-ASR | 雙人或多人對談，希望同時取得講者與時間 | 需驗證短句、交談重疊和硬體負擔 |

## 07. 綜合評價

**值得先試一段雙人訪談。** 如果回聽時能直接找到對的人與句子，整理筆記就能省下手動分段時間。若原始字幕已標示講者且時間正確，沿用既有字幕更快。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 6 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **88** | **100** |

未實測。分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/microsoft/VibeVoice/blob/16fb2cb1217c9934a886e1948ffb06120caa2df5/README.md) · [更新紀錄](https://github.com/microsoft/VibeVoice/commits/16fb2cb1217c9934a886e1948ffb06120caa2df5/) · [查核版本 16fb2cb](https://github.com/microsoft/VibeVoice/tree/16fb2cb1217c9934a886e1948ffb06120caa2df5) · 2026-12-20 · [返回收藏](../README.md)
