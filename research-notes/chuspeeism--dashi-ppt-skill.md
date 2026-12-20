---
title: "Dashi PPT｜用瀏覽器改簡報，再輸出可編輯投影片"
repository: chuspeeism/dashi-ppt-skill
category: AI Agent & 大模型
tags: [Agent Skills]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
research_level: A
research_status: completed
last_reviewed: '2026-12-19'
reviewed_commit: d2b75389ca056a3a8fb5b997b79a098acce0c189
tested: false
feature_count: 6
score: 87
priority: P2
confidence: 中
---

# Dashi PPT｜用瀏覽器改簡報，再輸出可編輯投影片

**87 / 100 · P2**　[官方專案](https://github.com/chuspeeism/dashi-ppt-skill) · [設計導覽](../dashboard/design.md) · [分類導覽](../dashboard/ai.md)

上手門檻 **中** ｜ 維護成本 **中** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 6 項功能索引</summary>

- [組稿與主題預覽](#組稿與主題預覽)
- [圖表與分析框架](#圖表與分析框架)
- [直接修字與換圖](#直接修字與換圖)
- [逐頁控制台](#逐頁控制台)
- [播放與順序](#播放與順序)
- [三種輸出](#三種輸出)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口與下載 | [使用手冊](https://github.com/chuspeeism/dashi-ppt-skill/blob/d2b75389ca056a3a8fb5b997b79a098acce0c189/README.md) · [版本快照](https://github.com/chuspeeism/dashi-ppt-skill/tree/d2b75389ca056a3a8fb5b997b79a098acce0c189) |
| 類型 | 本機簡報生成與編輯 |
| 平台 | Codex、Claude Code 等可操作檔案的助理 |
| 費用 | 模型與生圖另計，重做整份可能耗用大量額度 |
| 中文 | 中文說明，繁中字型需檢查 |
| 離線 | 成品可離線，首次下載套件需連網 |
| 硬體 | Node.js 20 以上、npm、Chrome 或 Edge |
| 維護 | [查核版本 d2b7538](https://github.com/chuspeeism/dashi-ppt-skill/commit/d2b75389ca056a3a8fb5b997b79a098acce0c189) · [更新紀錄](https://github.com/chuspeeism/dashi-ppt-skill/commits/HEAD/)，未確認固定發版週期 |

## 02. 專案介紹

把會議資料交給助理做成簡報後，最常遇到的修改可能只是一個日期、一張圖或投影片次序。Dashi 先把內容整理成能在瀏覽器直接調整的頁面，讓使用者先處理小修改，再選要保留網頁互動還是交出可編輯的 PowerPoint。

適合有文件和數據，卻還沒決定如何呈現的報告。從受眾、總頁數與要講清楚的一個結論開始，先做封面、趨勢、比較三頁，就能檢查文字密度與圖表。若公司已規定精確範本，最好先核對匯出的字型和物件，避免整套做完才發現版面無法沿用。

## 03. 功能詳細介紹

### 組稿與主題預覽

附上講義或報告，說明對象、頁數和希望聽眾記住的決定。從 12 套主題預覽挑選，再確認是否需要圖片或影片。文件列有 20 類頁面角色，封面與數據頁可以使用不同配置。

### 圖表與分析框架

有連續時間資料時可要求趨勢圖，需要交代各階段流失時可選漏斗圖。其他選項包括雷達圖、瀑布圖、樹狀圖、熱圖、桑基圖與甘特圖，也有 SWOT、PEST、五力和商業模式畫布等版型。

### 直接修字與換圖

點擊文字修改，圖片及影片可拖放替換，上傳素材會自動壓縮。原文件只有文字也可先保留媒體位置，等畫面確定再補圖。文字更動會連帶影響裝飾與排版，長標題要另看換行。

### 逐頁控制台

用滑桿調整一頁呈現的模組數、內容重點和配色，或請助理換成不同配置。可先把六個項目減為三組，觀察會議室遠處能否讀清楚。樣式限制在預設範圍內，無法任意指定所有細節。

### 播放與順序

縮圖列可拖曳排序、複製、刪除或跳過頁面。搭配九種轉場、明暗主題與播放模式，可以在排練時縮短一場演講而保留備用內容。改動自動保存，重設全部前先保留版本。

### 三種輸出

離線 HTML 保留網頁樣貌，PDF 適合固定版面，PPTX 方便同事接著改。也能直接要求輸出 PPTX。匯出後抽查圖表是否仍能改值、文字能否重排，以及瀏覽器轉場在另一種格式下是否還存在。

## 04. 實際應用情境

1. 月報先放趨勢圖，對照試算表總數。
2. 課堂簡報跳過備用頁，估算十五分鐘能講幾頁。
3. 交接給同事前，請對方在 PowerPoint 改一個標題和圖例。

## 05. 安裝與使用方式

1. 確認 Node.js 與 npm，再按[快速開始](https://github.com/chuspeeism/dashi-ppt-skill/blob/d2b75389ca056a3a8fb5b997b79a098acce0c189/README.md)使用 `npx dashi-ppt-skill@latest`。同一指令也會更新。
2. 拿一份不含私人資訊的短文試做三頁，核對改字與拖曳後能否保存。本機預覽預設在同一區域網路可見。
3. 匯出需要本機瀏覽器，找不到時可指定 `CHROME_PATH`。在另一台電腦重開 PPTX 查驗。

## 06. 替代方案比較

| 選項 | 何時選它 | 使用代價 |
|---|---|---|
| PowerPoint|必須套公司母片|自己排版 |
| Dashi|長文需要快速分頁|瀏覽器與簡報效果有差異 |
| PDF|只供閱讀|無法直接改圖表 |

## 07. 綜合評價

**先試三頁轉檔。** 能用滑桿與點選自行改稿是主要優點。若每張圖表匯出後都得重畫，直接用原有母片比較省事。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 18 | 20 |
| 工作流程整合 | 14 | 15 |
| 操作便利 | 8 | 10 |
| 使用成本 | 7 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **87** | **100** |

依文件與預期使用情境估計，未實測。

</details>

[官方使用說明](https://github.com/chuspeeism/dashi-ppt-skill/blob/d2b75389ca056a3a8fb5b997b79a098acce0c189/README.md) · [版本 d2b7538](https://github.com/chuspeeism/dashi-ppt-skill/tree/d2b75389ca056a3a8fb5b997b79a098acce0c189) · [返回分類導覽](../dashboard/ai.md)

2026-12-19 依專案文件整理，未安裝、未執行範例。
