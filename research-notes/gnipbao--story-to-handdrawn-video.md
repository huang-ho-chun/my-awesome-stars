---
title: "story-to-handdrawn-video"
repository: gnipbao/story-to-handdrawn-video
category: 影片、音訊與內容生成
tags: [繪本影片, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 198aefa9b298af3a20d3bd757c93433623d38ccd
tested: false
confidence: 中
feature_count: 7
score: 86
priority: P2
---

# story-to-handdrawn-video｜把整頁插畫做成翻書短片，或依序揭示文字與色彩

**86 / 100 · P2 · ★★★★**　[官方專案](https://github.com/gnipbao/story-to-handdrawn-video) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 7 項功能索引</summary>

- [先看畫風樣本](#先看畫風樣本)
- [從故事安排頁面](#從故事安排頁面)
- [沿用現有插畫](#沿用現有插畫)
- [製作翻書效果](#製作翻書效果)
- [逐層揭示](#逐層揭示)
- [收藏個人畫風](#收藏個人畫風)
- [預覽與正式輸出](#預覽與正式輸出)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/gnipbao/story-to-handdrawn-video/blob/198aefa9b298af3a20d3bd757c93433623d38ccd/README.md) · [發行頁](https://github.com/gnipbao/story-to-handdrawn-video/releases) |
| 類型 | 繪本影片 |
| 平台 | Node.js 20+、Python 3.10+、npm、FFmpeg 與支援的瀏覽器 |
| 費用 | 現有圖片可直接使用，新圖依生圖工具計費 |
| 中文 | 支援中文故事，圖中文字需逐頁校對 |
| 離線 | 已有圖片可本機渲染，生圖依服務而定 |
| 硬體 | 需能執行瀏覽器渲染，留意中間圖檔空間 |
| 維護 | 2026-09-22，可查[變更紀錄](https://github.com/gnipbao/story-to-handdrawn-video/commits/198aefa9b298af3a20d3bd757c93433623d38ccd/) |

## 02. 專案介紹

手邊已有三張排好文字的插畫，想讓讀者像翻書一樣看完，就能直接用整頁模式。若內容是分步解說，還可以先顯示文字，接著展開黑白畫稿，最後填上彩色插畫。兩種效果都可以先做小尺寸預覽，再決定要不要輸出正式影片。

只有故事文字時，需要另外準備能生成圖片的助手。它會把原句安排成分鏡，準備角色參考與每一頁的完整圖片。圖上的中文字若寫錯，要在這一步修正。輸出固定為直式 3:4 靜音影片，若要加入朗讀或改作寬螢幕片頭，請預留剪輯時間。

## 03. 功能詳細介紹

### 先看畫風樣本

[45 秒示範](https://story-handdrawn-style-library.vercel.app/demo/)用同一過橋場景比較 75 種風格。先觀察字在小螢幕能否辨識，再到[風格庫](https://story-handdrawn-style-library.vercel.app)選擇畫材與色系。

### 從故事安排頁面

預設以完整句子安排節拍，保留原文。遇到時間跳躍或人物年齡改變，先標明每頁出現誰、做什麼，再比對角色參考，避免相鄰畫面接不起來。

### 沿用現有插畫

依閱讀順序指定圖片，頁面等比縮放並留白。整頁翻書會保留原字和排版，適合圖文交錯的漫畫頁。先看最靠近邊緣的小字有沒有被遮住。

### 製作翻書效果

前一頁停留後從右下角捲起，露出下一頁，背面帶有淡化的原圖。拿字數差距最大的兩頁試播，確認讀者能讀完較長的一頁，才套用到整本。

### 逐層揭示

將文字區和插畫區分開，從彩色插畫派生對齊的黑白稿，再由左至右顯示各層。效果來自圖層依序展開，無法還原繪圖時真正的落筆順序。文字穿插畫面時先檢查分區。

### 收藏個人畫風

可請助手從參考圖整理線條、造型、配色與材質，命名後存入專案的 `.story-video/styles/`。下一篇可依名稱取用，角色設定仍需另外準備。

### 預覽與正式輸出

先做 720×960 預覽，檢查字形、留白與換頁，再出 1080×1440、每秒 30 格的 H.264 靜音 MP4。示範音樂是後製加入，配音要另外對時間。

## 04. 實際應用情境

1. 把三張自製插畫做成動態相簿，測試整頁捲起時是否擋住重要文字。
2. 做一段知識小卡動畫，先顯示問題再用黑白和彩色圖層揭示答案。
3. 將同一篇短故事做兩種畫風預覽，選出手機上最清楚的一版。

## 05. 安裝與使用方式

1. 取得專案並準備上述環境，確認 FFmpeg 包含 ffprobe，瀏覽器可用 Chrome。進入專案依序執行 `npm ci`、`npm run check`。
2. 依 README 的命令列入口匯入兩張已排版插畫。若要從文字生成新圖，再依所用助手安裝隨附的技能並確認生圖工具可用。
3. 先用翻書模式輸出 `out/uploaded_picture_silent-preview.mp4`，逐頁校對字形、排序與邊界。
4. 上傳圖片流程使用 `--mode full` 輸出 `out/uploaded_picture_silent.mp4`，交給剪輯器加入旁白和音樂。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| Concat|自己決定每張圖的停留時間並混音|翻書及分層效果要另做 |
| HyperFrames|想精細安排文字和圖形出場|需要自行設計頁面動作 |

## 07. 綜合評價

**有現成繪本時優先試整頁翻書。** 這樣最容易看出轉場是否改善閱讀。若需求是角色連續動作或真實筆觸回放，這兩種頁面效果都有限。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 7 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **86** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/gnipbao/story-to-handdrawn-video/blob/198aefa9b298af3a20d3bd757c93433623d38ccd/README.md) · [專案快照 198aefa](https://github.com/gnipbao/story-to-handdrawn-video/tree/198aefa9b298af3a20d3bd757c93433623d38ccd) · [回收藏首頁](../README.md)
