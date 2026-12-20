---
title: "AutoClip"
repository: zhouxiaoka/autoclip
category: 影片、音訊與內容生成
tags: [長片精華剪輯工具, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 24bb79eb7be9c4ff30de201d6a637e3ec9589a6d
tested: false
confidence: 中
feature_count: 8
score: 87
priority: P2
---

# AutoClip｜從訪談和直播回放挑精華，調整直式構圖與雙語字幕

**87 / 100 · P2 · ★★★★**　[官方專案](https://github.com/zhouxiaoka/autoclip) · [分類導覽](../dashboard/media.md)

上手門檻 **低** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [限定來源與時間範圍](#限定來源與時間範圍)
- [匯入直播回放](#匯入直播回放)
- [選擇字幕與模型](#選擇字幕與模型)
- [審閱候選剪接點](#審閱候選剪接點)
- [調整直式構圖](#調整直式構圖)
- [製作雙語或無字版本](#製作雙語或無字版本)
- [重用封面和視覺風格](#重用封面和視覺風格)
- [整理發布佇列](#整理發布佇列)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/zhouxiaoka/autoclip/blob/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d/README.md) · [發行頁](https://github.com/zhouxiaoka/autoclip/releases) |
| 類型 | 長片精華剪輯工具 |
| 平台 | Windows 10 或 11 x64、Apple Silicon Mac，另可用 Docker 自架 |
| 費用 | 本機剪輯免月費，雲端分析、語音辨識和封面依服務計費 |
| 中文 | 可選翻譯語言，繁中介面與辨識品質待測 |
| 離線 | 本機語言模型配合本機轉錄可離線處理本地檔 |
| 硬體 | 桌面版內含 Python 與 FFmpeg，模型所需記憶體依選型而定 |
| 維護 | 2026-12-20，可查[變更紀錄](https://github.com/zhouxiaoka/autoclip/commits/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d/) |

## 02. 專案介紹

錄了一場四十分鐘的工具教學，想剪出幾段能獨立看懂的問答，最花時間的往往是找到完整段落，再把橫式畫面裁成直式。AutoClip 能用既有字幕或語音轉錄挑出候選片段，接著讓你調整剪接點、人物位置、翻譯和封面。若只想快速找素材，也能輸出乾淨版本交給其他剪輯工具接手。

主持人訪問或有明確口白的示範最適合先試。只有環境音的生活片段，文字線索通常不夠，要另看影像分析是否抓到真正重要的動作。私人錄影則要先選好模型，因為本機剪接和雲端轉錄處理的是不同資料。

## 03. 功能詳細介紹

### 限定來源與時間範圍

拖入本機影片、貼上帶時間的連結，或依現有章節和手動區間指定起點。第一次只挑一個完整問題和回答，比直接處理整場更容易檢查候選片段是否漏掉前提。

### 匯入直播回放

在 Live Replay 匯入實況錄影或連接 OBS。遊戲、手作等少有對話的內容可改用支援視覺的模型，對照幾個已知精彩時間點，確認系統是否只挑到有人說話的瞬間。

### 選擇字幕與模型

有 SRT 就先沿用，否則可用本機 Whisper 或 SenseVoice 搭配 Ollama、LM Studio。依[隱私說明](https://github.com/zhouxiaoka/autoclip/blob/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d/docs/PRIVACY.en.md)，雲端分析會送逐字稿、視覺模型接收取樣影格，雲端轉錄則上傳聲音。

### 審閱候選剪接點

先逐段看精華，再往前後調整切點，保留完整句子與必要停頓。若沒有結果，從專案卡檢查失敗階段、字幕、模型連線和剩餘磁碟空間。此版 YouTube 長片選項至少需 180 秒。

### 調整直式構圖

保留原比例或改為 9:16，利用說話者追蹤後在 Studio 微調構圖。雙人對話要特別看換人時有沒有切掉臉部。畫面以電腦操作為主時，保留橫向可能更容易讀清楚選單。

### 製作雙語或無字版本

指定翻譯語言並保留原句，把同一套字幕樣式套到多個片段。先看手機畫面能不能容納兩行文字，再輸出燒錄字幕版。後續仍要改字時可另輸出乾淨版本，避免字幕疊上兩次。

### 重用封面和視覺風格

到[樣式庫](https://autoclip.tv/en/templates/)依分類預覽，或以自己的成片作為 Style Cloner 參考。可匯出 `.autoclip-style.zip` 留給下一批使用。先試內建本機封面排版，再決定是否另用付費生成。

### 整理發布佇列

先檢查標題、文案和封面，再用發布日曆安排日期。直接發布需連結支援的平台及帳號，文件列出 Bilibili 和 Upload-Post。僅剪輯自用時保留本機輸出，略過帳號連結即可。

## 04. 實際應用情境

1. 用已有字幕的教學影片找出三個問答，逐段回到原片核對有沒有剪掉操作前提。
2. 把自己的橫向訪談轉成一段直式精華，檢查換人發言時的取景和雙語字幕位置。
3. 匯入 OBS 操作錄影，保留能完整顯示選單的原比例片段，再交給多軌編輯器補放大框。

## 05. 安裝與使用方式

1. Windows x64 從[官方入口](https://autoclip.tv/en/)選桌面版，先依[快速指南](https://github.com/zhouxiaoka/autoclip/blob/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d/docs/QUICKSTART.en.md)開啟 Watch a sample，不必先申請雲端金鑰。
2. 要處理自己的檔案時，在 Settings 確認模型與轉錄方式，測試連線並保存。私人影片先用公開測試片確認資料去向。
3. 匯入一小段和 SRT，選目標平台後按 Generate。到 Studio 看頭尾句、字幕與取景，確認能輸出本機片段再處理長片。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [Concat](jub0t--Concat.md)|已知道剪點，要精準排多軌|有完整時間軸，精華位置需自己挑 |
| [MoneyPrinterTurbo](harry0703--MoneyPrinterTurbo.md)|只有主題與講稿，想從頭配素材|適合組新片，較難直接保留訪談的完整原話 |

## 07. 綜合評價

**優先拿有字幕的教學片實測。** 以候選片段能否獨立聽懂和省下多少尋找時間為準。需要完整保留時間順序的家庭紀錄片，仍以手動剪接為主。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/zhouxiaoka/autoclip/blob/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d/README.md) · [專案快照 24bb79e](https://github.com/zhouxiaoka/autoclip/tree/24bb79eb7be9c4ff30de201d6a637e3ec9589a6d) · [回收藏首頁](../README.md)
