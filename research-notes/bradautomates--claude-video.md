---
title: Claude Video
repository: bradautomates/claude-video
category: AI Agent & 大模型
tags: [多模態, 用字幕與抽樣畫面回查教學影片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
research_level: A
research_status: completed
reviewed_commit: 03ceb42f7fa2c4439aca01752118044baabffb8f
tested: false
confidence: 中
score: 89
priority: P2
feature_count: 9
---

# Claude Video｜用字幕與抽樣畫面回查教學影片

**89 / 100 · P2**　[官方專案](https://github.com/bradautomates/claude-video) · [回分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [影片與問題](#影片與問題)
- [選擇引擎](#選擇引擎)
- [雲端理解](#雲端理解)
- [字幕來源](#字幕來源)
- [無字幕時的替代方案](#無字幕時的替代方案)
- [抽格密度](#抽格密度)
- [指定片段和時間點](#指定片段和時間點)
- [登入與不完整結果](#登入與不完整結果)
- [設定與暫存](#設定與暫存)

</details>

## 01. 基本資料

| 項目 | 使用前先確認 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/bradautomates/claude-video/blob/03ceb42f7fa2c4439aca01752118044baabffb8f/README.md) · [專案首頁](https://github.com/bradautomates/claude-video)  |
| 類型 | watch 影片理解技能 |
| 平台 | 本機代理，Windows 需 Python 3.10 起、FFmpeg、yt-dlp、Deno |
| 費用 | 本機抽格仍有代理用量，雲端轉寫和理解另計 |
| 中文 | 可指定字幕語言，繁中品質取決於來源 |
| 離線 | 本機檔案可本地處理，代理與模型可能連網 |
| 硬體 | WhisperX 另用 Python 3.12 環境與模型快取 |
| 維護 | 要求最新 yt-dlp。Windows 的 WhisperX 安裝途徑尚未由作者實測 |

## 02. 專案介紹

讓 Coding Agent 讀取影片字幕與畫面的 /watch Skill。透過字幕、抽影格及影像分析讓 Agent 回答影片內容問題。README 列出 yt-dlp、ffmpeg、不同宿主安裝方式與影格預算限制。

從技術影片找關鍵段落時，可以先讓 Agent 摘要字幕和抽樣畫面，節省完整重看的時間。需要精確操作步驟時仍要回看片段，因為抽影格不等於完整影片理解。

特別適合講者一邊說「點這裡」、一邊在畫面上切換選單的操作教學。可以要求列出每一步的時間、講者說法和畫面證據，最後留下沒有看清楚的片段，方便回原片補查。

## 03. 功能詳細介紹

### 影片與問題

提供公開影片連結或本機影片，同時指定要找的事件，像是第一次打開設定選單。短片或鎖定區間比較容易驗證。實際命令名稱依代理而異，其他用戶端可直接請 watch 技能套用參數。

### 選擇引擎

預設 auto 在找到 Gemini 設定時會用雲端，否則使用 local。本機模式透過 FFmpeg 和 yt-dlp 抽格與取字幕。若不希望影片交給 Gemini，明確指定 `--engine local`，另確認代理本身的資料處理方式。

### 雲端理解

使用 Gemini 時，YouTube 網址可直接送到 Google，其他來源與本機檔案會經上傳流程。可設定模型和等待時間，先用短片確認費用及支援程度，再考慮完整素材。

### 字幕來源

自動選擇優先採用原語人工字幕，再看原語自動轉寫，最多取一條。`--sub-lang` 可改語言，但可能拿到翻譯。人名與技術名詞應回聽原音，來源不明時保留標註。

### 無字幕時的替代方案

選 none 可只看畫面；需要語音時另選 WhisperX、Groq 或 OpenAI。WhisperX 首次要建立獨立環境並抓模型，另兩者會傳送音訊至指定服務。雲端執行環境的 local 仍位於該環境。

### 抽格密度

`transcript` 不做一般抽格，`efficient` 預設最多 50 格，`balanced` 以場景變換為主、上限 100 格。`token-burner` 沒有固定上限，超過 250 格會警告，先檢查用量。

### 指定片段和時間點

用 `--start`、`--end` 限定片段，`--timestamps` 指定要看的畫面，`--max-frames` 控制張數。時間以原片為準。抽樣不保證涵蓋最後一格或所有快速閃過的提示。

### 登入與不完整結果

需要登入的來源必須另外選擇驗證方式，工具不會自行搜尋所有登入狀態。若只能取得字幕或部分畫面，應在筆記明列缺少什麼，不把對話推測寫成實際看到的內容。

### 設定與暫存

常用選項可保存在 `~/.config/watch/.env`。每次執行會建暫存工作目錄，清理前先把需要留存的時間點與摘錄寫入筆記。換機或更新後先確認代理能找到最新版 yt-dlp。

## 04. 實際應用情境

1. 從五分鐘軟體教學擷取選單路徑，點開原片核對每一步。

2. 演講中只讀字幕，遇到圖表再指定時間補看數字。

3. 同一片段分兩種密度抽格，記錄是否遺漏短暫出現的錯誤訊息。

## 05. 安裝與使用方式

在 Codex 依[作者安裝說明](https://github.com/bradautomates/claude-video/blob/03ceb42f7fa2c4439aca01752118044baabffb8f/README.md#codex)請技能安裝器從 [skills/watch](https://github.com/bradautomates/claude-video/tree/main/skills/watch) 匯入，再開新回合。Windows 補齊 Python、FFmpeg、yt-dlp、Deno 後重開代理，確認工具路徑可用。

可用 `/watch video.mp4 --engine local --start 2:15 --end 2:45 --detail balanced` 作為需求示例。請列出每一步的原片時間、字幕和畫面證據，再回看兩個時間點。缺少語音時確認是否只選了 none。

## 06. 替代方案比較

| 選項 | 何時選用 | 成本與限制 |
|---|---|---|
| [yt-dlp](yt-dlp--yt-dlp.md) | 只需字幕和媒體資料 | 內容需自行分析 |
| watch | 需要對照圖和話語 | 圖片數量影響用量 |
| [VLX-Flow](om-ai-lab--VLX-Flow.md) | 即時事件提醒 | 另需平台權限 |

## 07. 綜合評價

**值得優先拿一支有操作畫面的短片試。** 若輸出的時間點真的能縮短找片段的時間，就值得用於教學筆記。只有朗讀內容時，先整理字幕即可。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 29 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **89** | **100** |

分數依文件與上述使用情境估計，維護狀態參考版本文件與安裝指引。

</details>

[官方資料](https://github.com/bradautomates/claude-video/blob/03ceb42f7fa2c4439aca01752118044baabffb8f/README.md) · [更新紀錄](https://github.com/bradautomates/claude-video/commits/03ceb42f7fa2c4439aca01752118044baabffb8f/) · [查核版本 03ceb42](https://github.com/bradautomates/claude-video/tree/03ceb42f7fa2c4439aca01752118044baabffb8f) · 2026-12-19 · [返回收藏](../README.md)
