---
title: "ownscribe 中文語音辨識分支"
repository: nczz/ownscribe
category: 開發工具與效率
tags: [本機會議轉錄, 會議與記錄]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 86a4611823e52c1e034e69a59383a9d3cf866d6b
tested: false
confidence: 中
feature_count: 9
score: 69
priority: P4
---

# ownscribe 中文語音辨識分支｜在 Mac 顯示繁中會議字幕並製作分人逐字稿

**69 / 100 · P4 · ★★**　[官方專案](https://github.com/nczz/ownscribe) · [分類導覽](../dashboard/dev.md)

上手門檻 **中高** ｜ 維護成本 **中高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [同步錄製會議與預覽字幕](#同步錄製會議與預覽字幕)
- [只顯示即時字幕](#只顯示即時字幕)
- [選擇收音範圍與檢查中斷](#選擇收音範圍與檢查中斷)
- [轉錄既有錄音與續跑](#轉錄既有錄音與續跑)
- [比較四種辨識引擎](#比較四種辨識引擎)
- [區分說話者](#區分說話者)
- [控制人數與長錄音記憶體](#控制人數與長錄音記憶體)
- [選擇本機或遠端摘要](#選擇本機或遠端摘要)
- [搜尋以往決議](#搜尋以往決議)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/nczz/ownscribe/blob/86a4611823e52c1e034e69a59383a9d3cf866d6b/README.md) · [發行頁](https://github.com/nczz/ownscribe/releases) |
| 類型 | 本機會議轉錄 |
| 平台 | 僅 macOS 26 以上，Python 3.12 以上 |
| 費用 | 本機需模型與儲存空間，遠端摘要另依供應商 |
| 中文 | Breeze 原生繁中，部分後端透過 OpenCC 轉換 |
| 離線 | 模型下載後預設本機處理，摘要可選其他主機 |
| 硬體 | 至少 Apple M1、16 GB RAM、Breeze 方案約 20 GB 磁碟，建議 M3 Pro、32 GB RAM、30 GB 以上 |
| 維護 | 2026-10-29，可查[變更紀錄](https://github.com/nczz/ownscribe/commits/86a4611823e52c1e034e69a59383a9d3cf866d6b/) |

## 02. 專案介紹

台灣的技術會議經常一句話裡有中文敘述、英文產品名和版本號。即時字幕能幫忙跟上討論，但會後要追查誰承諾了什麼，還需要完整錄音、較精確的轉錄和說話者時間軸。這個 ownscribe 分支把兩種用途分開處理，會議中顯示繁中預覽，結束後再以選定模型整理逐字稿。

它是延伸自上游 v0.13.0 的 Mac 命令列工具。已有錄音也可直接處理，輸出的 Markdown 適合連同音檔位置收進筆記。現有 Windows 環境無法直接執行，若要評估，先在符合要求的 Mac 用短音檔比較辨識效果。

## 03. 功能詳細介紹

### 同步錄製會議與預覽字幕

`ownscribe live` 同時錄下系統音訊與麥克風，Ctrl+C 結束後啟動會後轉錄，依設定區分說話者。預覽來不及時會略過較舊的字幕片段並回報數量，獨立錄音另存，校稿應以完整錄音為準。

### 只顯示即時字幕

`ownscribe live --no-record` 適合只需現場跟讀的情境。預覽用 FunASR 串流模型按約 600 毫秒分段，透過 OpenCC 的 s2twp 轉成繁體。這是預覽路徑，切換會後模型不會同步改變即時辨識。

### 選擇收音範圍與檢查中斷

設定 `capture_mode` 為 all 可在顯示器變動時嘗試重新連線，picker 則重開來源選擇器。系統音訊中斷會補靜音維持時間軸，遇到 SILENCE_WARNING 時要回查該時段，啟用的麥克風仍可繼續錄音。

### 轉錄既有錄音與續跑

用 `ownscribe transcribe meeting.wav` 先處理已知內容的音檔；若流程中斷可用 `ownscribe resume` 加會議目錄接續。設定輸出資料夾、Markdown 格式和是否保留音檔，讓逐字稿與來源容易配對。

### 比較四種辨識引擎

在 `ownscribe config` 調整 asr_backend。台灣中英混用先試 [Breeze](https://huggingface.co/MediaTek-Research/Breeze-ASR-25)，低資源可試 FunASR，英文可沿用 WhisperX。FireRed 為實驗整合，需另備外部專案與路徑，目前走 CPU。

### 區分說話者

diarization 使用 auto 時，有相應模型存取權可用 [Community-1](https://huggingface.co/pyannote/speaker-diarization-community-1)，否則採各引擎原生方式。Breeze、FireRed 及 FunASR 可走 CAM++，WhisperX 原生方案另依 pyannote 條件。標籤要由人核對身分。

### 控制人數與長錄音記憶體

`min_speakers` 設 0 可自動推估，`max_speakers` 限制標籤數。轉錄每段預設 60 秒，最短 30 秒。Community-1 預設每窗 600 秒、重疊 30 秒，可縮短視窗降低尖峰，並抽查跨窗後同一人是否換標籤。

### 選擇本機或遠端摘要

文件範例預設關閉摘要。啟用後可選本機 llama.cpp、指定 Ollama 主機或相容 OpenAI 的服務。後兩者會把逐字稿送到設定的主機，Ollama 要指向 localhost 才留在本機。可用 `ownscribe summarize transcript.md` 單獨重做摘要。

### 搜尋以往決議

用 `ownscribe ask "上次討論的 deadline 是哪一天？"` 查歷史會議，找到相關內容後再回到該日期的逐字稿和錄音。對外整理時把討論提議、確定決議與負責人分欄，避免將暫定日期誤寫為承諾。

## 04. 實際應用情境

1. 取一段有英文型號、台灣地名與數字的錄音，分別用 Breeze 和 FunASR 轉錄，統計專有名詞需要手動改幾次。
2. 以兩人交談的短錄音測說話者切換，對照插話前後時間碼，確認指派給各人的待辦事項是否正確。
3. 在歷史會議查找交付日期，打開原音核對後，把結論、來源時間和逐字稿位置放入專案筆記。

## 05. 安裝與使用方式

1. 先確認是符合規格的 Apple Silicon Mac。準備已同意用途的短錄音，依[安裝段落](https://github.com/nczz/ownscribe/blob/86a4611823e52c1e034e69a59383a9d3cf866d6b/README.md)取得這個分支，準備 uv、FFmpeg 和 Python 3.12。
2. 於專案內執行 `uv venv --python 3.12`、`source .venv/bin/activate`，按需求選 `uv sync --extra chinese` 或 `uv sync --all-extras`。再用 `bash swift/build.sh` 建立錄音工具，核對 `bin/ownscribe-audio version` 為 2。
3. 依範例設定 `~/.config/ownscribe/config.toml`，先選 breeze、auto 並關閉摘要，執行 `ownscribe warmup --with-diarization` 預抓模型。未取得 Community-1 存取權時避免強制選 community。
4. 先轉現有 WAV。要試現場錄音，再於 macOS 隱私權與安全性允許終端機使用螢幕與系統錄音，完整重開終端。
5. 短錄後確認 `~/ownscribe/YYYY-MM-DD_HHMM/transcript.md` 能對應雙方語音。遇到 -3815 先檢查顯示器、分享視窗或收音來源是否消失。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Windows 既有 Whisper 轉錄流程|現有音檔只需要帶時間的逐字稿|即時字幕和說話者分段需另外安排 |
| [上游 ownscribe](https://github.com/paberr/ownscribe)|偏重既有 Mac 英文會議工作方式|本分支列出的四後端和繁中即時字幕需分開核對 |
| 人工記錄決議|只有少數人、短會議|容易漏掉原話及決議形成的過程 |

## 07. 綜合評價

**目前以 Windows 工作可先沿用既有轉錄流程。** 若有合適 Mac，優先比較相同錄音的中英混合專有名詞和說話者準確度。文件未提供四種引擎在同一組會議的統一評測，不能只根據不同來源的速度或錯字率決定。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 17 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 10 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **69** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/nczz/ownscribe/blob/86a4611823e52c1e034e69a59383a9d3cf866d6b/README.md) · [專案快照 86a4611](https://github.com/nczz/ownscribe/tree/86a4611823e52c1e034e69a59383a9d3cf866d6b) · [回收藏首頁](../README.md)
