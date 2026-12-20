---
title: "Lemo-Opuscar"
repository: lemomo-ai/lemo-opuscar
category: 影片、音訊與內容生成
tags: [影片風格與製作技能, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: 439b98af08b04400f8fd8a8dd19cd773c0c96532
tested: false
confidence: 中
feature_count: 9
score: 83
priority: P2
---

# Lemo-Opuscar｜從 99 種影片風格挑選範例，建立能重用的個人片型

**83 / 100 · P2 · ★★★★**　[官方專案](https://github.com/lemomo-ai/lemo-opuscar) · [分類導覽](../dashboard/media.md)

上手門檻 **中高** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 9 項功能索引</summary>

- [依用途搜尋風格](#依用途搜尋風格)
- [用十五類畫面縮小範圍](#用十五類畫面縮小範圍)
- [設定製作需求](#設定製作需求)
- [檢查故事、鏡頭與聲音](#檢查故事鏡頭與聲音)
- [指定輸出尺寸與素材條件](#指定輸出尺寸與素材條件)
- [微調既有風格](#微調既有風格)
- [從空白建立個人風格](#從空白建立個人風格)
- [用短片驗證並保存風格](#用短片驗證並保存風格)
- [分開管理共用工具與專案](#分開管理共用工具與專案)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/README.md) · [發行頁](https://github.com/lemomo-ai/lemo-opuscar/releases) |
| 類型 | 影片風格與製作技能 |
| 平台 | [中文畫廊](https://lemomo-ai.github.io/lemo-opuscar/zh/)，主要配合 Claude Code，其他代理可手動加入技能 |
| 費用 | 代理與選用圖片服務另計，文件估單支約 30 至 60 分鐘，非實測 |
| 中文 | 支援中英文風格名，繁中旁白與字型需另驗證 |
| 離線 | 首次下載工具與指南，製作是否能完全離線未確認 |
| 硬體 | Node.js 20 以上、FFmpeg 7 以上、Python 3.11 以上或 uv |
| 維護 | 2026-11-26，可查[變更紀錄](https://github.com/lemomo-ai/lemo-opuscar/commits/439b98af08b04400f8fd8a8dd19cd773c0c96532/) |

## 02. 專案介紹

想把不同主題做成同一系列的解說短片，每次從頭描述畫風，角色、配色和鏡頭節奏很容易漂移。Lemo-Opuscar 把九十九種影片風格分成十五類，每種都有示範片、定格圖和操作指引。使用時可直接指定風格，也可以先挑接近的版本，再把自己的標誌、字型與聲音整理成可反覆使用的設定。

影片主要由代理工具以 Canvas 或 WebGL 逐格繪製，搭配配樂與旁白。可在正式製作前確認分鏡，也能單獨試作一個新風格。對只想找靈感的人，先看畫廊即可；要生成整支片，需考量代理額度、工具下載與渲染時間。

## 03. 功能詳細介紹

### 依用途搜尋風格

在[畫廊](https://lemomo-ai.github.io/lemo-opuscar/)搜尋解說、發布、新聞或音樂影片，亦可依[完整風格索引](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/styles/README.md)查看每一種名稱。先看短片，再查看定格畫面與 STYLE.md，分辨自己喜歡的是配色、材質還是剪接方式。

### 用十五類畫面縮小範圍

前五類是剪輯紀錄、繪畫插圖、素描白板、傳統工藝和版畫；接著有平面文字、線條圖解、卡通、遊戲、底片錄影帶；後五類涵蓋螢幕介面、光線、三維微縮、儀器證據、資料地圖。可以先按題材留兩種候選，再比較同一份文案的可讀性。

### 設定製作需求

輸入 `/lemo-opuscar:lemo-opuscar` 可先選語言與任務，也可直接說出中英文風格名或資料夾名。補充片長、旁白、自己的照片和音樂，要求先交分鏡。若不要求分鏡，工具可直接走到成片。

### 檢查故事、鏡頭與聲音

[導演指南](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/DIRECTOR.md)涵蓋敘事、鏡頭、表演與節奏，[技術指南](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/TECHNIQUE.md)說明逐格渲染、旁白和混音。檢查分鏡時逐幕標出重點資訊、說話者及停留時間，避免換鏡頭比旁白快。

### 指定輸出尺寸與素材條件

預設為 1920×1080、24 fps，部分風格另有影格率。直式可事先指定 1080×1920 或 1080×1440。Manga Panels、Text Flash Cuts 和 Comic History Cartoon 需要另外能出圖的工具，沒有時可改選其他風格。

### 微調既有風格

選擇要修改的風格後，先區分配色、速度、聲音等可調項，以及會改變整體特徵的材質、運鏡或色彩規則。每輪最多五項修改，可要求逐題決定或自由討論。先看變更摘要與代價，確認後才開始製作。

### 從空白建立個人風格

可以文字描述、自己的圖片或影片作為起點，讓代理工具挑出接近的技術基礎，再決定保留什麼。先用一張實際繪製的定格圖確認方向。若從既有風格改造，原版與新版可並排比較差異。

### 用短片驗證並保存風格

定格通過後，先看十五到三十秒的示範及音效，再決定保留、重做或暫放專案。確認保存後，`~/lemo-my-styles/<name>/` 會留有提示、變更說明、示範與製作檔，下一支可直接指定名稱。詳見[個人風格指南](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/MY-STYLES.md)。

### 分開管理共用工具與專案

外掛首次會把指南與工具下載至 `~/lemo-opuscar`，作品放在啟動時的工作資料夾。直接複製專案的方式則寫入 `films/<name>/`。更新市場與外掛後重啟工具，個人風格目錄獨立保留，基礎版本更新時可再選擇要合併的修正。

## 04. 實際應用情境

1. 替每月開源收藏整理固定的顏色和標題字型，先做一段短版樣片，第二期只換主題和內容。
2. 為一篇地圖故事分別挑資料地圖和紙感插畫，並排看關鍵畫面，依地名清晰度決定要採用哪個方向。
3. 用自己的產品標誌、實際照片和旁白規劃三十秒介紹，先看直式分鏡，檢查手機畫面下部是否有足夠的字幕位置。

## 05. 安裝與使用方式

1. 先用[中文畫廊](https://lemomo-ai.github.io/lemo-opuscar/zh/)選定一種風格，記下原名，並確認是否需要額外的圖片工具。
2. Windows 先確認 Node.js、FFmpeg 與 Python 或 uv 版本。README 部分維護命令使用 sh，原生 PowerShell 是否完整支援未確認。
3. 依[安裝說明](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/README.md#install)執行 `claude plugin marketplace add lemomo-ai/lemo-opuscar` 和 `claude plugin install lemo-opuscar@lemolab`。若使用其他代理，依文件將對應技能資料夾加入其技能目錄。
4. 在獨立工作資料夾提出「先用水彩風格畫三個分鏡，介紹我的閱讀筆記整理方式，標題用台灣繁中」。確認標題、風格、旁白及輸出尺寸後再製作全片，完工時保留專案與成片。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| 15 Motion Design Styles|只想比較短片範例和提示詞|個人風格需自行整理保存 |
| Animate|重視逐次確認故事、視覺和分鏡|現成風格較少，仍可用自備參考建立新樣式 |
| video-shotcraft|以產品真實介面安排功能預告|著重產品特寫，其他題材需自行安排 |

## 07. 綜合評價

**有固定系列要製作時值得先測一種風格。** 若下一期能沿用相同字型、主角與節奏，保存個人風格就有價值。若只做一次性的活動短片，先從畫廊挑範例和整理分鏡，避免一開始就投入整支影片的代理用量。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 26 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **83** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/lemomo-ai/lemo-opuscar/blob/439b98af08b04400f8fd8a8dd19cd773c0c96532/README.md) · [專案快照 439b98a](https://github.com/lemomo-ai/lemo-opuscar/tree/439b98af08b04400f8fd8a8dd19cd773c0c96532) · [回收藏首頁](../README.md)
