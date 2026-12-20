---
title: "Mesh Avatar Studio"
repository: shinshin86/mesh-avatar-studio
category: 設計與可視化工具
tags: [虛擬角色編輯與播放, 視覺內容]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 239565b3b81d4d28ef4f25e720e54d01cdd2d946
tested: false
confidence: 中
feature_count: 12
score: 90
priority: P1
---

# Mesh Avatar Studio｜將立繪做成可對嘴、追蹤表情與直播的角色

**90 / 100 · P1 · ★★★★★**　[官方專案](https://github.com/shinshin86/mesh-avatar-studio) · [分類導覽](../dashboard/design.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 12 項功能索引</summary>

- [免安裝測試角色](#免安裝測試角色)
- [從單張立繪建立專案](#從單張立繪建立專案)
- [產生新角色或從手機開始](#產生新角色或從手機開始)
- [管理與微調控制點](#管理與微調控制點)
- [測試頭部與對嘴](#測試頭部與對嘴)
- [加入繪製的眼嘴差分](#加入繪製的眼嘴差分)
- [匯出圖片和影片](#匯出圖片和影片)
- [備份可編輯角色](#備份可編輯角色)
- [校正鏡頭與身體追蹤](#校正鏡頭與身體追蹤)
- [用麥克風或 OBS 播送](#用麥克風或-obs-播送)
- [切換表情與燈光](#切換表情與燈光)
- [選用原生播放器](#選用原生播放器)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/README.md) · [發行頁](https://github.com/shinshin86/mesh-avatar-studio/releases) |
| 類型 | 虛擬角色編輯與播放 |
| 平台 | [網頁播放器](https://shinshin86.github.io/mesh-avatar-studio/play/)與本機 Studio |
| 費用 | 範例未列費用，代理與生成圖片另計 |
| 中文 | [簡中說明](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/README.zh.md)，繁中介面未確認 |
| 離線 | 本機編輯及追蹤可在裝置端運作，雲端生成需連線 |
| 硬體 | Node.js 22.17 以上及 Git，鏡頭與麥克風按需求選用 |
| 維護 | 2026-12-20，可查[變更紀錄](https://github.com/shinshin86/mesh-avatar-studio/commits/239565b3b81d4d28ef4f25e720e54d01cdd2d946/) |

## 02. 專案介紹

如果想在教學錄影裡放一個會跟著旁白說話的角色，可以先用網頁播放器開範例，只給麥克風訊號，看看角色的呼吸、嘴形與眨眼能否配合語速。需要鏡頭追蹤或透明背景時，再考慮本機 Studio 與 OBS。

自己的角色以透明背景、正面頭肩立繪最容易起步。代理工具先處理分層和綁定，你在編輯器拖動控制點、測試轉頭與口型，最後可匯出表情圖片、影片或能再開啟的角色檔。製作新角色比播放既有檔案多了幾項依賴，尤其眼嘴差分是否需要另外繪製，會直接影響準備時間。

## 03. 功能詳細介紹

### 免安裝測試角色

在 [Player](https://shinshin86.github.io/mesh-avatar-studio/play/) 開啟範例或自己的 .mavatar，測試面部追蹤、對嘴、表情與燈光。Chrome 或 Edge 可用 Open avatar window 搭配 OBS 視窗擷取和綠幕去背，網頁版不提供串流網址。

### 從單張立繪建立專案

依[製作指南](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/docs/agent-guide.md)提供 PNG，讓代理工具標出控制點、切圖並測試固定姿勢。已登入對應 CLI 時可用 `npm run create -- avatar.png`。生成眼嘴差分會送出圖片與遮罩，可加 `--no-variants` 略過這一步。

### 產生新角色或從手機開始

沒有現成立繪可用 `--random`，以 `--prompt` 指定外觀、`--seed` 重複隨機選項，保留原畫與角色設定。手機使用者可參考[雲端操作](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/docs/cloud-agents.md)，能否直接取得預覽頁取決於服務能力。

### 管理與微調控制點

在 Open project 選專案，鉛筆可同步改資料夾名。選部件後用 Fit selected part 放大，拖動眼睛、手部、頭髮或髮髻輪廓。若出現提示，按 Save and rebuild layers 重建切圖，避免沿用舊遮罩。

### 測試頭部與對嘴

Pose test 可測轉頭、傾斜和閉眼。Lip sync 可選嘴型及輸入假名試讀，Fine-tune 能調動作、尺寸、閉合程度或載入本機音檔。用一段有停頓的旁白，確認休息時嘴能閉上。

### 加入繪製的眼嘴差分

在 Drawn variants 選 Eyes、Mouth 或兩者，複製請求交給能繪圖的工具。Expressions 可補悲傷、驚訝等表情差分。沒有差分仍可用網格變形，適合先確認眼睛與嘴巴的位置再決定是否重畫。

### 匯出圖片和影片

在 Export 的 Images & video 下載單張 PNG、全部八種表情的 ZIP 或 WebM 影片。若只想做片頭或通訊頭像，直接取需要的表情即可，詳細選項見[媒體輸出](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/docs/reference.md#export-images-and-video)。

### 備份可編輯角色

匯出 .mavatar 時預設包含原圖，若關掉仍能播放，但無法編輯或重新切圖。先儲存改動並重建圖層，再從 Open project 匯入檢查。匯入需本機開發服務，檔案上限 128 MiB，同名會建立新資料夾。

### 校正鏡頭與身體追蹤

Live 中面向鏡頭、放鬆眼睛並閉嘴，按 Calibrate 後調鏡像、靈敏度及平滑度。實驗性身體追蹤可使用肩、髖、肘與腕的位置，手腳需模型具備相應綁定。衣物晃動過大時先關掉身體追蹤比較。

### 用麥克風或 OBS 播送

只開麥克風即可保留待機動作並驅動嘴形。需要透明背景時在 Live 複製 OBS URL，新增 1080×1080 瀏覽器來源，保留原視窗開啟。若角色只剩待機，將 Live 拉到前景；視訊會議可搭配 OBS 虛擬攝影機。

### 切換表情與燈光

按 1 到 8 切換表情，拖動光源可保存八組燈光，用 Shift 加數字鍵切換。Overlays 可切換眼鏡等配件，串流畫面同步更新。需要在其他程式操作時，依[快捷鍵說明](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/docs/reference.md#switching-expressions-from-other-apps)設定 Stream Deck。

### 選用原生播放器

已有 .mavatar 或已建置專案時，可參考[實驗版原生指南](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/native/README.md)使用 Rust 執行環境或 PNG 渲染器。透明桌面角色功能列為 macOS 專用，Windows 使用者若要直播可先沿用 Live。

## 04. 實際應用情境

1. 用已錄好的 20 秒教學旁白試嘴形閉合，匯出 WebM 對齊停頓處，判斷是否需要補畫嘴型。
2. 開 OBS 透明來源，把角色放在操作示範右下角，試試切換驚訝與微笑時是否會遮住字幕。
3. 用一張自製立繪產出八種表情，作為文章提示圖，另存含原圖的角色檔供之後修正。

## 05. 安裝與使用方式

1. 先從[網頁播放器](https://shinshin86.github.io/mesh-avatar-studio/play/)試麥克風，確認自己的需求是否只要播放。
2. Windows 安裝 Git 與 Node.js 22.17 以上後，執行 `npx create-mesh-avatar-studio`，進入 `cd mesh-avatar-studio` 再執行 `npm run dev`。若手動複製專案則先執行 `npm install` 與 `npm run doctor`。
3. 開終端顯示的本機網址，修改唯讀範例時選 Copy and keep editing。若專案讀不到，確認 `projects/` 由目前 Windows 帳戶建立並有子目錄權限。
4. 自行建立角色時，重建圖層另需 uv 與 Python，動作檢查需 Playwright Chromium。試匯出含原圖的 .mavatar 再載入，確認能修改控制點。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| KomaRig|優先處理髮絲、部件和拆件效果|兩者角色封裝不同，不能假定可直接互換 |
| OBS 靜態圖片來源|只需角落放一張人物圖|沒有對嘴或追蹤 |
| Live2D Cubism|要精修各部件變形與表情|建模和分層需要較多手動工作 |

## 07. 綜合評價

**優先試播放器的純語音模式。** 如果旁白配上待機與對嘴就足夠，可省去鏡頭校正。需要透明 OBS 來源、自製角色或可重複調整的錄影素材時，再投入本機編輯環境與差分製作。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 9 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **90** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/shinshin86/mesh-avatar-studio/blob/239565b3b81d4d28ef4f25e720e54d01cdd2d946/README.md) · [專案快照 239565b](https://github.com/shinshin86/mesh-avatar-studio/tree/239565b3b81d4d28ef4f25e720e54d01cdd2d946) · [回收藏首頁](../README.md)
