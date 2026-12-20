---
title: "Lanshu Create AI Presenter Video"
repository: cclank/lanshu-create-ai-presenter-video
category: 影片、音訊與內容生成
tags: [口播與動畫解說製作技能, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 03efc604d3672c59537918101ca95b2dd1afe13a
tested: false
confidence: 中
feature_count: 8
score: 76
priority: P3
---

# Lanshu Create AI Presenter Video｜將核准的講稿與旁白做成口播片或風格化解說影片

**76 / 100 · P3 · ★★★**　[官方專案](https://github.com/cclank/lanshu-create-ai-presenter-video) · [分類導覽](../dashboard/media.md)

上手門檻 **高** ｜ 維護成本 **高** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [選擇口播與解說路線](#選擇口播與解說路線)
- [決定解說風格](#決定解說風格)
- [固定講稿和聲音](#固定講稿和聲音)
- [口播試片與切段](#口播試片與切段)
- [安排字幕、關鍵字與輔助畫面](#安排字幕關鍵字與輔助畫面)
- [追蹤付費請求](#追蹤付費請求)
- [從檔案確認進度](#從檔案確認進度)
- [檢查聲畫和交付](#檢查聲畫和交付)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/README.md) · [發行頁](https://github.com/cclank/lanshu-create-ai-presenter-video/releases) |
| 類型 | 口播與動畫解說製作技能 |
| 平台 | 支援 Agent Skills 的工具及 Bash 環境，Windows 原生完整流程待確認 |
| 費用 | 可自備錄音，雲端配音、人物影片等依服務計價 |
| 中文 | 提供簡中說明，風格解說預設國語音色，繁中字幕要校對 |
| 離線 | 來源檔與檢查結果可留本機，外部生成及字型取得需網路 |
| 硬體 | Python 3.9 以上、Bash、FFmpeg、ffprobe、jq、awk、sed，解說另需 Node.js、rsync、NumPy |
| 維護 | 2026-11-26，可查[變更紀錄](https://github.com/cclank/lanshu-create-ai-presenter-video/commits/03efc604d3672c59537918101ca95b2dd1afe13a/) |

## 02. 專案介紹

同一段工具教學，可以由本人錄音搭配手繪動畫，也可以用已授權的成人肖像做同步口播。這套技能提供兩條製作路線，先把講稿和旁白定下來，再依聲音安排字幕、關鍵字和鏡頭。若你已經有完整錄音，先沿用它就能把測試範圍縮小到畫面、字幕與節奏。

它把製作拆成幾個能檢查的階段，讓你知道目前只有分鏡、已經有可播放的草稿，還是已完成音量及交付驗證。這對需要多輪修正的短片有幫助，但本機工具和外部生成服務不少，Windows 使用者應先確認整套環境能否配合。

## 03. 功能詳細介紹

### 選擇口播與解說路線

口播預設 1080×1920，解說預設 1920×1080，兩者每秒 30 格。提供主題時預設約 45 到 75 秒，已有講稿則依自然長度。可先交代平台、時長、畫幅及是否需要音樂或行動呼籲。

### 決定解說風格

[風格表](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/explainer/STYLES.md)列出九種視覺方向，含筆記、黑板、紙雕與工程製圖等，另有逐步推導、追查原因和生活情境三種敘事。先選講述方式再定稿，才能把每句話分配到合適的畫面。

### 固定講稿和聲音

可提供完整錄音與相符文字，或用 MiniMax 生成帶逐字時間的旁白。自備錄音的逐字時間是估算值，應檢查快速名詞和停頓。風格解說按句快取，改動一句時可以只重做該句。

### 口播試片與切段

人物路線需取得一位成年人的肖像使用許可，另行確認上傳與聲音使用同意。先以短樣檢查嘴形和人物一致性，再製作全片。供應商有限制時，分段位置依旁白實際停頓安排，避免切斷半句話。

### 安排字幕、關鍵字與輔助畫面

把核准的旁白作為共同時間基準，加入螢幕錄影、圖片、補充鏡頭與品牌素材。對照[剪輯指南](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/references/editing.md)檢查章節標籤、動態關鍵字和字幕，確保同一時間不會遮住操作區。

### 追蹤付費請求

付費前應列出會上傳的素材、計費單位、試片大小和重試上限。請求中斷先查原任務識別碼，避免重複送件。文件載明連續三個付費候選遭否決後會停止，實際費用依供應商而定。

### 從檔案確認進度

依工作清單、稿件、聲音與時間證據、分鏡、構圖報告及可解碼成片確認階段。風格解說需要旁白與相符的 `story.json`。若只收到草稿，先看缺哪份證據再決定重做範圍。

### 檢查聲畫和交付

依[驗收指南](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/references/qa-recovery.md)確認嘴形、段落接縫、字幕和輸出音量。文件的預設目標為 −16 LUFS 上下 0.5，真峰值不高於 −1 dBTP。最終需有母檔、分享版與通過檢查的交付報告。

## 04. 實際應用情境

1. 用自己的三十秒操作錄音與逐字稿做黑板解說，檢查專有名詞出現時畫面是否同步。
2. 拿一段已授權的成人口播素材製作短樣，先看嘴形和接縫，確認費用後才考慮完整製作。
3. 同一段解說保留旁白，分別套用筆記與製圖風格，請觀眾指出哪一版比較容易理解操作步驟。

## 05. 安裝與使用方式

1. Windows 先核對是否已有可用的 Bash、Python、FFmpeg 和文字工具。若選解說路線，另查 npx、rsync、NumPy 與字型網路需求。未確認完整環境前先看[官方示範](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/README.md#style-gallery)。
2. 依[安裝章節](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/README.md#installation)把完整專案放到所用工具的技能目錄，資料夾名稱保留 `lanshu-create-ai-presenter-video`。
3. 先給公開短稿和自己的錄音，要求「只列 16:9 黑板解說分鏡、時間及缺少的工具，不呼叫付費服務」。核對計畫再產生試片，檢查首尾字幕及交付報告。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [Huashu Art Motion](alchaincyf--huashu-art-motion.md)|需要自訂物件運動與短動畫|視覺控制較細，整套口播與驗收流程要另安排 |
| [MoneyPrinterTurbo](harry0703--MoneyPrinterTurbo.md)|希望從主題快速組合素材和配音|上手入口較多，人物同步和分段交付需求要另外確認 |

## 07. 綜合評價

**先試自備錄音的風格解說。** 若能準確同步字幕，且修改局部不必整支重新生成，才值得維護整套環境。只剪自己的實拍口白時，直接用多軌工具更省工。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 24 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 12 | 15 |
| 操作便利 | 5 | 10 |
| 使用成本 | 6 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **76** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/03efc604d3672c59537918101ca95b2dd1afe13a/README.md) · [專案快照 03efc60](https://github.com/cclank/lanshu-create-ai-presenter-video/tree/03efc604d3672c59537918101ca95b2dd1afe13a) · [回收藏首頁](../README.md)
