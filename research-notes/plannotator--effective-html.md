---
title: "Effective HTML"
repository: plannotator/effective-html
category: AI Agent & 大模型
tags: [Agent Skills, 把方案說明做成可操作的網頁]
resource_type: tool
research_template: tool
research_template_version: '2.0'
template_updated: '2026-12-19'
last_reviewed: '2026-12-19'
reviewed_commit: 5ce160a3e76dc1c0f9301f8a1903704ec607636a
tested: false
feature_count: 8
research_level: A
research_status: completed
score: 92
priority: P1
confidence: 中
---

# Effective HTML｜把方案說明做成可操作的網頁

**92 / 100 · P1**　[官方專案](https://github.com/plannotator/effective-html) · [回 AI 分類導覽](../dashboard/ai.md)

上手門檻 **低** ｜ 維護成本 **低** ｜ 文件查核可信度 **中** ｜ 未實測

[基本資料](#01-基本資料) · [專案介紹](#02-專案介紹) · [功能詳細介紹](#03-功能詳細介紹) · [實際應用情境](#04-實際應用情境) · [安裝與使用方式](#05-安裝與使用方式) · [替代方案比較](#06-替代方案比較) · [綜合評價](#07-綜合評價)

<details>
<summary>展開 8 項功能索引</summary>

- [通用入口](#通用入口)
- [大圖少字](#大圖少字)
- [單頁提案](#單頁提案)
- [視覺方向](#視覺方向)
- [線框圖](#線框圖)
- [互動原型](#互動原型)
- [執行計畫](#執行計畫)
- [系統圖解](#系統圖解)

</details>

## 01. 基本資料

| 項目 | 使用條件 |
|---|---|
| 官方入口 | [說明與安裝](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/README.md) · [下載快照](https://github.com/plannotator/effective-html/archive/5ce160a3e76dc1c0f9301f8a1903704ec607636a.zip) |
| 類型 | 八項網頁成品技能 |
| 平台 | 瀏覽器、Claude Code、Codex 等 |
| 費用 | 指南直接閱讀，生成依模型 |
| 中文 | 有中文說明，繁中成品需指定 |
| 離線 | 自包含成品可離線，外部連結另計 |
| 硬體 | 一般瀏覽器，複雜原型依資料量 |
| 維護 | [查核版本 5ce160a](https://github.com/plannotator/effective-html/tree/5ce160a3e76dc1c0f9301f8a1903704ec607636a) · [歷史紀錄](https://github.com/plannotator/effective-html/commits/5ce160a3e76dc1c0f9301f8a1903704ec607636a/)，未推定發版週期 |

## 02. 專案介紹

effective-html 是一組教 Coding Agent 製作 HTML 說明成品的 Skills。它把 HTML 當成溝通媒介，用圖解、線框圖、計畫或可操作原型呈現資訊，讓人可以在瀏覽器看見流程與狀態。它不是前端框架，也不是要求每個問題都做網站。只有文字難以講清楚時才值得使用。

例如要討論一個收藏搜尋頁面，先用線框比較搜尋欄和分類的位置，再提供十筆虛構資料做互動原型。請讀者自己找一篇指定教材，觀察他會用關鍵字、分類還是作者名字。這些結果比單問「介面好不好看」更能幫助決定下一步。

## 03. 功能詳細介紹

### 通用入口

[html](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/html/SKILL.md) 可處理報告、說明、簡報、工具頁和需要混合形式的要求。先交代讀者要做什麼，再由助理決定是否轉給更專門的技能。

### 大圖少字

[big-pics-little-words](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/big-pics-little-words/SKILL.md) 適合一張主圖就能說清楚的概念。例如把資料夾如何進入索引畫成一條路徑，保留讀者理解必需的名稱和條件。

### 單頁提案

[one-pager](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/one-pager/SKILL.md) 把早期構想或成果回顧濃縮在一頁。可要求讀者先看見要解決的問題、目前方案和需要回覆的選擇，詳細文件另附連結。

### 視覺方向

[design-artifact](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/design-artifact/SKILL.md) 能依主題定義視覺風格。交付參考頁面、字體或資料樣本後，可要求用同樣內容嘗試不同構圖，再選擇適合該主題的一版。

### 線框圖

[html-wireframe](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/html-wireframe/SKILL.md) 以低擬真方式測試資訊層級、導覽、流程與不同螢幕寬度。此時先確認讀者找得到下一步，色彩和圖片留到後面決定。

### 互動原型

[html-prototype](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/html-prototype/SKILL.md) 著重實際可操作的狀態、鍵盤操作與響應式佈局。可要求展示空資料、搜尋無結果和重設條件，再用 Tab 鍵確認焦點能回到合理位置。

### 執行計畫

[html-plan](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/html-plan/SKILL.md) 將既有文件整理為計畫、路線圖或交付順序。應核對哪些時間已經承諾、哪些只是暫定，避免排版過程替尚未決定的工作加上截止日。

### 系統圖解

[html-diagram](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/skills/html-diagram/SKILL.md) 支援架構、時序、狀態、層級和時間線。可以先以簡單流程呈現成功路徑，再加入失敗後的回復步驟，確認每個箭頭都有明確意義。

## 04. 實際應用情境

1. 用一頁說明比較兩種分類方案。
2. 拿十筆測試資料模擬搜尋與清除條件。
3. 把文字交接紀錄做成有依賴順序的計畫頁。

## 05. 安裝與使用方式

1. 先看[官方指南](https://www.effectivehtml.com/)，也可只參考公開說明。
2. 用 `npx skills add plannotator/effective-html --list` 看清單，試原型可選 `npx skills add plannotator/effective-html --skill html-prototype`。
3. 要求輸出單一 HTML，分別在寬、窄視窗和離線狀態測試按鈕與導覽。若仍仰賴外部圖片，確認是否符合交付需求。

## 06. 替代方案比較

| 選項 | 適用情況 | 取捨 |
|---|---|---|
| Effective HTML | 用網頁討論方案與動作 | 正式服務仍需另外開發 |
| Diagram Design | 單張出版圖解 | 不以完整操作流程為主 |
| Markdown | 線性規格和短文 | 不能直接試用互動 |

## 07. 綜合評價

**優先試互動原型。** 若能在正式開發前發現一處找不到的按鈕或漏掉的狀態，就有實際價值。內容只有簡短待辦時繼續使用 Markdown 即可。

<details>
<summary>查看評分依據與配分</summary>

| 評估項目 | 得分 | 滿分 |
|---|---:|---:|
| 需求契合 | 28 | 30 |
| 功能實用 | 19 | 20 |
| 工作流程整合 | 15 | 15 |
| 操作便利 | 9 | 10 |
| 使用成本 | 9 | 10 |
| 維護狀態 | 8 | 10 |
| 相對優勢 | 4 | 5 |
| **合計** | **92** | **100** |

依個人用途和公開資料估計，維護狀態參考文件與安裝指引的完整度。

</details>

[官方 README](https://github.com/plannotator/effective-html/blob/5ce160a3e76dc1c0f9301f8a1903704ec607636a/README.md) · [版本 5ce160a](https://github.com/plannotator/effective-html/tree/5ce160a3e76dc1c0f9301f8a1903704ec607636a) · 查核於 2026-12-19，未安裝或執行。
