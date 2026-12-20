---
title: "video-shotcraft"
repository: Vincentwei1021/video-shotcraft
category: 影片、音訊與內容生成
tags: [產品影片製作技能, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 1315efef7316cbcdb0c8a4233afbd3ac25d577f3
tested: false
confidence: 中
feature_count: 9
score: 86
priority: P2
---

# video-shotcraft｜用真實產品截圖製作可再編輯的功能宣傳片

**86 / 100 · P2 · ★★★★**　[官方專案](https://github.com/Vincentwei1021/video-shotcraft) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [擷取實際產品頁面](#擷取實際產品頁面)
- [從 Ink Press 範本起步](#從-ink-press-範本起步)
- [搜尋鏡頭配方](#搜尋鏡頭配方)
- [只製作一個功能特寫](#只製作一個功能特寫)
- [安排分鏡與音樂重拍](#安排分鏡與音樂重拍)
- [配對音效與整理來源](#配對音效與整理來源)
- [在瀏覽器改時間軸](#在瀏覽器改時間軸)
- [匯出成片與保留可編輯版本](#匯出成片與保留可編輯版本)
- [選用社群發布流程](#選用社群發布流程)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/README.md) · [發行頁](https://github.com/Vincentwei1021/video-shotcraft/releases) |
| 類型 | 產品影片製作技能 |
| 平台 | [線上鏡頭庫](https://vincentwei1021.github.io/video-shotcraft/)，製作需代理工具與 Node.js |
| 費用 | 本機製作另計代理用量，社群發布服務另計 |
| 中文 | 有中文工作台指南，繁中字型需核對 |
| 離線 | 本機渲染可使用已有素材，擷取網頁與搜尋音效需連線 |
| 硬體 | Node.js、npm、FFmpeg 與 ffprobe，節拍分析另需 uv |
| 維護 | 2026-12-20，可查[變更紀錄](https://github.com/Vincentwei1021/video-shotcraft/commits/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/) |

## 02. 專案介紹

要介紹一個新功能，直接錄螢幕容易把等待和滑鼠移動一起錄進去，剪得太快又看不清楚按了哪裡。video-shotcraft 以產品本身的頁面截圖和文案組成分鏡，讓畫面聚焦在要解說的按鈕、列表或數字。選好出場方式和節奏後，透過 Remotion 輸出影片，也能留下逐鏡修改的專案。

適合做軟體更新短片、個人作品展示或新功能預告。要呈現真實操作時間、載入過程或錯誤發生條件時，仍應保留實際錄影，避免把設計過的轉場當成產品原本的行為。

## 03. 功能詳細介紹

### 擷取實際產品頁面

提供可用的頁面位置、標誌和文案，讓工具擷取要介紹的畫面。擷取使用 Puppeteer，僅在需要時安裝。先替換範本中的展示頁並檢查帳號名稱、通知及客戶資料，必要時改用整理好的測試畫面。

### 從 Ink Press 範本起步

如果已有完整的介面圖和產品名稱，可直接指定用 Ink Press 排出第一版。先把片頭、關鍵功能和結尾行動文字換成自己的內容，再檢查中文標題長度與按鈕位置，避免範例畫面仍混在輸出裡。

### 搜尋鏡頭配方

[鏡頭畫廊](https://vincentwei1021.github.io/video-shotcraft/)可搜尋及複製名稱，查核版共 124 張配方卡、150 個鏡頭。十類涵蓋開場、鏡頭運動、轉場、動態文字、介面進場、互動、資料、光線、節奏和收尾，選卡時先確定該鏡要說明什麼。

### 只製作一個功能特寫

可指定 spotlight-hero-card 聚焦一張主卡片，或搭配 deck-deal-flyin 和 row-embed 呈現清單。先測一個短鏡頭，確認觀眾能看清從哪個物件進入下一頁，再決定是否擴成整支影片。

### 安排分鏡與音樂重拍

讓每鏡對應一個功能或主張，依配樂重拍安排轉場、點擊和標題出現時間。背景音樂可從專案既有選項開始，節拍分析才需要 uv。檢查時先關聲音看畫面能否讀完，再開聲音核對拍點。

### 配對音效與整理來源

新作品從 Freesound 尋找音效，下載到各自專案，保留來源清單。[音效搜尋指南](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/references/sfx-sourcing.md)說明預覽檔和量測方式，[混音說明](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/references/sound-design.md)可用來調整音量及落點。歷史範本音軌另行保留。

### 在瀏覽器改時間軸

完成後開啟 Motion Workbench，分別查看鏡頭、轉場、字幕及音效軌。選取鏡頭後可改文案、字級、顏色、移動位置、裁短及變速，也能從庫中拖入其他鏡頭替換。詳見[中文圖解](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/workbench/GUIDE.md)。

### 匯出成片與保留可編輯版本

標準交付為 1920×1080、30 fps、H.264 MP4，另有完整 Remotion 專案。需要交給剪輯人員時可要求剪映中國版草稿，保留逐鏡片段、字幕與音軌。實際交接前先在對方版本開啟並核對素材連結。

### 選用社群發布流程

另有透過 Upload-Post 發布至多個社群的選項。只有打算公開時才依[操作文件](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/references/publish-upload-post.md)逐一核對平台、文案與影片，先預演檢查設定。單純交付 MP4 不需開通發布服務。

## 04. 實際應用情境

1. 把收藏百科的搜尋頁、篩選選單及研究筆記做成三鏡示範，讓第一次看的人知道如何從關鍵字找到一篇筆記。
2. 替工具更新公告只做一個按鈕特寫，放入現有教學錄影，核對放大後的繁中標籤能否讀完。
3. 同一版作品先輸出 MP4 給同事觀看，收到文字修正後在工作台改字幕，再以相同時間軸重出影片。

## 05. 安裝與使用方式

1. 先在[畫廊](https://vincentwei1021.github.io/video-shotcraft/)複製一個鏡頭名稱，準備自己的產品截圖、短標題與標誌。
2. Windows 確認 Node.js、npm、FFmpeg 和 ffprobe 可從 PowerShell 執行。依文件用 `npx skills add Vincentwei1021/video-shotcraft` 選擇代理工具，若只做單張特寫，可先省略節拍分析。
3. 要求用指定卡片製作一個短鏡頭，核對真實畫面、中文標題、點擊落點與停留時間，通過後再加入其他鏡頭。
4. 成片交付後以 `node workbench/scripts/open.mjs <project>` 開啟對應專案，替換實際路徑。重出一版，逐格檢查轉場有無閃白、字幕遮擋與音效錯位。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| HyperFrames|以 HTML 元件及資料圖表組合多種影片|要自行安排產品鏡頭與互動節奏 |
| OBS 錄影加剪輯器|需要證明實際操作與反應時間|要手動剪除等待及加入特寫 |
| [video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft)|以旁白解說為主的短片|需另外評估旁白和產品畫面能否配合 |

## 07. 綜合評價

**建議用一張功能頁先試特寫。** 能保留真實介面並在交件後修改文字，是它最實際的優勢。若目的是還原錯誤或記錄產品實際速度，保留完整螢幕錄影較合適。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **86** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/Vincentwei1021/video-shotcraft/blob/1315efef7316cbcdb0c8a4233afbd3ac25d577f3/README.md) · [專案快照 1315efe](https://github.com/Vincentwei1021/video-shotcraft/tree/1315efef7316cbcdb0c8a4233afbd3ac25d577f3) · [回收藏首頁](../README.md)
