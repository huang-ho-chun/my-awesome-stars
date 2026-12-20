---
title: "Huashu Art Motion"
repository: alchaincyf/huashu-art-motion
category: 影片、音訊與內容生成
tags: [程式動畫製作技能, 開源影片剪輯與 AI 剪片]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-20'
research_level: A
research_status: completed
last_reviewed: '2026-12-20'
reviewed_commit: ca7faa69ef7fd4e811a097ed4363d04810767157
tested: false
confidence: 中
feature_count: 8
score: 86
priority: P2
---

# Huashu Art Motion｜先定一張畫面，再按旁白與節拍製作解說動畫

**86 / 100 · P2 · ★★★★**　[官方專案](https://github.com/alchaincyf/huashu-art-motion) · [分類導覽](../dashboard/media.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [拆解參考畫面的節奏](#拆解參考畫面的節奏)
- [先確認單格風格](#先確認單格風格)
- [依旁白編排分鏡](#依旁白編排分鏡)
- [長卷運鏡與跨場景動作](#長卷運鏡與跨場景動作)
- [橫式直式與透明片段](#橫式直式與透明片段)
- [整合原有圖像和聲音](#整合原有圖像和聲音)
- [配合節拍和轉場](#配合節拍和轉場)
- [驗收動態與交付](#驗收動態與交付)

</details>

## 01. 基本資料

| 項目 | 使用前先知道 |
|---|---|
| 官方入口與下載 | [使用說明](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/README.md) · [發行頁](https://github.com/alchaincyf/huashu-art-motion/releases) |
| 類型 | 程式動畫製作技能 |
| 平台 | Claude Code、Codex、Kimi，Windows 完整流程待確認 |
| 費用 | 基本動畫不需生圖或配音帳號，外部生成服務另計 |
| 中文 | 有[簡中指南](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/README.zh-CN.md)，繁中字幕須測字型 |
| 離線 | 已有素材可在本機渲染，外接語音與圖片工具另計 |
| 硬體 | uv、FFmpeg、Playwright Chromium，未列最低顯示卡 |
| 維護 | 2026-12-11，可查[變更紀錄](https://github.com/alchaincyf/huashu-art-motion/commits/ca7faa69ef7fd4e811a097ed4363d04810767157/) |

## 02. 專案介紹

替教學影片補一段十秒動畫時，先決定讀者在哪一句話應該看到哪個動作，往往比先選轉場更重要。Huashu Art Motion 能依旁白拆鏡頭、先做風格預覽，再安排物件運動、攝影機和音樂節奏。適合做一張逐步展開的圖表、一條向前移動的時間線，或放在原影片上方的透明解說片段。

它也提供動態檢查，能指出長時間只有換頁、鏡頭內幾乎沒有動作的片段。這類檢查適合避免成品只剩靜態投影片，但解說中的停留有時是為了讓人讀完數字，仍要配合實際播放速度判斷。

## 03. 功能詳細介紹

### 拆解參考畫面的節奏

使用自己的參考影片或有權處理的素材，觀察每段轉場、節拍格線和動作集中區。先整理鏡頭平均停留多久、何時開始移動，再用自己的構圖和視覺元素設計新段落。

### 先確認單格風格

官方列出 36 張風格配方卡與 35 個對應場景，兩個數量不同。先挑配色、筆觸和構圖，產出一張預覽看主體和字幕留白。選定後再規劃哪些筆畫、形狀或物件需要動起來。

### 依旁白編排分鏡

把口白拆成短句，為每句指定動作、切點和需要停留的資訊。文件列出九套解說動畫設計方式，其中八套附示範片與規格。先挑一句做成短樣，確認畫面變化跟得上說話速度。

### 長卷運鏡與跨場景動作

長卷範例讓主角向右行進，鏡頭一路前移，在場景邊界更換背景和畫風。可用於時間線或旅行路線，先檢查跨場時角色大小、地面高度與速度是否連續，再延長全段。

### 橫式直式與透明片段

解說片段可依時間規格輸出橫式或直式，另可選透明背景。要疊在原片時，先匯出幾秒匯入目標剪輯器，確認透明區域與影格數，並在亮暗兩種背景上檢查字的外框。

### 整合原有圖像和聲音

可先用既有角色影格與圖片，另需生成時依[圖片流程](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/references/images.md)列素材清單再收集。語音是選用功能，文件提到 macOS 內建語音，Windows 可優先準備自己的錄音。

### 配合節拍和轉場

音樂可按 BPM 格線設計，讓不同樂器接續相同旋律，重要動作另配音效。畫面可採淡出、直接切換或紙張轉場。先標出口白重音，再決定哪些拍點需要效果，避免音樂蓋過重點。

### 驗收動態與交付

文件列出穩定度、流暢度、畫面動作與文字框等檢查，再由另一位代理程式檢視成片。MP4 若長時間缺乏鏡頭內動作，交付檢查可能阻擋輸出。應回看被標出的區間，辨別空畫面與必要停頓。

## 04. 實際應用情境

1. 把工具使用流程做成三步動畫，讓圖示跟著口白依序移動到下一個欄位，疊入教學錄影。
2. 用自己的行程和插圖安排一條連續前進的時間線，檢查場景交界是否跳動。
3. 為同一段數據解說做橫直兩版，確認最後的數字在手機畫面仍有足夠停留時間。

## 05. 安裝與使用方式

1. 先看[官方示範](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/README.md#animation-showcase)，再對照[相容性說明](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/references/compatibility.md)。固定版提到部分代理程式的完整回歸測試仍受帳號條件限制。
2. 確認 uv 和 FFmpeg 可用後，以 `npx skills add alchaincyf/huashu-art-motion` 安裝技能，首次渲染前按官方步驟執行 `uv run --with playwright playwright install chromium`。
3. 先要求一張預覽和五秒測試片，驗收運動、繁中字型及時間點。需疊圖時再測透明輸出，最後檢查有聲成片和交付紀錄。

## 06. 替代方案比較

| 方案 | 適合 | 代價與限制 |
|---|---|---|
| [Concat](jub0t--Concat.md)|現有影片只需字卡或簡單位移|可在時間軸直接調整，複雜物件互動需另做 |
| [Lanshu 解說影片](cclank--lanshu-create-ai-presenter-video.md)|重視完整口白、字幕和交付檢查|音畫流程完整，需額外準備執行環境 |

## 07. 綜合評價

**先做一小段解說動畫。** 看完後能否比單張圖更快理解步驟，是最有用的評估標準。單純片頭淡入或字幕移動，沿用現有剪輯器就夠了。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 27 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 13 | 15 |
| 操作便利 | 7 | 10 |
| 使用成本 | 8 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 5 | 5 |
| **合計** | **86** | **100** |

依上述使用需求與文件估計，未執行效能測試。

</details>

查核於 2026-12-20 · [官方說明](https://github.com/alchaincyf/huashu-art-motion/blob/ca7faa69ef7fd4e811a097ed4363d04810767157/README.md) · [專案快照 ca7faa6](https://github.com/alchaincyf/huashu-art-motion/tree/ca7faa69ef7fd4e811a097ed4363d04810767157) · [回收藏首頁](../README.md)
